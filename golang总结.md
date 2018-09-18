1.关于select{}

An empty select{} statement blocks indefinitely i.e. forever. It is similar to an empty for{} statement.

* `for{}` uses 100% CPU because it continuously executes the loop iteration;
* `select{}` uses nearly 0% CPU because it causes the goroutine to block, which means the scheduler puts it to sleep, and it will never be woken.

2.golang中禁止循环依赖<br />
&emsp;&emsp;比如，包p1依赖p2，p2依赖了p3，而p3又依赖了p1。golang中不允许这种循环依赖，会报错`import cycle not allowed`。
