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

* [IntelliJ](https://www.jetbrains.com/idea/) (free and paid editions)
* [Atom](https://atom.io/) (free)
* [Visual Studio Code](https://code.visualstudio.com/) (free). 


## Initializing the Project

The first thing to do is initialize your project. Since we are (for now) using Gradle, you will need to create a `build.gradle` file. First, create an empty directory:

```
mkdir myapp
cd myapp
```

Then create the `build.gradle` file and put in the following code:

```
plugins {
  id "io.purplejs.boot" version "0.6.0"
}
```

After this you can now test your build. Test it by issuing the following shell command:

```
gradle build
```

Execute your application with the `run` command on Gradle. This will start the server and serve requests on `http://localhost:8080`.

```
gradle run
```

Point your browser to `http://localhost:8080` and notice the error. This is because you have not yet added any application logic.


## Implementing Main

The next thing to do is to create your `main.js` file. This should be placed under the `src/main/resources/app` folder. For simplicity, let's just create a simple Hello-application.

```js
exports.get = function () {
  return {
    body: 'Hello World!'
  };
};
```

After the file has been saved, head over to `http://localhost:8080` again and behold the magic! This is a very simple example, but illustrates the key points of the framework. It should be very easy to get started and build something useful. 


## What's Next

This shows a very limited example but you can head over to the [PurpleJS Examples Repository](https://github.com/purplejs/purplejs-examples) to see more examples. 

