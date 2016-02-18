# About PLASMA-UMass

The <a href="http://plasma.cs.umass.edu/" target="_blank">PLASMA Lab at the University of Massachusetts</a> is a research lab that explores ways to make programming languages <a href="http://queue.acm.org/detail.cfm?id=2333133" target="_blank">faster, safer, and easier to use</a>.  Our software also allows programmers to easily build fast and safe applications in emerging domains like crowdsourcing, web portability, and computational social science.  All of our projects aim to positively impact people _outside_ of the programming languages community, often with a distinct aim for social good.

Our work appears in top CS publications such as <a href="http://journals.inf.ed.ac.uk/pldi2014/" target="_blank">PLDI</a>, <a href="http://2014.splashcon.org/track/oopsla2014" target="_blank">OOPSLA</a>, <a href="http://asplos13.rice.edu/" target="_blank">ASPLOS</a>, <a href="http://2014.icse-journals.org/" target="_blank">ICSE</a>, and <a href="http://ase2014.org/" target="_blank">ASE</a> and has won numerous awards, most recently, <a href="http://www.nsf.gov/news/news_summ.jsp?cntn_id=133191&org=NSF" target="_blank">best paper at OOPSLA 2014 for our SurveyMan project</a> and <a href="http://pldi14-aec.cs.brown.edu/" target="_blank">distinguished artifact at PLDI 2014 for our Doppio project</a>.  Our <a href="http://dl.acm.org/citation.cfm?id=2384663" target="_blank">paper on the AutoMan project</a> was also recently selected to appear in the *Research Highlights* section of *Communications of the ACM*.

We are looking to recruit talented GSoC students to help us push the state-of-the-art in programming language design and implementation.  We plan to merge all code contributed by GSoC students into our open source projects for dissemination to the general public.  Whenever relevant, we gratefully acknowledge \[<a href="http://dl.acm.org/citation.cfm?id=2660207" target="_blank">1</a>,<a href="http://dl.acm.org/citation.cfm?id=2594293" target="_blank">2</a>\] the work of our GSoC students in peer-reviewed scientific reports.

## Past GSoC successes

-----

#Ideas

We've prepared the following list of projects that are of most interest to us.  Students may also propose their own variations on these projects:

