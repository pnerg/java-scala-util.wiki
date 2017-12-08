# Introduction

The aim with these _utility_ classes is to provide neat and concise programming patterns.  
Each construct is explained with examples on their own page.  
The following three types are all what is known as [container types](Containers).  
They represent various use cases, such as containing one or zero value (Option), one of two values (Either) and value or exception (Try)

* [Option/Some/None](https://github.com/pnerg/java-scala-util/wiki/option)
* [Try/Success/Failure](https://github.com/pnerg/java-scala-util/wiki/try)
* [Either/Left/Right](https://github.com/pnerg/java-scala-util/wiki/either)

For proper decoupling when performing asynchronous operations the Promise/Future concept is introduced.  
* [Promise/Future](https://github.com/pnerg/java-scala-util/wiki/Future)

## Requirements

Java 8 is required as the code builds heavily on [Lambda](http://www.oracle.com/webfolder/technetwork/tutorials/obe/java/Lambda-QuickStart/index.html) and the new [functional interfaces](https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html) provided with Java 8.

## Download
The binaries can be downloaded from [Maven Central](http://search.maven.org/).

### Maven
```xml
<dependency>
    <groupId>org.dmonix.functional</groupId>
    <artifactId>java-scala-utils</artifactId>
    <version>1.9</version>
</dependency>

```
### Ivy
```xml
<dependency org="org.dmonix.functional" name="java-scala-utils" rev="1.9"/>
```

### Gradle
```
compile 'org.dmonix.functional:java-scala-utils:1.9'
```