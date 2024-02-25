## New Changes in Java 9

Major changes

* Language
* Compiler
* JVM
* Tooling

Module System - Modularluse the JDK - Why?

* Make JDK maintainable again
* Modularize applications
* Optional

What was issue?

rt.jar i.e. Runtime JAR -> 10,000 classes entangled

```mermaid
graph TD
    JavaPrefs --> java.xml
    java.xml --> java.base
    java.sql --> java.xml
    java.logging --> java.base
```

Cyclic Dependency is not supported.

Advantages: 

* Increased Security
* Reduced footprint
* Easy deprecation
* Future Proof
* easy to skip
* Easy to experiment like jdf.incubate.httpclient in Java 9

What is module? <br/>
* name, self contained, groups related tool
* high level grouping construct
* has everything needed to execute
* Are jar files modules? No. Because there are no clearly defined boundaries.

Module JDK - Encapsulation

                            ------------------------- <br/>
Module Name.                | java.base             | <br/>
<tr/>                       ------------------------- <br/>
public exposed.             | java.logs             | <br/>
<tr/>                       | java.util             | <br/>
<tr/>                       ------------------------- <br/>
private, encapsulated       |                       | <br/>
(not accessible outside).   |                       | <br/>
                            ------------------------- <br/>
```java
module java.base {
exports java.lang; 
exports java.utils; 
---------> no requires, means there are no dependencies <br/>
}
```

```java
module java.sql {
exports javax.sql; 
exports javax.transaction.xa; 
requires java.logging;
requires java.xml;
}
```

<br/>
export takes package name <br/>
requires take module name <br/>
<br/>

```
java --list-modules

java --describe-module java.sql
```

