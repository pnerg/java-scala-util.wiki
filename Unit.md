Represents the type _scala.Unit_. 
The usage of _Unit_ is for situations where one returns types such as _Try_ or _Future_ that are not meant to hold a value.  
E.g.

```java
Try<Unit> deleteSynchronous(String id)
Future<Unit> deleteAsynchronous(String id)
```

The example illustrates deleting something but the only thing we care of is if the operation was successful.  
This becomes very apparent with the asynchronous method. In that case we only care if the operation is finished and successful.  
One can of course return dummy objects/values but providing _Unit_ is more concise as it clearly marks a non-value.  
Instead of creating new instances it is recommended to use the _Unit.Instance_ singleton instance.  

Also refer to the pages on [Try](Try) and [Future](Future) to find examples on writing side effecting Try and Future clauses that automatically return _Unit_
