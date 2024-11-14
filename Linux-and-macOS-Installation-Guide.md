# Linux and macOS Installation Guide

This guide provides step-by-step instructions to install and configure the necessary software for running the autograder system on Linux and macOS.

---

## Linux Installation Guide

1. **Update system packages and install OpenJDK 20:**

   sudo apt-get update && sudo apt-get install -y openjdk-20-jdk

2. **Install SDKMAN, a tool that helps manage different Java versions:**
   
   curl -s "https://get.sdkman.io" | bash
   source "$HOME/.sdkman/bin/sdkman-init.sh"

3. **Install Java 20 using SDKMAN:**

   sdk install java 20-open

4. **Set Java 20 as the default version:**

   sdk default java 20-open

5. **Verify the installation:**

   java --version

6. **Package and run the autograder system:**

   mvn clean package
   java -jar target/autograder-1.0-SNAPSHOT-jar-with-dependencies.jar

## macOS Installation Guide

1. **Install SDKMAN, a tool that can manage Java versions:**

   curl -s "https://get.sdkman.io" | bash
   source "$HOME/.sdkman/bin/sdkman-init.sh"

2. **Install Java 20 using SDKMAN:**

   sdk install java 20-open

3. **Set the new Java version as the default:**

   sdk default java 20-open

4. Verify the installation:

   java --version

5. Package and run the autograder system:

   mvn clean package
   java -jar target/autograder-1.0-SNAPSHOT-jar-with-dependencies.jar

---

With these steps, Java 20 will be installed and configured as the default version, allowing you to compile and run the autograder system. The final commands package the autograder and execute it, generating a report based on student submissions.
