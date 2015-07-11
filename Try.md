#Try
The _Try_ type represents a computation that may either result in an exception, or return a successfully computed value.   
Typical use case is situations where parallel computation takes place resulting in more than one response where it's possible that one or more computations fail.  
Though it might not be desirable to raise an exception for failed computations hence the _Try_ acts a place holder for a response that is either failed or successful.  
Instances of _Try_, are either an instance of _Success_ or _Failure_.

The difference between _Try_ and [Option](https://github.com/pnerg/java-scala-util/wiki/) is that _Option_ replaces the value/null value construct and _Try_ replaces the need for raising/catching exceptions.

Consider the following example:  
```java
SomeData result = executeSomeOp(SomeInput value) throws Exception;
```

It could be re-written to not throw an exception.  

```java
Try<SomeData> result = executeSomeOp(SomeInput value);
```
The benefit with the above approach is that the the method _executeSomeOp_ can now be chained into multi-threaded construct that for example produces a Stream of _Try<SomeData>_. There's no exception raised from the method hence it will not stop execution. 

##Success
Represents the 'successful' implementation of _Try_.  
Creating _Success_ instances can be done directly: 
```java
Try<String> t = new Success<>("Peter is great");
```
or using the factory/apply method on _Try_
```java
Try<String> t = Try.apply("Peter is nice");
```
One can provide _null_ values when creating _Success_ instances. 

##Failure
Represents the 'failed' implementation of _Try_.  
Creating _Success_ instances can be done directly: 
```java
Try<String> t = new Failure<>(new Exception("Error, terror"));
```
or using the factory/apply method on _Try_
```java
Try<Object> t = Try.apply(new Exception("Things went...kaboom"));
```
Please note that creating an instance of _Failure_ requires providing a non-null Throwable, i.e. _null_ values are not allowed.

##Examples

#Dealing with multiple responses
Let's say you have a program that concurrently performs some calculation and has stored the result as _Try_ instances in a list.  
Using Java 8 and Lambda you can now do really nice constructs.
```java
List<Try<String>> responses = ...;
responses.stream().filter(t -> t.isSuccess()).map(t -> t.orNull()).forEach(s -> System.out.println(s));
```
In the example I've filtered and kept all _Success_ values and then mapped them to their values (orNull is just to skip the exception handling) and then printed them.



