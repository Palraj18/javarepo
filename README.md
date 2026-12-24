# Java and Jenkins practice

This repository contains two independent Jenkins examples. The default job publishes an HTML page. The lowercase `jenkins` script compiles and runs Java.

## Run the Java example locally

From the repository root, with a JDK on your PATH:

```sh
javac Hello.java
java -cp . Hello
```

Expected output:

```text
Hello World How are you shy !!!
```

If compilation fails, check `javac -version` on the machine running the commands. If Java cannot find the class, check that the current directory contains `Hello.class`.

## Run the examples in Jenkins

Create a Pipeline job using **Pipeline script from SCM**. Select Git, enter `https://github.com/Palraj18/javarepo.git`, and set the branch to `*/master`. Use the exact Script Path for the job you want.

| Script Path | Agent requirements | What to check |
| --- | --- | --- |
| [Jenkinsfile](Jenkinsfile) | Git and the HTML Publisher plugin on Jenkins | Open **Jenkins greeting report** after the build. It should display **Hello Jenkins**. |
| [jenkins](jenkins) | Git and a JDK on the Windows or Unix agent | Look for the Java greeting in **Execute** in the console output. |

For a missing report, check that [hello.html](hello.html) exists at the workspace root after checkout. An unknown `publishHTML` step points to the plugin configuration. The Java job does not generate the HTML file.
