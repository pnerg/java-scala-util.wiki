# Either
The concept of _Either_ is to represent a value of one of two possible types. 
Instances of _Either_ are either an instance of _Left_ or _Right_.  
This is what is called a disjoint union, meaning that the _Either_ will never contain both types only one of them.  
  
The use case could be to supply a response that could be of either two types or equally an argument to a method that could be of either two types.  

In contrast to _Try_ and _Option_ the _Either_ cannot directly be used as a collection (i.e iterate over it). This is due to that _Either_ is unbiased as to which of _Left_, _Right_ it represents.  
To get access to the data represented by the _Either_ you as a programmer have to decide to work with either the _Left_ or _Right_ side. More on this in the examples.  

The examples provided on this Wiki are only a subset of the full functionality.  
For a complete set of functionality and examples refer to the [Java Doc](http://www.javadoc.io/doc/org.dmonix.functional/java-scala-utils/)


## Left
```java
Either<InputStream, String> either = new Left<>(new FileInputStream("/foo.bar"));
```

## Right

```java
Either<InputStream, String> either = new Right<>("Right is not Left");
```

## Examples

### Getting hold of Left/Right projection
Consider the Either in the example:
```java
Either<InputStream, String> either = ...
```
To get hold of the data it represents you need to decide which side (_Left_, _Right_) to work with.  
Easiest way is to first decide which side the instance represents.  
The methods _isLeft()_ and _isRight()_ will help you decide which side is represented.  
Invoking either _left()_ or _right()_ will yield a biased projection for that side.  
E.g.
```java
RightProjection<InputStream, String> rp = either.right(); 
```
This projection works on the assumption that the data should be of type _Right_.
The projection is an _Iterable_ as well as acting as a collection providing a multitude of methods such as _filter()_, _forEach()_, _forAll()_, _get()_, _getOrElse()_, _orNull()_, _asOption()_, _map()_ , ...  

Now with the projection you can get hold of the data.  
E.g.  
```java
String s = rp.get(); 
```



