In this section, we'll discuss how to set up GraalVM.

# Windows

1. Download GraalVM installer from https://www.graalvm.org/downloads/ based on the Operating System
2. For this demonstration, we'll use Java 11 based installer
3. Once downloaded, extract the components and set the root folder as the JAVA_HOME environment variable
e.g. `JAVA_HOME=C:\graalvm-ce-java11-21.3.0`
4. Open a command prompt window and validate the Java version with `java --version` command:
e.g. 
```> java --version
openjdk 11.0.13 2021-10-19
OpenJDK Runtime Environment GraalVM CE 21.3.0 (build 11.0.13+7-jvmci-21.3-b05)
OpenJDK 64-Bit Server VM GraalVM CE 21.3.0 (build 11.0.13+7-jvmci-21.3-b05, mixed mode, sharing)```