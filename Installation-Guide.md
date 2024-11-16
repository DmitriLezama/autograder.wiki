---

### Supported Operating Systems
* [Linux](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#linux)
* [MacOS](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#macos)
* [Windows](https://github.com/DmitriLezama/autograder/wiki/Installation-Guide/#windows)

---

## Linux

### 1. Install OpenJDK 20

Update your package manager and install OpenJDK 20:

```bash
sudo apt-get update && sudo apt-get install -y openjdk-20-jdk
```

### 2. Install SDKMAN!

SDKMAN! helps manage Java versions. Install it by running:

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

### 3. Set Java 20 as Default

Install Java 20 with SDKMAN! and set it as the default:

```bash
sdk install java 20-open
sdk default java 20-open
```

### 4. Verify Java Installation

Check the Java version to verify the installation:

```bash
java --version
```


### 5. Veryifying the Maven Insatllation
Ensure maven is installed by running 
```bash
mvn --version
```

---

## MacOS

### 1. Install Homebrew

If not installed, install Homebrew by running:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Maven

Install Maven using Homebrew:

```bash
brew install maven
```

### 3. Install Java 20

Install Java 20 with Homebrew:

```bash
brew install openjdk@20
```

### 4. Verify Java Installation

Check the Java version to confirm the installation:

```bash
java --version
```

---

## Windows

### 1. Install Chocolatey

If Chocolatey is not installed, open PowerShell as Administrator and run:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.SecurityProtocolType]::Tls12; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

### 2. Install Java 20 and Maven

Use Chocolatey to install Java 20 and Maven:

```powershell
choco install openjdk --version=20
choco install maven
```

### 3. Verify Java Installation

Confirm the installation by checking the Java version:

```powershell
java --version
```

---

## Cloning and Building the Project (All Platforms)

After installing the required dependencies, follow these steps on **Linux**, **MacOS**, or **Windows**:

### 1. Clone the Repository

Clone the repository by running:

```bash
git clone https://github.com/DmitriLezama/autograder.git
```

### 2. Navigate to the Project Directory

Move into the project directory:

```bash
cd autograder
```

### 3. Build the Project

Clean and package the project with Maven:

```bash
mvn clean package
```

### 4. Run the Application

Run the application using the packaged JAR file:

```bash
java -jar target/autograder-1.0-SNAPSHOT-jar-with-dependencies.jar
```
The application should now be running successfully.