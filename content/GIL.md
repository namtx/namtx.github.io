[A fast free threading python](https://discuss.python.org/t/a-fast-free-threading-python/27903/99)

### What is GIL?
[# Untangling Ruby Threads](https://thoughtbot.com/blog/untangling-ruby-threads#:~:text=Basically%20the%20GIL%20prevents%20multiple,code%20in%20multiple%20threads%20concurrently.)

> Basically the GIL prevents multiple Ruby threads from executing at the same time. This means that no matter how many threads you spawn, and how many cores you have at your disposal, MRI will literally never be executing Ruby code in multiple threads concurrently.

This is not the case for JRuby or [Rubinius](https://github.com/rubinius/rubinius)

> We said above that the GIL prevents multiple Ruby threads within a process from executing concurrently, but a typical Ruby program will spend a significant amount of time not executing Ruby code, specifically waiting on blocking I/O. This could be waiting for HTTP requests, database queries or file system operations to complete. While waiting for these operations to complete, the GIL will allow another thread to execute. We can take advantage of this and perform other work, which doesn’t depend on the result, while we wait for the I/O to finish.

> Sometimes this does become necessary, for example when different threads must access a shared resource, and we have to use tools such as the [`Mutex`](https://ruby-doc.org/core-2.4.1/Thread/Mutex.html) class to ensure that a context switch doesn’t happen while executing a given block of code.


### Mutex

[Multithreading](https://www.druby.org/sidruby/5-multithreading.html)

> In many systems, each thread shares the same memory address space. Systems can switch the flow of control, but they can’t switch memory space. So, threads tend to have less overhead and are often called lightweight processes.

> Every time the server thread receives a method call from the client, the server generates a new thread that takes care of executing the method call.

> When a Ruby interpreter executes a script, a main thread starts (see Figure 22, [​_Main thread at start-up_​](https://www.druby.org/sidruby/5-2-understanding-the-thread-class.html#d2main_thread)). The main thread is in charge of processing the main script. The main thread is invoked in the very beginning, and when the main thread ends, then the script also ends. The main thread is the longest-living thread within a script’s life cycle.

> A thread has various states, such as `running` or `sleep`. When the thread is waiting for `IO` or other threads, then it goes into sleep mode. A thread often goes back and forth between `run` and `sleep` mode and eventually finishes.

> If all you want is to wait until the end of the thread, then you can use the `join`method. When the `join` method is called, it blocks the calling thread until the receiver thread ends.