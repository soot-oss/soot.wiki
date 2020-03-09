To apply automatic formatting and style enforcement according to our guidelines with Eclipse, you will require three files from the [codingstyle](https://github.com/soot-oss/soot/tree/develop/codingstyle) directoy: [eclipse_code_cleanup.xml](https://github.com/soot-oss/soot/blob/develop/codingstyle/eclipse_code_cleanup.xml), [soot_eclipse_formatter.xml](https://github.com/soot-oss/soot/blob/develop/codingstyle/soot_eclipse_formatter.xml) and [soot_eclipse_importorder.importorder](https://github.com/soot-oss/soot/blob/develop/codingstyle/soot_eclipse_import.importorder).

## Setup

### Step 1.
 Once you open the project in Eclipse, go to _Windows -> Preferences -> Java -> Code Style -> Clean Up_, click on 
"Import" and select the [eclipse_code_cleanup.xml](https://github.com/soot-oss/soot/blob/develop/codingstyle/eclipse_code_cleanup.xml) file from the directory [codingstyle](https://github.com/soot-oss/soot/tree/develop/codingstyle).

### Step 2.
Go to _Windows -> Preferences -> Java -> Code Style_ -> Formatter, click on "Import" and select the [soot_eclipse_formatter.xml](https://github.com/soot-oss/soot/blob/develop/codingstyle/soot_eclipse_formatter.xml) file from the directory [codingstyle](https://github.com/soot-oss/soot/tree/develop/codingstyle).

### Step 3.
Go to _Windows -> Preferences -> Java -> Code Style -> Organize Imports_, click on "Import" and select the [soot_eclipse_import.importorder](https://github.com/soot-oss/soot/blob/develop/codingstyle/soot_eclipse_import.importorder) file from the directory [codingstyle](https://github.com/soot-oss/soot/tree/develop/codingstyle).
Change the values in the fields for "Number of imports needed for .* " and "Number of static imports needed for .* " to 999. And click "Apply and close".

## Apply

### Step 1.
In Package Explorer, right click on the directory **src/main/java**, navigate to _Source -> Clean Up_ and select "_Use configured profile_" (eclipse-cs soot). Click next to preview the changes and finish to apply them.

### Step 2.
Similarly, in Package Explorer right click on the directory **src/main/java**, navigate to _Source -> Format_.

### Step 3.
Just as above, right click on the directory **src/main/java**, navigate to _Source -> Organize Import_.

> Note: This will apply the automatic formatting to all source files. For new files, it is sufficient to run these steps on the new files only. Eclipse can automatically do this by configuring format-on-save operation. Format-on-save will not run `clean up`. We suggest running `clean up` before every commit.

***


After following the above 6 steps, you can now validate the formatting against the checkstyle configurations by executing `mvn validate`. Violations to the style conventions will be reported.


Eclipse also has a plugin that can automatically execute Checkstyle and report violations in the background. Having Soot configured as Maven project, installing the [M2E Checkstyle Plugin](https://marketplace.eclipse.org/content/m2e-code-quality) should be sufficient.