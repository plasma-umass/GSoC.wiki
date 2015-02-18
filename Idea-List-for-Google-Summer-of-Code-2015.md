We are looking forward to working with students on the following
exciting projects:
* [AutoMan](http://www.automan-lang.org)[&#x25BC;](#automan): a language for programming with people
  * [AutoMan Monitoring and Debugging Plugin for IntelliJ IDEA &#x25BC;](#automan-monitoring-and-debugging-plugin-for-intellij-idea)
  * [Support for a Java API &#x25BC;](#support-for-a-java-api)
  * [Support for a Web API &#x25BC;](#support-for-a-web-api)
  * [Support for Additional Crowd-Labor Backends &#x25BC;](#support-for-additional-crowd-labor-backends)
  * [Support for a Simulator / Trace Replayer &#x25BC;](#support-for-a-simulator--trace-replayer)
* [Doppio](http://doppiojvm.org) ([GitHub Link](https://github.com/int3/doppio))[&#x25BC;](#doppio): a *complete* JVM in TypeScript
  * [Improve Doppio's native method interface &#x25BC;](#improve-doppios-native-method-interface)
  * [Interoperability with GWT's JSNI &#x25BC;](#interoperability-with-gwts-jsni)
  * [Java 7/8 Support &#x25BC;](#java-78-support)
  * [Move socket support into separate library. &#x25BC;](#move-socket-support-into-separate-library)
  * [Build a Stepping Debugger &#x25BC;](#build-a-stepping-debugger)
* [SurveyMan](https://github.com/etosch/SurveyMan)[&#x25BC;](#surveyman): a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale
  * [R Interface &#x25BC;](#r-interface)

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

-----

# AutoMan

*AutoMan* is an embedded domain-specific language for Java/Scala that allows
programmers to transparently combine
human expertise with traditional computer programs. This hybrid
computing platform provides a way to solve many hard AI problems,
such as vision, motion planning, and natural language understanding using humans,
right now. *AutoMan* integrates human-based computation into a standard
programming language as ordinary function calls, which can be intermixed
freely with traditional functions. *AutoMan* abstracts away many of the
issues that make working with human labor challenging, such as
scheduling, payment, and quality control, letting the programmer focus
on solving the problem at hand.

*AutoMan* is currently implemented as a Scala library. Scala is a
relatively new OO/functional language which runs on top of the Java
Virtual Machine (JVM).

# Ideas

Hybrid human-computer programs are a new and exciting area of research,
and we have lots of ideas for making the system easier to use, more
accessible to non-Scala programmers, and more adaptable to the kind of
workload desired by system builders.

## AutoMan Monitoring and Debugging Plugin for IntelliJ IDEA

*AutoMan* allows programmers to write sophisticated human-computer programs that look very much like ordinary Scala programs.  Nonetheless, humans behave very differently than computers, and sometimes defy a programmer's expectations.  When a human-computer program is in the early stages of its development, it is often helpful to be able to monitor and debug that program as it executes so that further refinements can be made.  While *AutoMan* produces copious status messages on STDERR, these messages are hard to understand, especially for programs that manage hundreds or thousands of workers.

We would like to develop a prototype plugin for IntelliJ IDEA that allows programmers to watch an *AutoMan* program as it runs, step into code for certain events, and even possibly intervene on running tasks (e.g., by manually supplying answers).  This project combines traditionally very different aspects of computer science: programming languages, human factors, and software engineering in a novel way, and we think it will be very exciting to work on.

For reference, we have an initial prototype, built as a web interface instead of an IDE plugin, [here](https://bitbucket.org/btamaskar/automan-debugger).

### Technical Challenges

*   We already have a basic information-reporting facility in *AutoMan*, that allows information to be exported (e.g., a debugging/visualization plugin for IntelliJ).  But that plugin probably needs refinement as we discover useful things to monitor/visualize.  This will require some hacking in Scala.
*   We only know the basics of IntelliJ plugin development; an interested GSoC student will need to step up and do most of the legwork in researching and designing the IntelliJ plugin.
*   We are very interested in adding predictive capabilities to the IntelliJ plugin.  This will require either a familiarity or interest in learning some statistics/machine learning.

### Ideal Skills

* Experience with the Scala programming language.
* Experience developing IDE plugins is a major plus.
* Experience using a debugger, like [GDB](http://www.gnu.org/software/gdb/) or the one present in IntelliJ IDEA.  Experience using a visual debugging tool like [GNU DDD](http://www.gnu.org/software/ddd/) a major plus.
* An interest in creative information display.

## Support for a Java API

*AutoMan* is implemented as a Scala library and domain-specific language
(DSL). While we feel that Scala is a great language, we understand that
many programmers may be deterred by the need to learn a new programming
language just to use our library.

We would like an intern to build a Java interface to allow non-Scala
programs to use AutoMan code. This would also allow other JVM
languages, such as Jython and JRuby to use AutoMan, extending its
applicability to many new programmers.

### Technical Challenges

*   In principle, Scala is already callable by Java code, however the
    Scala API was designed with Scala in mind, so using Java will be
    awkward, as it lacks a few features used extensively by *AutoMan*,
    such as lambdas. An interested intern will need to be creative to
    make *AutoMan* both easy and expressive on the Java platform.

### Ideal Skills

* Experience with Java and Scala.
* Experience with Mechanical Turk.
* A good eye for elegant API design.

## Support for a Web API

*AutoMan* currently requires programmers to write their applications
    as persistent server daemons. While *AutoMan* makes this relatively
    easy, it's a simple fact that interested programmers may not have
    access to an always-on machine that can operate in this fashion.
    Instead, we would like *AutoMan* to be available to clients as a web
    service. Users would then submit jobs to the *AutoMan* web service
    which are then handled asynchronously from the end-user's program.
    This frees the programmer to write programs which can then
    periodically collect completed jobs from the web service.

### Technical Challenges

* The task scheduler and crowdsourcing backend infrastructure will
    need to be split from the client interface.
* A RESTful *AutoMan* web API will need to be designed.
* Users may be wary about sharing their AWS credentials with the
    party running the *AutoMan* web service. We will need to design a
    system that either abstracts these details away or securely handles
    authorizing the web service on the client's behalf.

### Ideal Skills

* Experience with Scala.
* Experience with REST APIs.
* Experience with Mechanical Turk.

## Support for Additional Crowd-Labor Backends

*AutoMan* currently uses Mechanical Turk to recruit workers who
    perform tasks. We would like to expose some additional labor pools
    to *AutoMan* to allow the system to choose labor that may be more
    appropriate for the programmer's task. These services vary by labor
    latency, worker expertise, cost, and worker persistence.
    Additionally, some of these services attempt to do some of their own
    quality control, which may complicate interaction with *AutoMan*.

*   ODesk ([https://www.odesk.com/](https://www.odesk.com/))
*   MobileWorks ([https://www.mobileworks.com/](https://www.mobileworks.com/))
*   SamaSource ([http://samasource.org](http://samasource.org))
*   ClickWorker ([http://www.clickworker.com/en](http://www.clickworker.com/en))
*   ShortTask ([http://shorttask.com/](http://shorttask.com/))
*   CrowdFlower ([http://crowdflower.com/](http://crowdflower.com/))
*   Many, many others!

### Technical Challenges

*  Labor recruitment APIs vary widely from service to service. While
    AutoMan was designed to make it easy to abstract away differences in
    these services, we may find that our view of the world is too
    focused on the way Mechanical Turk works.
*   Our scheduler currently assumes that the programmer only wants to
    use one service at a time. We would like AutoMan to be able to
    dynamically choose the backend without requiring the user to specify
    in advance.
*   Allowing multiple backends complicates the payment model, since
    users will need credentials on all of those systems, and the
    scheduler will need to be aware of possibly different budget
    constraints for each backend. Making it easy for a programmer to
    concisely specify these details will be important from a usability
    standpoint.

### Ideal Skills

* Experience with Scala.
* Experience with REST APIs.
* Experience with Mechanical Turk. Experience with other services a BIG plus.

## Support for a Simulator / Trace Replayer

Presently, *AutoMan* programs are cumbersome to debug.  We make heavy use of the sandbox mode for Mechanical Turk.  The basic process works like this:

1. Start an *AutoMan* program with the MTurk **requester sandbox** backend.
2. Login to the **worker sandbox** backend and perform a HIT.
3. Repeat #2 using a different sandbox account for each HIT until *AutoMan* is triggered to perform its next action.

We make step 2 a little easier by using a custom web browser that allows us to keep multiple browser sessions open, however this really is a hack.  It would be better if *AutoMan* testing were done entirely locally.

A better solution would to short-circuit the backend to a simulator which provides answers instead.  If we think of the simulator as a library which plays back an *AutoMan* execution trace, then this allows us to do two things:

* Record traces from real executions and play them back in _simulator mode_ to debug *AutoMan* programs.
* Generate traces from statistical distributions of answers (binomial, multinomial, or categorical distributions, depending on the QuestionType) which we can then replay in _simulator mode_ to both fuzz-test *AutoMan* and to evaluate new quality control schemes.

### Technical Challenges

*  *AutoMan* currently uses a couple databases to store memoized Answers as well as traces for our experiments.  These two should be unified and augmented with the additional information required for trace replay.

### Ideal Skills

* Experience with Scala.
* Experience using a persistence library with Java/Scala.  We currently use ActiveObjects, which is a lot like the ORM library used in Ruby on Rails.
* At least a passing knowledge of probability theory.  If you know the difference between drawing a random number from a uniform distribution vs. drawing a number from a normal distribution, then you probably have the requisite knowledge.  If you actually know the difference between binomial, multinomial, and categorial distributions, then PLEASE APPLY NOW.
* Experience with Mechanical Turk a plus.

### More Information

*   Mechanical Turk API documentation may be found here:
   [https://developers.google.com/google-apps/spreadsheets/](http://aws.amazon.com/documentation/mturk/)
*   Documentation for the Mechanical Turk SDK, which AutoMan uses to
    communicate with MTurk may be found here:
     [http://aws.amazon.com/code/695](http://aws.amazon.com/code/695)
*   Information about ActiveObjects: [http://java.net/projects/activeobjects/pages/Home](http://java.net/projects/activeobjects/pages/Home)
*   Our paper about AutoMan, published at OOPSLA 2012, may be found
    here:
    [https://web.cs.umass.edu/publication/details.php?id=2283](http://dl.acm.org/citation.cfm?id=2384663&CFID=153428)
*  AutoMan code may be found on our GitHub page. Feel free to give it a try!
     [https://github.com/dbarowy/AutoMan](https://github.com/dbarowy/AutoMan)

-----

# CheckCell

*Checkcell* is a tool used to find input errors in spreadsheets. The
tool functions as a plugin for Microsoft Excel, written largely in
C\#.NET.

Spreadsheet errors can have a range of consequences, from the relatively
benign, like small rounding errors, to the profound, like major losses
in financial transactions. Using a combination of program analysis and
statistical hypothesis testing, *Checkcell* flags those input values
which are likely to cause miscalculations severe enough to lead a user
to a wrong conclusion about their data.

# Ideas

## Write a Partial Recomputation Engine

Presently, CheckCell relies on Excel's own computation engine to explore the effect of altering function inputs.  While this works well, Excel's API is extremely expensive to call, and thus there is a very high overhead when doing these recomputations.  For thread-safety, Excel also serializes all accesses to the Excel objects, which means that parallel recomputation is currently not possible despite the fact that data debugging is an embarrassingly parallel algorithm.

We would like a GSoC to build a spreadsheet calculation engine to allow us to better utilize parallelism in CheckCell.  The following things will need to be done:

* Reimplement a large number of Excel functions.  There should be a fallback mechanism (i.e., use Excel) to handle functions that we do not implement.  We have a small codebase started by a different GSoC student that can be used
* The recomputation engine should use the graph (specifically, a DAG) of the computation generated by CheckCell in order to determine which subgraphs don't need to be recalculated, thus allowing efficient partial recomputation.
* Ideally, the engine should be written in a way that does not rely on Excel specifically, so that CheckCell the same system can be used with other spreadsheet software packages (e.g., OpenOffice).

### Technical Challenges

* Our [parser](https://github.com/plasma-umass/parcel) will need to be extended to handle new functions, one at a time.  This parser is written in F# using [FParsec](http://www.quanttec.com/fparsec/).
* Excel's APIs and object model are poorly designed, and do not make good use of the type-safety features in modern managed languages like C#.  We have attempted to abstract away many of these problems in CheckCell, but it is possible that our abstraction is leaky and will need to be further refined.
* Reimplementing Excel's many functions will require a deep understanding of their semantics, which in some cases is poorly documented.  It will be essential to have a comprehensive test suite to ensure that we do the same thing as Excel.

### Ideal Skills

* Experience with C# is **required**.  Experience with F# is a **major plus**.
* Familiarity with Visual Studio's test suite is **required**.
* Familiarity with Excel's API is **recommended**.
* Some knowledge of programming language design (parsers, code transformers, etc.) is a **plus**.