Contributed by Konrad Jamrozik, [GitHub account](https://github.com/konrad-jamrozik)

**Step 1**  
Download IntelliJ IDEA from [Jetbrains](http://www.jetbrains.com/idea/download/)

**Step 2**  
Go to import project and select your '.project' file and click OK. To obtain the '.project' file, clone the Soot GitHub repository.

![https://raw.github.com/mmustafa88/Sootscreenshots/master/shot1.png](https://raw.github.com/mmustafa88/Sootscreenshots/master/shot1.png)

**Step 3**
Next select the Soot directory

![https://raw.github.com/mmustafa88/Sootscreenshots/master/shot2.png](https://raw.github.com/mmustafa88/Sootscreenshots/master/shot2.png)

**Step 4** 
Import project from external model Eclipse 

![https://raw.github.com/mmustafa88/Sootscreenshots/master/shot3.png](https://raw.github.com/mmustafa88/Sootscreenshots/master/shot3.png)

**Step 5**  
Check the box with ‘keep project and module file in’ and ‘project format as ‘.idea'.  
Note: Because we are keeping the project files in '.idea' dir, all of them will be ignored with ".idea" line in .gitignore

![Figure10](http://3.bp.blogspot.com/-H8lF-N3FVnk/UiczHRGe8oI/AAAAAAAAAUM/lYHUJBcSiD4/s1600/aa.bmp)

**Step 6**  
Uncheck all projects except Soot. The unchecked projects are related to eclipse plug-in.             
Note: Build path will be broken. Java SDK probably won't be recognized and some jars might be missing.

**Step 7**  
Change the module's dependencies storage format to IntelliJ IDEA, so you won't have to modify the .classpath file. You can easily fix the SDK by resetting it, which is done in next step.

**Step 8**  
Go to view and open module settings and Dependencies tab and select your Java version.

![Fig 11](http://2.bp.blogspot.com/-PHGO5sCZwAw/UiczNTaLeCI/AAAAAAAAAUU/qGoGnX0Ldoo/s1600/ADDDASDAD.jpg)
                     
**Step 9**  
Download the missing jars: 
* heros.jar and jasminclasses.jar, available from https://soot-build.cs.uni-paderborn.de/public/origin/develop/soot/ [This location now contains `soot-trunk.jar` which needs to be downloaded instead of both `heros.jar` and `jasminclasses.jar`. The project will still compile and run in IntelliJ Idea]
* ant.jar is available e.g. at http://mvnrepository.com/artifact/org.apache.ant/ant/1.9.2  
* java_cup.jar available from Sable/jasmin repo at https://github.com/Sable/jasmin/tree/master/libs

Put these files in `./libs_intellij` so they are picked up by .gitignore. The final dependencies should resemble (`java_cup.jar` is not on the screenshot, but it should be):
 
![Fig 12]( http://4.bp.blogspot.com/-TMP61InWt5Y/UiczdtJkDFI/AAAAAAAAAUc/OEzmpZx5swM/s1600/12.png )     
      
**Step 10**  
Create Run configuration by going to Run -> edit configuration

![Fig 13](http://3.bp.blogspot.com/-Hp-1KtAUEho/Uiczg-4umyI/AAAAAAAAAUk/Rp6Alh50Aok/s1600/123.png )           

Congratulations! You have successfully imported & built Soot with IntelliJ IDEA.