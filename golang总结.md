1.关于select{}

An empty select{} statement blocks indefinitely i.e. forever. It is similar to an empty for{} statement.

* `for{}` uses 100% CPU because it continuously executes the loop iteration.
* `select{}` uses nearly 0% CPU because it causes the goroutine to block, which means the scheduler puts it to sleep, and it will never be woken.