The _Try_ type represents a computation that may either result in an exception, or return a successfully computed value.   
Typical use case is situations where parallel computation takes place resulting in more than one response where it's possible that one or more computations fail.  
Though it might not be desirable to raise an exception for failed computations hence the _Try_ acts a place holder for a response that is either failed or successful.  
Instances of _Try_, are either an instance of _Success_ or _Failure_.

#Success

#Failure

#Examples