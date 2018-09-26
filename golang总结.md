1.关于select{}<br />
An empty select{} statement blocks indefinitely i.e. forever. It is similar to an empty for{} statement.<br />
* `for{}` uses 100% CPU because it continuously executes the loop iteration;
* `select{}` uses nearly 0% CPU because it causes the goroutine to block, which means the scheduler puts it to sleep, and it will never be woken.

2.golang中禁止循环依赖<br />
&emsp;&emsp;比如，包p1依赖p2，p2依赖了p3，而p3又依赖了p1。golang中不允许这种循环依赖，会报错`import cycle not allowed`。

3.类型转换和类型断言<br />
&emsp;&emsp;Go语言不允许隐式类型转换。而类型转换和类型断言的本质，就是把一个类型转换到另一个类型。
* 类型转换<br />
&emsp;&emsp;类型转换是用来在不同但相互兼容的类型之间的相互转换的方式<br />
&emsp;&emsp;语法：<结果类型> := <目标类型> ( <表达式> )
* 类型断言<br />
&emsp;&emsp;类型断言的本质，跟类型转换类似，都是类型之间进行转换，不同之处在于，类型断言实在接口之间进行，相当于Java中，对于一个对象，把一种接口的引用转换成另一种。<br />
&emsp;&emsp;语法：
    * <目标类型的值>，<布尔参数> := <表达式>.( 目标类型 ) // 安全类型断言
    * <目标类型的值> := <表达式>.( 目标类型 )　　//非安全类型断言
