# Future/Promise
The Future/Promise concept is the way to separate the execution/job side (Promise) from the client/receiver side (Future).  
The following simple example illustrates the concept.  
We have a method that returns a Future that some time in the future will hold a string containing the echoed name provided to the method.  
The pseudo-code _pauseRandomTime()_ is to give a feel that the job takes some time to execute.
```java
public Future<String> echoName(String name) {
    Promise<String> promise = Promise.apply();
    new Thread() {
        public void run() {
            //illustrates some execution time            
            pauseRandomTime(); 
            //the actual response
            promise.success("Hello " + name);
        };
    }.run();
    return promise.future();
}
```


##Promise
The Promise is the promise to deliver a value at some time in the future.  
This is the handle the actual computation side of of the job uses. Once a job is finished it will report the outcome to the Promise which in turn relays it to the Future the client/application is monitoring.

##Future
The Future is the bearer of a value-to-be, an execution yet to be finished.  
The purpose is to have a placeholder for a value from an asynchronous computation.  
In contrast to the [java.util.concurrent.Future](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Future.html) provided in the SDK this Future is designed for non-blocking operation. The idea is to let the user/developer decide whether to block for an answer to have the answer passed as an event via one of the several subscription possibilities.