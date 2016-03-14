# About PLASMA-UMass

The <a href="http://plasma.cs.umass.edu/" target="_blank">PLASMA Lab at the University of Massachusetts</a> is a research lab that explores ways to make programming languages <a href="http://queue.acm.org/detail.cfm?id=2333133" target="_blank">faster, safer, and easier to use</a>.  Our software also allows programmers to easily build fast and safe applications in emerging domains like crowdsourcing, web portability, and computational social science.  All of our projects aim to positively impact people _outside_ of the programming languages community, often with a distinct aim for social good.

Our work appears in top CS publications such as <a href="http://journals.inf.ed.ac.uk/pldi2014/" target="_blank">PLDI</a>, <a href="http://2014.splashcon.org/track/oopsla2014" target="_blank">OOPSLA</a>, <a href="http://asplos13.rice.edu/" target="_blank">ASPLOS</a>, <a href="http://2014.icse-journals.org/" target="_blank">ICSE</a>, and <a href="http://ase2014.org/" target="_blank">ASE</a> and has won numerous awards, most recently, <a href="https://github.com/plasma-umass/coz">best paper at SOSP 2015 for our work in causal profiling</a>, <a href="http://www.nsf.gov/news/news_summ.jsp?cntn_id=133191&org=NSF" target="_blank">best paper at OOPSLA 2014 for our SurveyMan project</a> and <a href="http://pldi14-aec.cs.brown.edu/" target="_blank">distinguished artifact at PLDI 2014 for our Doppio project</a>.  Our <a href="http://dl.acm.org/citation.cfm?id=2384663" target="_blank">paper on the AutoMan project</a> was also recently selected to appear in the *Research Highlights* section of *Communications of the ACM*.

We are looking to recruit talented GSoC students to help us push the state-of-the-art in programming language design and implementation.  We plan to merge all code contributed by GSoC students into our open source projects for dissemination to the general public.  Whenever relevant, we gratefully acknowledge \[<a href="http://dl.acm.org/citation.cfm?id=2660207" target="_blank">1</a>,<a href="http://dl.acm.org/citation.cfm?id=2594293" target="_blank">2</a>\] the work of our GSoC students in peer-reviewed scientific reports.

-----

#Ideas

We've prepared the following list of projects that are of most interest to us.  Students may also propose their own variations on these projects:

