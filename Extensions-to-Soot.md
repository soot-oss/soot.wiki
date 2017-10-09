This page lists a number of extensions to Soot and/or tools that are designed to be used with Soot, and which can be helpful in different circumstances.

## Heros

[Heros](https://github.com/Sable/heros) supports the template-driven inter-procedural data-flow analysis of applications using the IFDS and IDE frameworks. Using Heros, you can quickly prototype context and flow-sensitive data-flow analyses by simply defining a set of flow functions.

## FlowDroid

[FlowDroid](http://sseblog.ec-spride.de/tools/flowdroid/) supports the analysis of Android apps. It comprises an entry-point generator that allows you to simulate the events of the Android lifecycle. Moreover, it supports the automated tracking of both explicit and implicit information flows.

## TamiFlex

[TamiFlex](http://tamiflex.googlecode.com/) allows you to collect information about reflective calls and incorporate them into your static analysis. Also, it can be used to incorporate offline-transformed classes into an application's class-loading process.

## Soot-Scala

[Soot-Scala](https://github.com/malaverdiere/soot-scala) is a Scala thin wrapper around many parts of the Soot API to make it follow Scala conventions. It includes many implicit classes that follow the [Pimp-my-library pattern](http://alvinalexander.com/scala/scala-2.10-implicit-class-example) and a few extractors to use in Scala match statements.

## JavaEE Entry Point Generator

The [JavaEE Entry Point Generator](https://github.com/uni-bremen-agst/javaee-entry-point) creates entry points for Jax-WS web services and Servlets. Servlet information can be loaded from `web.xml` or from the code. Jax-WS information is always loaded from the code. Servlets' access control restrictions and filters are integrated in the entry points we generate.

## Averroes

[Averroes](http://plg.uwaterloo.ca/~karim/projects/averroes/) is a standalone tool that generates a placeholder library over-approximating the possible behaviour of the original library. The placeholder library can be constructed quickly without analyzing the whole program, and is typically in the order of 80 kB of classes (comparatively, the Java standard library is 25 MB). Any existing whole-program call graph construction framework, including Soot, can use the placeholder library as a replacement for the actual libraries to efficiently construct a sound and precise application call graph. The current version of Averroes is both context-insensitive and flow-insensitive.

## JTDec

[JTDec](http://pub.ist.ac.at/~akafshda/JTDec/) adds a tree-decomposition framework to Soot. It can be used to obtain small-width tree decompositions of Soot Methods and balance them so that they can be utilized for other analyses. 
