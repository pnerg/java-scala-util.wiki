#Option
Represents optional values.  
Instances of _Option_ are either an instance of Some or None.
Some holds a non-null value whilst None holds no value.

The purpose is of _Optional/Some/None_ pattern is to replace the ugly null checking that one is forced to in Java.

An example is the Map interface in Java. Performing a get(...) on the Map will yield either the value of the key or null in case no such key exists.

In Scala you'll get an _Option_ which may contain a value or _None_ in case there was no such key.

## Some
Represents an _Option_ holding a non-null value.  
Null values are not allowed as they're by default a non-value and therefore are mapped to _None_.  
Creating _Options_ of type _Some_ is straightforward.  
Either use the implementation directly:  
```java
Option<String> option = new Some("Peter is Great!");
```  
or use the factory/apply method from _Option_:  
```java
Option<String> option = Option.apply("Peter is Great!");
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
Note the null value provided to apply will yield an _Option_ of type _None_.  
Any of the factory methods (apply/empty) methods is preferred as it will return the singleton _None_ since it anyways cannot represent a state, therefore reducing creation of unnecessary object instances.

##Examples
The most obvious use case for Options are as return type from methods instead of possible null values.  
E.g. the following operations returns a _UserData_ object if a user with the provided name exists, _None_ otherwise.
```java
Option<UserData> getUser(String userName)
```

###Replacing ugly if-not-null checks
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
