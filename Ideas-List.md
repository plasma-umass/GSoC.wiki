We are looking forward to working with students on the following
exciting projects:
* [AutoMan](http://www.automan-lang.org): a language for programming with people
* [CheckCell](http://www.checkcell.org): a "data debugging" plug-in that finds data bugs in spreadsheets
* [Doppio](http://doppiojvm.org) ([GitHub Link](https://github.com/int3/doppio))[&#x25BC;](#doppio): a *complete* JVM in TypeScript
* [BrowserFS](https://github.com/jvilk/browserfs)[&#x25BC;](#browserfs): a full-featured file system in the browser
* [Synoptic](http://synoptic.googlecode.com): a tool to extract visually informative models from raw logs
* [SurveyMan](https://github.com/etosch/SurveyMan)[&#x25BC;](#surveyman): a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale

Please [get in touch][googlegroup] if you are interested in working on any of these projects. We'll be happy to give feedback on your application, and to get you started on small bugs. Also, take some time to read Google's [advice for students][googadvice].

Please use our [[Application Template]] for your project proposal.

[googlegroup]: https://groups.google.com/forum/?fromgroups#!forum/plasma-umass-gsoc
[googadvice]: https://code.google.com/p/google-summer-of-code/wiki/AdviceforStudents

-----

# Doppio

Doppio is a full-featured Java Virtual Machine interpreter written in TypeScript, a typed dialect of JavaScript, that runs in the browser. It adheres closely to the Java Virtual Machine specification in order to have compatibility with unmodified programs and languages that run on the JVM.

Because Doppio is written and maintained by a very small team, your Google Summer of Code project has the possibility of making a large impact on our users. You will also have the ability to poke at portions of the code base not directly relevant to your project, if you wish. Previous GSoC students have improved our build process and fixed bugs that weren't directly related to their projects.

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (We use [TypeScript](http://www.typescriptlang.org/), but it maps directly into JavaScript. You'll quickly learn to love it. :) )
* Experience with Java
* The ability to recover from terrible unexpected surprises lurking in the deep dark of most complex systems (this includes the JVM specification, the Java Class Library, and Doppio itself).

# Ideas

We have a large number of ideas, but only a few developers on the project to implement them. Below, we list the most significant ideas that are currently on our wishlist. Outside of this list, there are a million different directions in which you can take your project; Doppio opens the door to many possibilities!

## Improve Doppio's native method interface

When you run a Java program, it interacts with classes in the Java Class Library that are mostly written directly in Java. However, a small portion of methods in the Java Class Library are actually written in C++. Doppio must reimplement these methods directly in JavaScript.

Currently, all of these native methods [live in one file](https://github.com/int3/doppio/blob/master/src/natives.ts), which works fine for now. However, a number of users want to be able to write their *own* native methods for the programs they run on Doppio. Right now, these users must fork Doppio and modify the `natives.ts` file directly. This is not a good solution.

This project would:
* Propose a way to break up the `natives.ts` file into modules.
* Propose a way to allow users to specify their own native method modules.
* Implement this modular system.
* Migrate Doppio's `natives.ts` file to this modular system.

### Technical Challenges

You will need to learn how Doppio invokes native methods living in the `natives.ts` file, including how we deal with asynchronous browser operations that may need to occur in the middle of these methods. You may also need to integrate your module system into the classloader to allow Doppio to lazily load native method modules as they are required.

### Ideal Skills

* General understanding of how virtual machines work.
* Understanding of how asynchronous (callback-based) web browser APIs work.

## Interoperability with GWT's JSNI

GWT is the [Google Web Toolkit](http://www.gwtproject.org/). GWT compiles Java code directly to JavaScript. Unlike Doppio, GWT does not provide programs with operating system abstractions such as the file system or network sockets. GWT also does not support running existing Java software, multithreaded code, or simulating synchronous blocking Java APIs in terms of the asynchronous APIs available in the browser.

However, GWT has a fairly extensive standard library, and a well documented interface for crossing the Java<->JavaScript boundary called the [JSNI](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJSNI.html).

This project would involve:

* Investigating the feasibility of supporting JSNI methods in Doppio.
* Proposing an architecture for calling JSNI methods from Doppio.
* Implementing this architecture in Doppio.

### Technical Challenges

You will need to learn the difference between how Doppio's native methods work, and how GWT's native methods work. You will also need to reconcile differences between how Doppio and GWT represent Java objects in JavaScript, and write functionality to convert between the two.

It is also entirely possible that supporting JSNI in its full generality is too much for a summer project. You will need to take responsibility for determining how much of the problem that you can bite off in one summer.

### Ideal Skills

* Familiarity with JavaScript data structures, features, and limitations.
* Familiarity with how language implementations represent objects in the language at a low level.

## Java 7/8 Support

Doppio currently implements the Java Virtual Machine as described in [The Java Virtual Machine Specification, Second Edition](http://docs.oracle.com/javase/specs/jvms/se5.0/html/VMSpecTOC.doc.html). In order to support Java 7 and Java 8, it will need to update to [The Java Virtual Machine Specification Java SE 7 Edition](http://docs.oracle.com/javase/specs/jvms/se7/html/index.html).

To do this completely, you would need to:
* Add support for the new `invokedynamic` opcode.
* Add support for new items in the `ConstantPool`.
* Migrate our existing native methods for the Java 6 Java Class Library to the Java 7 or Java 8 Java Class Library.
* Identify any other areas of the JVM that need to be altered to support the updated version of the JVM.

In reality, we expect a GSoC project to identify a portion of this upgrade that can be implemented over the summer without breaking compatibility with Java 6.

### Technical Challenges

You will need to become intimately familiar with Doppio's control flow (method calls, exceptions, native methods, etc) and the differences between the JVM versions.

### Ideal Skills

* Familiarity with how language runtime systems and/or virtual machines operate.
* Ability to understand the technical writing contained in the JVM Specification (it takes a bit to get used to).

## Move socket support into separate library.

Over the last summer, we had an excellent Google Summer of Code student implement Java's TCP socket API in Doppio using WebSockets. As a result, Doppio can communicate over the network to other programs.

However, this work is tightly coupled with Doppio itself. As a result, it cannot be reused for other language implementations or from within JavaScript easily.

This work would take the existing socket support, and:

* Move it into a separate library.
* Implement a relevant portion of the [Node Socket API](http://nodejs.org/api/net.html#net_class_net_socket) using WebSockets.
* Change Doppio's networking implementation to use this library.

### Technical Challenges

You will need to become very familiar with Node's socket API, including any odd corner cases or design decisions. Ideally, your implementation will be able to reuse any existing unit tests present in the NodeJS source code.

You will also need to become familiar with how Doppio's native methods work in order to reimplement the needed methods in terms of the new library.

### Ideal Skills

* Familiarity with TCP sockets.
* Familiarity with WebSockets, and how they differ from vanilla TCP connections.
* Experience using Node, especially the Socket API.

## Build a Stepping Debugger

Doppio lacks any sophisticated debugging support. Whenever we discover a bug or odd behavior, we need to creatively set breakpoints in a JavaScript debugger to isolate the issue, which takes much longer than it should.

This project would implement a stepping debugger in Doppio. Meaning, a Doppio developer will be able to specify a location that Doppio should pause execution on, and then step through the bytecode instructions -- one by one.

The interface would be a web page, and should display information that debuggers typically present, e.g.:

* Information about the *stack* (methods on the stack, local variables, etc.)
* Information about the *current method* (current bytecode instruction, instructions in the method, etc.)
* Information about *objects* referenced from the stack / classes / etc.
* Information about *other threads* that are currently executing.

Since completing this project would likely take longer than a summer, the student will determine a part of this project to tackle over the summer. We suggest focusing on the interface and how you present the data before implementing the actual stepping debugger.

### Technical Challenges

The main challenge to this work is *not* that it requires significant changes to Doppio. The main challenge is actually collecting and presenting all of the information required to make the debugger useful. Doppio exposes all of the information required for this interface, but the student will need to learn how to collect this into one place and present it effectively.

### Ideal Skills

* Experience with debuggers and their typical user interface.
* Web development skills, especially having an eye for clearly presenting data.
* Familiarity with programming language implementation.


-----

# BrowserFS

BrowserFS unifies many sources and sinks of data under a consistent file system abstraction, and exposes this functionality through an implementation of the [NodeJS File System API](http://nodejs.org/api/fs.html). Using BrowserFS, programs can interface with localStorage, the HTML5 FileSystem, Dropbox, ZIP files, and read-only files available on the HTTP server -- without needing to interface directly with any of these technologies.

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (we actually use [TypeScript](http://www.typescriptlang.org/), but it doesn't take long to learn)
* Familiarity with file systems, and writing programs that interact with them. Especially if you have ever used the NodeJS file system API, or the C API that it is based off of.

# Ideas

## GWT frontend

BrowserFS is currently compatible with [Doppio JVM](https://github.com/int3/doppio) and [Emscripten](https://github.com/kripken/emscripten). As a result, programs written in Java and C/C++ are able to use BrowserFS to interface with many different data storage technologies.

This project would implement a GWT frontend to BrowserFS that allows GWT programs to read and write to the file system. Ideally, the project will implement a portion of the Java `File` API, allowing existing Java programs that interact with files to interact with BrowserFS using GWT.

The student will need to examine the Java File APIs to determine how we should approach this problem. It's possible that we will be able to reuse portions of the Java Class Library directly, and rewrite parts to make it simpler to implement.

### Technical Challenges

You will need to become familiar with how GWT works, especially its [JavaScript Native Interface](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJSNI.html). You will also need to become familiar with Java's File APIs.

### Ideal Skills

* Experience with Java.
* Experience with GWT.

## Cloud storage backend for Google Drive

We currently provide a cloud storage backend for [Dropbox](https://github.com/jvilk/BrowserFS/blob/master/src/backend/dropbox.ts). This project would implement a similar backend for Google Drive.

Implementing a backend with read/write support in BrowserFS is actually fairly straightforward. It requires implementing about 10 methods (see the [Dropbox backend](https://github.com/jvilk/BrowserFS/blob/master/src/backend/dropbox.ts)). This would be the first goal for the project, and is enough work for one summer.

The second goal for the project, a stretch goal, is to make the backend more efficient. There are auxiliary methods that you can implement in order to do this. There are also more advanced optimizations that you can do. For example, you can use Google Drive's support to download only *portions* of a file to prevent downloading more data than needed.
 
### Technical Challenges

The main technical challenge in this work will be to learn how to effectively communicate with Google Drive via its [RESTful API](https://developers.google.com/drive/v1/reference/) to list/download/upload/etc. files. Once you learn how to do that, implementing the file system should not be too difficult. BrowserFS provides many useful tools for most of the common tasks that file systems need to do.

### Ideal Skills

* Experience with RESTful web services. The [Google Drive API](https://developers.google.com/drive/v1/reference/) is exposed as a RESTful web service.

## Speed regression test suite

BrowserFS has a decently complete unit testing suite, but it does not have any benchmarks to measure its performance. This project would involve:

* Designing and implementing a suite of benchmarks to exercise different file system use cases and scenarios.
* Implementing a benchmark suite runner that can be run automatically.
  * The runner should produce benchmark results as a JSON object.
* Running the benchmark suite over a set of past commits to track how BrowserFS's speed has changed over time in multiple browsers.
* [Extra] Design and implement a web frontend that parses the JSON data and presents it in a useful form.

We recommend that the student work *backward* -- e.g. implement the benchmark suite runner before the actual benchmark suite. A successful student will produce a working benchmark suite runner, and a suite of basic benchmarks.

### Technical Challenges

The main technical challenge is designing and implementing the test suite runner, especially since BrowserFS has many asynchronous APIs. We use a fairly simple system in the test runner that can be reused that involves counting the number of asynchronous API calls that are pending; when the count hits 0, we trigger a callback. Once that issue is surmounted, the next challenge is integrating the benchmark runner into our build system to make it easy to run.

### Ideal Skills

* Experience with writing performance benchmarks.
* Experience with JavaScript build systems (we use [Grunt](http://gruntjs.com/)).
* [Extra] Experience with web page design/development.

-----

# SurveyMan

SurveyMan is a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale. We provide support for deploying web surveys on crowdsourcing platforms (such as Mechanical Turk) and locally hosted servers.

Our target users are social scientists and market researchers. These populations have varying expected technical skill and preferred tools, which must be addressed in the SurveyMan front end.

# Ideas

## R Interface

R has become the lingua franca of statistical analyses in the social sciences. Currently a user must run SurveyMan in a separate process and query a results file if she is interested in intermediate results. In R, this means that she must continually reload her dataframe from a file to update her analyses, which may cause re-computation of expensive functions data. Since the rate of survey response varies widely depending upon the backend and the nature of the survey, it would be beneficial to communicate with the SurveyMan runtime system directly.

### Technical Challenges

The SurveyMan runtime system runs on the JVM, which may make it difficult to communicate with R. The developer will also have to consider the usability of an R interface. We currently have a Python interface in development, which can be used as a model for how a typical user might interact with the system.

### Ideal Skills

* Experience writing R libraries
* Network programming

## Web Interface

Designing surveys programmatically isn't ideal for some of our users. We would like to be able to provide a web interface for designing and deploying the survey. Ideally this would be a graphical interface, where users can graphically build surveys according to question type and question flow. The user would then submit the survey to the underlying SurveyMan server, which would email him with responses.

## Design Challenges

This interface is designed for non-programmers. It needs to be intuitive and clearly convey the semantics of surveys. We will need an intermediate web server to take the JSON that is produced and pass it over to the SurveyMan runtime system. This web server will need to manage an instance of SurveyMan for each user. Consequently, it will need to have a notion of sessions and accounts.

## Ideal Skills

* Experience web programming (we recommend writing the web server in Clojure)
* Background and appreciation for UX concerns

## Spreadsheet Plugin

Many researchers express their survey data in spreadsheets, or csv format. We have implemented a tabular programming language for designing surveys that has been designed to add as little as possible to our users' typical workflow. While this language involves very little augmentation of an existing survey in csv format if that survey is short, it can become error-prone and cumbersome for a sufficiently complex survey.

### Design Challenges

The plugin should illustrate control flow of the survey without overwhelming the user. It may be beneficial to hide some data from the user.

### Ideal Skills

* Experience with C# or Java, and Javascript
* Background and appreciation for UX concerns

-----