* [Browsix](https://github.com/plasma-umass/browsix) [&#x25BC;](#browsix): A Unix-like operating system for the browser
  * [init and IPC services &#x25BC;](#implement-an-init-system-and-ipc-for-browsix)
  * [in-browser LaTeX editor &#x25BC;](#in-browser-latex-editor)
  * [Refactor into microkernel &#x25BC;](#microkernelize-browsix)
* [SurveyMan](https://github.com/SurveyMan) [&#x25BC;](#surveyman): A language and runtime system for designing, debugging, and deploying Internet-scale surveys.
  * [Spreadsheet Plugin &#x25BC;](#spreadsheet-plugin)
  * [Response Visualization &#x25BC;](#response-visualization)

Please [get in touch][googlegroup] if you are interested in working on any of these projects. We'll be happy to give feedback on your application, and to get you started on small bugs. Also, take some time to read Google's [advice for students][googadvice].

Please use our [[Application Template]] for your project proposal.

Also, [see below](#past-gsoc-successes) for additional inspiration from successful past GSoC projects.


[googlegroup]: https://groups.google.com/forum/?fromgroups#!forum/plasma-umass-gsoc
[googadvice]: https://code.google.com/p/google-summer-of-code/wiki/AdviceforStudents

-----
# Browsix

Browsix is a Unix-like operating system for the browser.  Browsix
layers a Unix-like process model on top of existing browser APIs and
provides the services you expect to be available in a
[shell](https://en.wikipedia.org/wiki/Unix_shell) or to a process
running on a traditional operating system like Linux, BSD or OSX, like
subprocess creation, a shared filesystem, pipes and sockets.

Browsix builds on the work of
[Doppio](https://github.com/plasma-umass/doppio), a project that has
successfully participated in GSoC in the past.  Doppio enables
individual programs, especially ones that run on the JVM, in the
browser. Browsix is focused on groups of communicating processes, like
you would find on your laptop or a server.  This lets us achieve two
things: we can take advantage of the parallelism available on
multi-core CPUs, and we can run a larger class of existing,
well-debugged programs in the browser without source-code changes.

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (We use
  [TypeScript](http://www.typescriptlang.org/), but it maps directly
  into JavaScript. You'll quickly learn to love it. :) )
* Experience with Unix and the command line.
* Familiarity with operating-system concepts like [system
  calls](https://en.wikipedia.org/wiki/System_call).
* The ability to recover from terrible unexpected surprises lurking in
  the deep dark of most complex systems (we'll be there for emotional
  support).

## Ideas

We have a large number of ideas, but only a few developers on the
project to implement them. Below, we list the most significant ideas
that are currently on our wishlist. Outside of this list, there are a
million different directions in which you can take your project;
Like Doppio before it Browsix opens the door to many possibilities!

### Implement an init system and IPC for Browsix

When multiple long-lived processes are involved in an application,
developers need a way to manage process lifetimes, process
dependencies, manage logging, and recover when things go wrong.  These
services are provided by [`init`](https://en.wikipedia.org/wiki/Init)
on Unix-like operating systems.  Modern Linux distributions have
standardized on an init system called
[systemd](https://www.freedesktop.org/wiki/Software/systemd/), which
enables developers to specify dependency and other metadata in simple
[config
files](http://0pointer.de/blog/projects/systemd-for-admins-3.html)
rather than as shell scripts.

In this project you will implement an init system that is compatible
with a subset of systemd's functionality in TypeScript.  This
will involve reading systemd unit files, managing processes, and
improving Browsix's support around networking.  systemd has a number
of features around lazy startup -- it can wait until a connection to a
socket is requested or a file is opened before starting a dependency.

Systemd currently exposes its management functionality over
[d-bus](https://dbus.freedesktop.org/). D-Bus is a simple, power IPC
system used in heavily in desktop Linux and ChromeOS.  As part of this
project you will implement the dbus-daemon in TypeScript, with two
goals: interacting with systemd over D-Bus, and enabling Browsix
processes to use the [desktop
notifications](https://developer.gnome.org/notification-spec/) API to
display notifications in the main browser context.


#### Technical Challenges

You will need to become very familiar with both the systemd [Unit
file](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)
specification, as well as with the guarantees D-Bus provides to
services and clients.  It is likely that in the course of designing
and developing these init and IPC systems, functionality may have to
be added or extended in the Browsix kernel.


#### Ideal Skills

- Familiarity with
  [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) systems.

#### Starter Task

If you are interested in this project, please complete the [Browsix
Starter
Task](https://github.com/plasma-umass/browsix/wiki/Google-Summer-of-Code-2016-Starter-Task),
which will get you acquainted with the Browsix environment.


### In-browser [`LaTeX`](https://www.latex-project.org/) editor

LaTeX is the backbone of academic publishing -- it gives authors
precise control over the layout of their documents.  There are
[previous efforts](https://github.com/manuels/texlive.js) that use
Emscripten to build LaTeX for the web.  This project would build on
this prior work, and would enable the traditional `pdflatex; bibtex;
pdflatex; pdflatex` sequence of commands that are typically used
to create documents with references.

In addition to ensuring these tools run on top of Browsix, you will
create a basic interactive editor, which will allow people to edit
documents and see the formatted results side-by-side.


#### Technical Challenges

The suite of TeX tools form a large codebase that does a lot of
filesystem I/O.  Ensuring these tools run acceptably may mean
investigating how emscripten [interprets
functions](https://github.com/kripken/emscripten/wiki/Emterpreter#deciding-on-which-methods-to-emterpret-for-async),
as well as optimizing hot sections of Browsix.  This project also
requires the communication and cooperation between a traditional web
application and browsix -- as such you should have a familiarity with
the event-based programming paradigm of JavaScript.


#### Ideal Skills

- Familiarity with C, Python, and emscripten.
- Proficiency in a frontend framework like [React](https://facebook.github.io/react/).


#### Starter Task

If you are interested in this project, please complete the [Browsix
Starter
Task](https://github.com/plasma-umass/browsix/wiki/Google-Summer-of-Code-2016-Starter-Task),
which will get you acquainted with the Browsix environment.  As this
is an advanced project, please choose a utility that requires you to
implement additional kernel functionality.  Additionally, please work
through the [emscripten
tutorial](https://kripken.github.io/emscripten-site/docs/getting_started/Tutorial.html)
and publish a website that includes code compiled with emscripten.
[Github Pages](https://pages.github.com/) is the recommended way to
publish the site, as it is free, but feel free to self-host.


### Microkernelize Browsix

Browsix's current design includes all shared functionality, such as
the filesystem and sockets, in a monolitic kernel that runs in the
main JavaScript context.  The main JS context can be heavily contended
-- it is also used for browser tasks like layout and rendering. Some
of the Browsix functionality needs to live in the main context, such
as subprocess creation, but much does not.  By refactoring Browsix
into a microkernel, it should be possible to improve performance while
reducing interference on the main JavaScript event-loop.

A complication is that current browser implementations may be missing
[key
optimizations](https://groups.google.com/a/chromium.org/forum/#!topic/storage-dev/7w-Y9wLx9v8)
around worker-to-worker communication.  This idea is somewhat of a
moonshot, and will require careful benchmarking, experimentation, and
documentation.


#### Technical Challenges

This task will require you to develop a deep understanding of how
operating systems and Browsix are structured.  It also will require
you to dilligently benchmark and document design choices, as the goal
is to improve overall performance rather than academic purity.


#### Ideal Skills

- Familiarity with operating-system internals.


#### Starter Task

If you are interested in this project, please complete the [Browsix
Starter
Task](https://github.com/plasma-umass/browsix/wiki/Google-Summer-of-Code-2016-Starter-Task),
which will get you acquainted with the Browsix environment.  As this
is an advanced project, please choose a utility that requires you to
implement additional kernel functionality.



-----
#  SurveyMan
[SurveyMan](https://surveyman.github.io/) is a programming language and runtime system for designing, debugging, and deploying surveys on the web at scale. We provide support for deploying web surveys on crowdsourcing platforms (such as Mechanical Turk) and locally hosted servers.

Our target users are social scientists and market researchers. These populations have varying expected technical skill and preferred tools. SurveyMan reduces the burden of writing and deploying surveys for these users.

## Ideas

### Response Visualization

Survey responses can be thought of as a collection of
possibly-[exchangable](https://en.wikipedia.org/wiki/Exchangeable_random_variables)
(but not necessarily independent) random variables. As such, we expect
survey responses have probability distributions in high dimensional
space. This kind of data can be difficult to analyze for exploratory
data analysis, so we propose designing an interactive dashboard for
visualizing survey responses.

This project may be split into two major components, which may be
taken on by two students, or by one very ambitious, highly capable
student :smile: :

1. **Backend data management** The data-processing side involves
   massaging data into representations that are easily
   query-able. These representations should be compact, so as to not
   put too much of a load on the browser, but they should also be
   shallow, so users get quick responses. Students will need to think
   about the complexity of queries and the size of the data they
   expect to see. Students should assume that database calls are
   costly and instead should try to do as much data manipulation in
   the browser as possible.

2. **Front-end visualization** We would like a visualization to
   support a set of interactive queries that change the set of currently
   in-focus data.

Should we have two students working on this project, at the end of the
summer, we will merge these two sections. However, each student will
be evaluated separately. Each student will get a mock of what the
other student is working on, for testing purposes.

#### Technical Challenges

Both the backend and frontend parts of this project will be
implemented in JavaScript.  The backend part will require proficiency
with algorithms, and the frontend will have a heavy focus on user
interface and experience.

#### Ideal Skills

* Some data analysis experience
* Familiarity with [D3](https://d3js.org/)
* Strong background in algorithms

Note: Students *do not* need to have a background in statistics to understand and succeed on this project.

#### Starter Task

If your interest is in the backend:

* Successfully build the [SurveyMan
  Runner](https://github.com/SurveyMan/Runner) locally, and fix one of
  the [issues](https://github.com/SurveyMan/Runner/issues) in that
  repository.  Open a pull-request with your bug fix or improvement,
  and work with us to get that PR merged. **NOTE: The current version of the Runner relies on a version of SurveyMan not currently available in Maven Central. You must first install the proper version of SurveyMan locally. Clone the [SurveyMan language](https://github.com/SurveyMan/SurveyMan) repository and run `mvn install`. This will install the jar so that Runner can find it. Then, in the Runner repository, execute `make package`.** This will produce `runner.jar`, which you need to run a survey locally. The output of the survey will be the input of this analysis tool.

If your interest is in the frontend:

* Create a visualization with D3 and publish it on [Github Pages](https://pages.github.com/).


### Spreadsheet Plugin

Implement a spreadsheet plugin that lints and statically checks
compliance with the SurveyMan language specification. The
implementation may also include a visualization of the survey
structure as a graph.

#### Technical Challenges

The student should decide which platform the plugin should target:
e.g. MS Excel, Google Sheets, etc. Regardless of the platform, the
code must be open source. We have had past success with a student
implementing a Google doc plugin (GSOC 2013), so we strongly encourage
students to use this API. Students will need to familiarize themselves
with this platform and have internet access for development.

#### Ideal Skills

* Strength in Javascript (for Google docs implementation)
* Interest in User Experience and Human Factors

#### Starter Task

Select the platform and write a plugin that causes a dialog box to
appear with "Hello World!" when the user clicks on the first cell
(e.g. A1).


----

## Past GSoC successes

### [Automan Intelligent Debugger](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/b_j/5757334940811264)

AutoMan allows programmers to write sophisticated human-computer
programs that look very much like ordinary Scala programs.  [This
project from
2015](http://www.bartoszjanota.com/AID-visual-revolution/) is a plugin
for IntelliJ IDEA that allows programmers to watch an AutoMan program
as it runs, step into code for certain events, and even possibly
intervene on running tasks (e.g., by manually supplying answers).

![Automan](automan_debugger.png)

### [SurveyMan Blocks](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/prakhar1989/5741031244955648)

[Prakhar](http://prakhar.me/)'s [project](http://prakhar.me/projects/#react-surveyman) last year [implemented](https://github.com/prakhar1989/react-surveyman) [a drag-and-drop frontend](http://prakhar.me/react-surveyman/)
project where users could create, randomize and debug surveys.

![SurveyMan](https://raw.githubusercontent.com/plasma-umass/GSoC/master/Screen.Shot.2015-08-16.at.11.01.36.AM.png)

### [Ninia](https://www.google-melange.com/gsoc/project/details/google/gsoc2015/mdrbhatti/5741031244955648)

Doppio emulates threads, a file system, network sockets and an
unmanaged heap on top of
JavaScript. [Ninia](https://github.com/plasma-umass/Ninia) is a python
interpreter on the web, and was limited to trivial Python
programs. Muhammad Bhatti's GSoC project last year greatly expanded
Ninia's feature set, including support for Python's Thread object and
generators!
