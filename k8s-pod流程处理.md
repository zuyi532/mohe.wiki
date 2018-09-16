## 设计注意点
1. 当AC monitor多实例部署时，应当把相同pod的事件分到同一个monitor实例中处理（根据pod的key做hash）；
1. monitor启动时，先执行对账清理
1. 某pod被删除后又重新拉起（同名） -- 正常情况下不会有问题，同名pod删除未完成之前创建会失败

## pod-->container port
### ADD流程
1. 占用此key，标记pod正在处理
1. 启动goroutine worker处理此pod事件;worker中，查询pod对应的cni-tenant、network、subnet，若查询失败则定时继续查询直至查到或者超时；查询etcd中是否有此pod记录
    1. 若无，将pod信息写入etcd，然后发起创建container port请求
    1. 若有，检查pod状态
        1. 若处于创建成功状态（更新失败可以继续再更新）：比对信息，如有关键信息变更则执行更新container port请求；
        1. 若处于创建失败状态：发起创建container port请求
        1. 若处于未知状态，首先向AC发起查询以确认AC是否已创建container port：AC未创建则发起创建container port请求；否则发起更新container port请求
    1. 根据AC的返回结果更新pod状态
    1. worker处理完pod之后，检查占用key是否被标记排序：若没有等待者则删除释放此key；若有排序等待者，则更新此key已完成使用
	
### UPDATE流程
1. 检查是否有正在处理中的同key pod
    1. 若没有
        1. 占用此key，标记pod正在处理
        1. 启动goroutine worker处理此pod事件
        1. worker处理完pod之后，检查占用key是否被标记排序：若没有等待者则删除释放此key；若有排序等待者，则更新此key已完成使用
    1. 若有，则检查是否已有排序者		
        1. 无排序者：在此key上标记排序，并记录自己已排序，重新进入队列等待
        1. 有排序者，若当前pod未曾排序，则把排序者更新成当前pod，并记录自己已排序，重新进入队列等待
        1. 有排序者，若当前pod已经排过续：检查此key的排序者，若非自己，则当前pod事件已过期，丢弃不再处理；若是自己，则检查占用者的完成状态，若未完成则再次进入队列继续等待；否则，更新key的占用状态并启动goroutine worker处理此pod事件
1. worker中，查询pod对应的cni-tenant、network、subnet，若查询失败则定时继续查询直至查到或者超时；查询etcd中是否有此pod记录
    1. 若无，将pod信息写入etcd，然后发起创建container port请求
    1. 若有，检查pod状态
        1. 若处于创建成功状态（更新失败可以继续再更新）：比对信息，如有关键信息变更则执行更新container port请求；
        1. 若处于创建失败状态：发起创建container port请求
        1. 若处于未知状态，首先向AC发起查询以确认AC是否已创建container port：AC未创建则发起创建container port请求；否则发起更新container port请求
    1. 根据AC的返回结果更新pod状态
### DELETE流程
1. 检查是否有正在处理中的同key pod
    1. 若没有
        1. 占用此key，标记pod正在被删除
        1. 启动goroutine worker处理此pod事件
        1. worker处理完pod之后，删除释放此key
    1. 若有，则检查自己是否已排过序
		b1.未排序：更新此key的排序，并记录自己已排序，重新进入队列等待
		b2.已排序：检查排序者是否自己，若非自己（有重复delete事件发生）则当前pod事件已过期，丢弃不再处理；若是自己且占用者已完成，则启动goroutine worker处理此pod事件；否则，重新进入队列等待