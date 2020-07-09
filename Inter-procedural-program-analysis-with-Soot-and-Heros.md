Using the [Heros](https://github.com/Sable/heros) framework, you can easily implement very efficient and precise inter-procedural program analyses in the [IFDS/IDE](https://link.springer.com/chapter/10.1007/3-540-59293-8_226) frameworks.


***
**Note:** IFDS/IDE lets you implement - very efficiently - tabulation-based inter-procedural analyses that are also fully context sensitive and thus *fully* precise. There is a requirement, however: all flow functions you implement must distribute over the merge operator. Moreover, in IFDS this merge operator must be set union. For more details please read this paper:

[The Secret Sauce in Efficient and Precise Static Analysis: The Beauty of Distributive, Summary-based Static Analyses (and How to Master Them)](http://bodden.de/pubs/bodden18secret.pdf) (Eric Bodden), In ACM SIGPLAN International Workshop on the State Of the Art in Java Program Analysis (SOAP 2018), pages 85–93, ISSTA ’18, ACM, 2018.

If your flow functions do not have this property, you may lose precision. In such cases, consider using the [VASCO framework](./Inter-procedural-program-analysis-with-Soot-and-VASCO) instead.
***