* [Browsix](https://github.com/plasma-umass/browsix) [&#x25BC;](#doppio-doppiojvm): A Unix-like operating system for the browser
  * [An init system &#x25BC;](#browsix-init)
  * [DBus &#x25BC;](#browsix-dbus)
  * [Microkernelize &#x25BC;](#browsix-microkernel)
* [Rehersal](http://conf.researchr.org/event/pldi-2016/pldi-2016-papers-rehearsal-a-configuration-verification-tool-for-puppet)[&#x25BC;](#surveyman): a configuration verification tool for puppet
* [SurveyMan](https://github.com/etosch/SurveyMan)[&#x25BC;](#surveyman): a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale
  * [R Interface &#x25BC;](#r-interface)
  * [Blocks Language Front End &#x25BC;] (#blocks-language-front-end)


Please [get in touch][googlegroup] if you are interested in working on any of these projects. We'll be happy to give feedback on your application, and to get you started on small bugs. Also, take some time to read Google's [advice for students][googadvice].

Please use our [[Application Template]] for your project proposal.

[googlegroup]: https://groups.google.com/forum/?fromgroups#!forum/plasma-umass-gsoc
[googadvice]: https://code.google.com/p/google-summer-of-code/wiki/AdviceforStudents

-----

# Browsix

...

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (We use [TypeScript](http://www.typescriptlang.org/), but it maps directly into JavaScript. You'll quickly learn to love it. :) )
* Experience with Go
* The ability to recover from terrible unexpected surprises lurking in the deep dark of most complex systems (we'll be there for emotional support).

# Ideas

We have a large number of ideas, but only a few developers on the project to implement them. Below, we list the most significant ideas that are currently on our wishlist. Outside of this list, there are a million different directions in which you can take your project; Doppio opens the door to many possibilities!

## Implement an init system for Browsix

### Technical Challenges

### Ideal Skills

### Starter Task

## Implement DBus for Browsix

### Technical Challenges

### Ideal Skills

### Starter Task


-----

# SurveyMan

SurveyMan is a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale. We provide support for deploying web surveys on crowdsourcing platforms (such as Mechanical Turk) and locally hosted servers.

Our target users are social scientists and market researchers. These populations have varying expected technical skill and preferred tools.  SurveyMan reduces the burden of writing and deploying surveys for these users.

# Ideas

## R Interface

R is the lingua franca of programming languages for statistical analyses in the social sciences.  Right now, to use SurveyMan results in an R analysis, a user must run SurveyMan, feed the results into R as a CSV, and perform the analysis separately.  This process is particularly cumbersome when a user wants to monitor a survey's progress as it runs.  By allowing users to encode SurveyMan surveys *in the R programming language*, we can improve the integration, making SurveyMan more appealing to the large base of R programmers in the social sciences.

### Technical Challenges

* The SurveyMan runtime system runs on the Java Virtual Machine, and external code needs to be called using the <a href="http://docs.oracle.com/javase/7/docs/technotes/guides/jni/index.html" target="_blank">Java Native Interface</a>.  Likewise, R has its own runtime and <a href="http://cran.r-project.org/doc/manuals/R-exts.html" target="_blank">native interface</a>.  These two runtimes will need to be glued together using C, and then hooked into SurveyMan using Java.
* We will need to design an API for R users.  We would like this interface to be more than just functional.  We want it to be easy to use.  We have a prototype interface in development for Python, which could be used as a model, but we are open to suggestions.

### Ideal Skills

* C/C++, Java, and R programming experience
* Experience writing R libraries is a plus, but not required
* An interest in designing easy-to-use programming abstractions

### Starter Task
If you are interested in this idea, please check out the [SurveyMan Starter Task](https://github.com/SurveyMan/SurveyMan/wiki/Google-Summer-of-Code-2015-Starter-Task), which will get you acquainted with the SurveyMan language and runtime system.

## Blocks Language Front End

SurveyMan's type system allows for a surprising level of complexity when designing surveys. This complexity can be overwhelming to users when they construct surveys as csvs. The control flow of the survey may be especially confusing to non-programmers.

A visual front end to SurveyMan would greatly impact adoption among non-programmers. We envision a drag-and-drop web interface where users generate instances of the types in our language, and combine them to form surveys. The system will use visual cues, like shape and color, to indicate types and legal operations. Once completed, the surveys will be exported to json. See this [blog post](http://blogs.umass.edu/etosch/2014/03/19/creating-sophisticated-online-surveys-a-case-study/) on a graphical representation of a SurveyMan survey.

### Technical Challenges
* [surveyman.js](https://github.com/SurveyMan/surveyman.js) contains a Javascript representation of the survey. It expects to be fed a JSON representation, generated by the [SurveyMan](https://github.com/SurveyMan/SurveyMan) compiler. [surveyman.js](https://github.com/SurveyMan/surveyman.js) will need to be augmented to perform some of the static checks that [SurveyMan](https://github.com/SurveyMan/SurveyMan) performs. The blocks language will differ in that it checks for correctness incrementally. 
* Small surveys can be displayed in their entirety. However, we will need to devise creative ways of displaying relevant information for larger surveys, without losing a sense of the overall structure.
* A feature that is not present in [SurveyMan](https://github.com/SurveyMan/SurveyMan), but would be critically important for a visual front end is the ability to reuse pieces of data, like answer options. Consider a survey that contains all Yes/No questions. Dynamically adding block, question, or answer option templates as "types" would be very useful.

### Ideal Skills
* Some familiarity with functional languages and/or language design.
* Experience with Javascript and CSS. Interested in working with technologies like [ReactJS](http://facebook.github.io/react/).
* Basic understanding of how to build a dynamic web page.

### Starter Task
If you are interested in this idea, please check out the [SurveyMan Starter Task](https://github.com/SurveyMan/SurveyMan/wiki/Google-Summer-of-Code-2015-Starter-Task), which will get you acquainted with the SurveyMan language and runtime system.

-----

# Rehersal

Rehearsal is a system used to verify that Puppet programs are deterministic and idempotent. Puppet is a language used for system verification. The programmer specifies a set of resources (files, packages, services, etc.) to apply to a system and a set of dependencies between resources. Puppet may apply the resources in any order that respects the dependencies. When a necessary dependency is left out, it often leads to non-deterministic output. 

Rehearsal models Puppet programs (aka manifests) as operations over a file system using a language we call FS. FS programs are converted to SMT formulas and we use the Z3 theorem prover in order to verify determinism and idempotence.

##Ideas

###Techini