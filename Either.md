# Either
The concept of _Either_ is to represent a value of one of two possible types. 
Instances of _Either_ are either an instance of _Left_ or _Right_.  
This is what is called a disjoint union, meaning that the _Either_ will never contain both types only one of them.  
  
The use case could be to supply a response that could be of either two types or equally an argument to a method that could be of either two types. 

##Left
```java
Either<InputStream, String> either = new Left<>(new FileInputStream("/foo.bar"));
```

##Right

```java
Either<InputStream, String> either = new Right<>("Right is not Left");
```