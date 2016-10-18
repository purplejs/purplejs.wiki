
PurpleJS is a simple and capable framework for creating performant web applications without leaving Javascript. It is created in Java to give the flexibility and performance Java provides.

In this post I will go trough how to get started building your first web-application in PurpleJS. First off, we need to install two things: [Java SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Gradle](https://gradle.org/gradle-download). Java is needed since PurpleJS is build on Java - that does not mean that you will ever need to program in Java, it's only the runtime. Gradle is a build-system that is used for building applications in PurpleJS. 


## Setting up the project

First, we need to setup the project. Create a directory to hold the project files - like `myapp`. Go into the directory and create a file called `build.gradle`. This file should contain the following:

```
plugins {
  id "io.purplejs.boot" version "0.7.0"
}
```


* What is PurpleJS
* What should we build?
* Installing Java and Gradle
* build.gradle
* 
* Pointer to some examples

