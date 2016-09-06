This guide will give you a gentle introduction to PurpleJS by building a simple application. The fastest and simplest way to get you started with PurpleJS is to use PurpleJS Boot. 

Table of Contents:

* [Installing Required Software](#installing-required-software)
* [Initializing the Project](#initializing-the-project)
* [Implementing Main](#initializing-the-project)
* [What's Next](#whats-next)

___

## Installing Required Software

Before we get started, you will need to install some required software (if you have not already installed it). First, we need Java since PurpleJS is built on Java (and Nashorn Javascript engine). Install the following required software:

* [Java 1.8 update 92 or higher](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Gradle Build System](https://gradle.org/gradle-download/)

You will also need to have a good code editor. Here's a list of my favorite editors that you could try out:

* [IntelliJ](https://www.jetbrains.com/idea/) (free and payed editions)
* [Atom](https://atom.io/) (free)
* [Visual Studio Code](https://code.visualstudio.com/) (free). 


## Initializing the Project

First thing to do is to initialize your project. Since we are (for now) using Gradle, you will need to create a `build.gradle` file. First, create an empty directory:

```shell
mkdir myapp
cd myapp
```

Then, create `build.gradle` file and put in the following code:

```groovy
plugins {
  id "io.purplejs.boot" version "0.6.0"
}
```

After this you can now test your build. Test it by issuing the following shell command:

```groovy
gradle build
```

If you want to create a standalone project that does not require Gradle to build, execute the following:

```groovy
gradle wrapper
```

This will create a Gradle wrapper so you can execute Gradle using `gradlew` in the same folder.


## Implementing Main

...


## What's Next

...
