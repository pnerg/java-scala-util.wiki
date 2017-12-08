# Option
Represents optional values.  
Instances of _Option_ are either an instance of *Some* or *None*.
*Some* holds a non-null value whilst *None* holds no value.

The purpose is of _Option/Some/None_ pattern is to replace the ugly null checking that one is forced to in Java.

An example is the Map interface in Java. Performing a get(...) on the Map will yield either the value of the key or null in case no such key exists.

In Scala you'll get an _Option_ which may contain a value (*Some*) or _None_ in case there was no such key.  

The examples provided on this Wiki are only a subset of the full functionality.  
For a complete set of functionality and examples refer to the [Java Doc](http://www.javadoc.io/doc/org.dmonix.functional/java-scala-utils/)


## Some
Represents an _Option_ holding a non-null value.  
Null values are not allowed as they're by default a non-value and therefore are mapped to _None_.  
Creating _Options_ of type _Some_ is straightforward.  
Either use the implementation directly:  
```java
Option<String> option = new Some<>("Peter is Great!");
```  
or use the factory/apply method from _Option_:  
```java
Option<String> option = Option.apply("Peter is Great!");
```

or one can add that Scala look-and-feel by importing helper methods from the [companion class](Companion-Classes)  
```java
import static javascalautils.OptionCompanion.Option;

Option<String> option = Option("Peter is Great!");
```  
```java
import static javascalautils.OptionCompanion.Some;

Option<String> option = Some("Peter is Great!");
```  


## None
Represents an empty _Option_.  
Empty in the sense of not holding any value. In Java you would normally represent this by null.  
But null is ugly and cannot be used in programming without constant null checking.  
_None_ allows for programmatic usage performing no actions.
Creating _Options_ of type _None_ is straightforward.  
Either use the implementation directly:  
```java
Option<String> option = new None<>();
```  
or use the _empty_ method from the Option:  
```java
Option<String> option = Option.empty();
```  
or can use the _apply_ method and supply null. 
```java
Option<String> option = Option.apply(null);
```  

or one can add that Scala look-and-feel by importing helper methods from the [companion class](Companion-Classes)  
```java
import static javascalautils.OptionCompanion.None;

Option<String> option = None();
```  

Note the null value provided to apply will yield an _Option_ of type _None_.  
Any of the factory methods (apply/empty) methods is preferred as it will return the singleton _None_ since it anyways cannot represent a state, therefore reducing creation of unnecessary object instances.

## Examples
The most obvious use case for Options are as return type from methods instead of possible null values.  
E.g. the following operations returns a _UserData_ object if a user with the provided name exists, _None_ otherwise.
```java
Option<UserData> getUser(String userName)
```

### Option as Iterable
The _Option_ interface extends [Iterable](https://docs.oracle.com/javase/8/docs/api/java/lang/Iterable.html) thus it can be used in loops as any collection.   
In practice this means that _Some_ behaves as a collection with a single value and _None_ is empty.

E.g. consider the _Option_ 
```java
Option<String> option = ...;
```       
Can be used in the imperative loop:
```java        
for(String s : option) 
  System.out.println(s);
```       
But since it's an _Iterable_ it can also use the more functional approach:        
```java
option.forEach(s->System.out.println(s));
```       

### Replacing ugly if-not-null checks
Consider the following code snippet. The Listener in this case is optional.  
The classical way would have been to have code that did something like this  
```java
private final SomeListener listener;
public SomeClass(SomeListener listener) {
  this.listener = listener;
}

public void notifySomething(String message)  {
  if(listener != null) 
    listener.notify(message);
}
```
Now consider using Option that allows for neater programming constructs.  

```java
private final Option<SomeListener> listener;
public SomeClass(Option<SomeListener> listener) {
  this.listener = listener;
}

public void notifySomething(final String message)  {
  listener.forEach(l -> l.notify(message))
}
```

### Replacing if-null-else statements
One can in a single statement replace the if-null-then-default code construct by _getOrElse_
```java
Option<String> option = ...;   
String value = option.getOrElse(() -> "Some default value");
```
### Mapping Options
Another example of using the _Option_ is to translate it to something else, i.e. apply a mapping function.  
In the code example below we apply a count of the string data thus rendering an _Option_ of Integer type.  
Now the result depends of course on the original option. If it was _None_ then the result is of course _None_. In case of _Some_ a new _Some_ is rendered containing the result of the mapping function.
```java
Option<String> option = ...;   
Option<Integer> o = option.map(s -> s.length());
```
## Why not Optional
In Java8 Oracle has released their own version called [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html). So why not use it?   
I personally don't like it. First off it's not an Iterable nor does it provide access to the Stream API.   
This makes their _Optional_ stand out in the way that the methods you can apply on it don't have a consistent look and feel compared to the ones you can perform on a collection.
E.g.  
The _ifPresent_ method is equivalent to the _forEach_ but has a strange name to it.  
_IfPresent_ sounds like it should return a _boolean_ not have a side effect by taking a consumer
```java   
ifPresent(Consumer<? super T> consumer)
```
I pretty much see the _Option_ as a single/empty sized collection and it should therefore behave as a collection.  
Also the rather iffy way of constructing an _Optional_ bugs me.  
```java   
Optional.of(...)
//and 
Optional.ofNullable(...)
```
If you would supply a _null_ value to the _of_ method it would throw a NullPointerException.  
This is just odd, why would you have an _Optional_ that anyways only can be of type _Some_?  
So you as programmer is forced to use the _ofNullable_ method in case you want to avoid null checking your input.  

Anyways these are some of the things that I don't like about the _Optional_ implementation hence my own more Scala like _Option_ is provided.