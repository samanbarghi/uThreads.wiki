
1. [Rust](#rust)
2. [C++](#c)
3. [Go](#go)
4. [Scala](#scala)
5. [Summary](#summary)

## Rust 
### [Zero-cost futures in Rust](https://aturon.github.io/blog/2016/08/11/futures/)
* Source: [https://github.com/alexcrichton/futures-rs](https://github.com/alexcrichton/futures-rs)
* Futures compile down to something equivalent to the state-machine-and-callback-juggling code with no additional runtime overhead (seems to be implemented with an event-loop)
* Implemented using traits in Rust (i.e., an interface)
* Combining futures: 
	* Sequential composition: f.and_then(|val| some_new_future(val)). Gives you a future that executes the future f, takes the val it produces to build another future some_new_future(val), and then executes that future.

	* Mapping: f.map(|val| some_new_value(val)). Gives you a future that executes the future f and yields the result of some_new_value(val).

	* Joining: f.join(g). Gives you a future that executes the futures f and g in parallel, and completes when both of them are complete, returning both of their values.

	* Selecting: f.select(g). Gives you a future that executes the futures f and g in parallel, and completes when one of them is complete, returning its value and the other future. (Want to add a timeout to any future? Just do a select of that future and a timeout future!)

## C++
### [Futures for C++11 at Facebook](https://code.facebook.com/posts/1661982097368498/futures-for-c-11-at-facebook/)
* Source: [https://github.com/facebook/folly/tree/master/folly/futures](https://github.com/facebook/folly/tree/master/folly/futures)
* Seems to be a wrapper around traditional callback approach
* Avoids callback pyramid unlike C++11 Futures. Supports sequential and parallel composition.
* Give control to the programmer to execute the future on a specific thread or thread pool. Most Future implementations only provide the means to execute the Future on "a" thread and the programmer cannot specify the thread. For performance optimization it is a nice to have feature to be able to execute futures on a chosen thread.
* Futures can return a value or an "exception", which allows for better error/exception handling.
* Alternatively, [folly fibers](https://github.com/facebook/folly/tree/master/folly/fibers) can be used (equivalent to uThread) to avoid heap allocation and have a simpler code interface.
* [Continuations vs Futures](https://github.com/facebook/folly/tree/master/folly/futures#what-about-proper-contin)

### [C++11 std::future](http://en.cppreference.com/w/cpp/thread/future) 
* Doesn't yet support chain Callbacks
* To run on another thread, requires launching a new kernel thread to execute the context
* Can block if the value is not ready.

### Boost Future
* They haven't fleshed out the threading model very well yet, e.g. every single then currently spawns a new thread unless you explicitly ask it to work on this thread only, and executor support was nonexistent (and now, is still experimental).

### [Libprocess](https://github.com/3rdparty/libprocess)
* Seems to be a wrapper around traditional callback approach

## Go
Go does not support Future/Promise out of the box. Here are some articles and implementations using library features:

### [Promise and Future](https://kaitingwang.wordpress.com/2016/09/01/promise-and-future/)
* Used goroutines and go channels to create Future and Promise in go

### [Futures/Promises in the Land of Golang](http://labs.strava.com/blog/futures-in-golang/)

### Go-Promise
* Source: https://github.com/fanliao/go-promise

## Scala
### [Twitter's Fiangle](https://twitter.github.io/finagle/)

### [Scala Future](http://docs.scala-lang.org/sips/completed/futures-promises.html)

## Summary

### Implementation
There are 3 ways of implementing Future/Promise:
* Using kernel thread, and to run tasks asynchronously spawn a new kernel thread and execute the task over the newly created kernel thread or synchronously over the calling kernel thread. 
    * It has high overhead to create new kernel threads
* Using fibers (light weight userspace threads), it is possible to spawn a new fiber for each task and assign it to a kernel thread to be executed. 
    * Cheaper than spawning a new kernel thread
    * Depending on the runtime task can be executed over a specific kernel thread or assigned to a kernel thread pool to be executed. Provide performance optimization benefits. 
    * There is still a need to allocate stacks (although smaller than kernel thread stack) each time a Future is created (also can be mitigated by caching fibers and using the cached fiber each time). 
    * Can have extra overhead depending on the underlying userspace scheduler
* Using event-loops, state-machines and call back as in Rust. 
    * Most efficient way, without the overhead of allocations and runtime overhead 
    * However, requires a system with event-loop
* It can also just be a wrapper around traditional callback approach to facilitate running asynchronous tasks. 

### Features and Interface

* Using C++ templates seems to be the best approach, but mapping it to C requires some mediation
* Avoiding callback hell is necessary
* Providing both sequential and parallel compositions
* Providing error/exception handling in case Future fails to provide the value
* Programmer can choose the executor context (Which thread to execute on)
* Support/avoid synchronization

### uThreads
* We can use joinable uThreads to implement all the above features
* Using some sort of event-loop can help avoid performance overheads
   * it requires integrating uThreads with event based systems
* It is also possible to provide a wrapper around callback, and pass executors (uThreads) to Futures if needed. 
