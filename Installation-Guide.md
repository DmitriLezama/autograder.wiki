---

### Supported Operating Systems
* [Linux](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#linux)
* [MacOS](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#macos)
* [Windows](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#windows)

---

## Linux

### 1. Update Packages and Install JDK

Update your package manager and install OpenJDK 20:

```bash
sudo apt-get update && sudo apt-get install -y openjdk-20-jdk
```

### 2. Install SDKMAN!

SDKMAN! is a useful tool for managing Java versions. Install it by running the following commands:

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

### 3. Install and Set Java 20 with SDKMAN!

Use SDKMAN! to install Java 20 and set it as the default:

```bash
sdk install java 20-open
sdk default java 20-open
```

### 4. Verify Installation

Check if Java is installed correctly by verifying the version:

```bash
java --version
```

---


## MacOS

### 1. Install Homebrew

If Homebrew is not already installed, open a terminal and install it by running:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Homebrew is a package manager for macOS, which will help us install the required software.

### 2. Install Maven

After installing Homebrew, use it to install Maven, which is essential for managing and building Java projects:

```bash
brew install maven
```

### 3. Install Java

Use Homebrew to install the latest version of Java. This will ensure compatibility with the project requirements:

```bash
brew install java
```

If a specific Java version is required, replace `java` with the appropriate version, such as `openjdk@20`.

### 4. Verify Java Installation

To confirm Java was installed correctly, check the version:

```bash
java --version
```

This should display the installed Java version.

