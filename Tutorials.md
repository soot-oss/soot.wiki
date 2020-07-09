# Tutorials for soot

## Reference Material
* [Command line options, Phase options and JavaDoc](https://github.com/Sable/soot/wiki/Options-and-JavaDoc)
* [PLDI Tutorial](https://github.com/Sable/soot/raw/develop/doc/PLDI03_Tutorial.pdf)

The following guide exists but is quite outdated. We welcome updates to it.
* [A Survivor's Guide to Java Program Analysis with Soot](http://www.brics.dk/SootGuide/) (by Arni Einarsson and Janus Dam Nielsen)

## General notions
* [Fundamental Soot Objects](https://github.com/Sable/soot/wiki/Fundamental-Soot-objects)
* [Packs and phases in Soot](https://github.com/Sable/soot/wiki/Packs-and-phases-in-Soot)
* [A brief overview of Shimple](https://github.com/Sable/soot/wiki/A-brief-overview-of-Shimple)

## Getting Started 
* [Introduction: Soot as a command-line tool](https://github.com/Sable/soot/wiki/Introduction:-Soot-as-a-command-line-tool)
* [Disassembling classfiles](https://github.com/Sable/soot/wiki/Disassembling-classfiles)

## A few uses of Soot
* [Using Soot as a Program Optimizer](https://github.com/Sable/soot/wiki/Using-Soot-as-a-Program-Optimizer)
* [Using Soot and TamiFlex to analyze DaCapo](https://github.com/Sable/soot/wiki/Using-Soot-and-TamiFlex-to-analyze-DaCapo)
* [Implementing an intra-procedural data-flow analysis in Soot](https://github.com/Sable/soot/wiki/Implementing-an-intra-procedural-data-flow-analysis-in-Soot)
* [Instrumenting Android Apps with Soot](https://github.com/Sable/soot/wiki/Instrumenting-Android-Apps-with-Soot)

## Using Soot as a framework for inter-procedural program analysis
Soot allows you to implement inter-procedural program analyses in a template-driven style using a number of modular add-on frameworks:
* Use [Inter-procedural program analysis with Soot and Heros](./Inter-procedural-program-analysis-with-Soot-and-Heros) to implement a _distributive_ program analysis based on [IFDS/IDE](https://link.springer.com/chapter/10.1007/3-540-59293-8_226).

## Using Soot as a command-line tool
* [Annotation Options for Array Bounds and Null Pointer Checks](https://github.com/Sable/soot/wiki/Annotation-Options-for-Array-Bounds-Checks-and-Null-Pointer-Checks)
* [Using Side-Effect Attributes](https://github.com/Sable/soot/wiki/Using-Side-Effect-Attributes)

## Using Soot as a compiler framework
* [Creating a Class File from Scratch](https://github.com/Sable/soot/wiki/Creating-a-class-from-scratch)
* [Adding attributes to class files (Basic)](https://github.com/Sable/soot/wiki/Adding-attributes-to-class-files-%28Basic%29)
* [Adding attributes to class files (Advanced)](https://github.com/Sable/soot/wiki/Adding-attributes-to-class-files-%28Advanced%29)
* [Adding profiling instructions to applications](https://github.com/Sable/soot/wiki/Adding-profiling-instructions-to-applications)
* [Using Soot with custom entry points](https://github.com/Sable/soot/wiki/Using-Soot-with-custom-entry-points)
* [Whole program Devirtualization Optimizations](https://github.com/Sable/soot/wiki/Whole-program-Devirtualization-Optimizations)
* [Java's Invokedynamic](https://github.com/Sable/soot/wiki/Java%27s-Invokedynamic)

**NOTE:** 
If you find any bugs in those tutorials (or other parts of Soot) please help us out by reporting them in our [issue tracker](https://github.com/Sable/soot/issues).