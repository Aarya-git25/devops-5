# devops-5
selenium
Here’s the full step-by-step process in detail so you can directly copy it into your GitHub README.

---

# Creating and Testing a Maven Web Application

## Step 1: Install Required Software

Make sure the following software is installed:

* Java JDK
* Apache Maven
* Git (optional)
* IDE like VS Code or IntelliJ
* Selenium dependencies (later for testing)

Check installation using:

```bash
java -version
mvn -version
```

If both commands show versions, everything is installed correctly.

---

# Step 2: Generate Maven Web Application

Open Command Prompt or Terminal.

Run the following command:

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=selenium-test -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false && cd selenium-test && mvn test
```

---

# Step 3: Understand the Command

| Parameter                       | Meaning                             |
| ------------------------------- | ----------------------------------- |
| `groupId=com.example`           | Company or package name             |
| `artifactId=hello-world-webapp` | Project name                        |
| `maven-archetype-webapp`        | Creates a web application structure |
| `interactiveMode=false`         | Skips manual questions              |

---

# Step 4: Navigate to Project Folder

Move into the generated project folder:

```bash
cd hello-world-webapp
```

---

# Step 5: Project Structure

After generation, the project structure will look like this:

```text
hello-world-webapp
│
├── src
│   ├── main
│   │   ├── webapp
│   │   │   ├── WEB-INF
│   │   │   └── index.jsp
│   │
│   └── test
│
├── pom.xml
```

---

# Step 6: Rename `index.jsp` to `index.html`

Go to:

```text
src/main/webapp/
```

Rename:

```text
index.jsp
```

to

```text
index.html
```

---

# Step 7: Edit `index.html`

Open `index.html` and replace its content with:

```html
<!DOCTYPE html> 
<html lang="en"> 
<head> 
 <meta charset="UTF-8"> 
 <title>Addition</title> 
</head> 
<body> 
 <form id="form"> 
 <input type="number" id="num1" placeholder="Enter first number">  <input type="number" id="num2" placeholder="Enter second number">  <button type="submit">Add</button> 
 </form> 
 <p id="result"></p> 
 <script> 
 document.getElementById('form').onsubmit = function(e) { 
 e.preventDefault(); 
 const num1 = parseFloat(document.getElementById('num1').value);  const num2 = parseFloat(document.getElementById('num2').value);  document.getElementById('result').innerText = 'Result: ' + (num1 + num2).toFixed(1);  }; 
 </script> 
</body> 
</html>

```

Save the file.

---

# Step 8: Create Test Folder Structure

Inside your project create the following folders:

```text
src/test/java/com/example/
```

Final structure:

```text
src
└── test
    └── java
        └── com
            └── example
```

---

# Step 9: Create Selenium Test File

Inside:

```text
src/test/java/com/example/
```

Create a Java file named:

```text
AppTest.java
```

---

# Step 10: Add Selenium Test Code

Paste the following code inside `AppTest.java`:

S:\selenium-addition-new\src\Test\java\com\example\selenium package com.example.selenium; 
import static org.junit.Assert.assertEquals; 
import org.junit.Test; 
import org.openqa.selenium.By; 
import org.openqa.selenium.WebDriver; 
import org.openqa.selenium.chrome.ChromeDriver; 
import io.github.bonigarcia.wdm.WebDriverManager; 
public class AdditionTest { 
@Test 
public void testAddition() { 
WebDriverManager.chromedriver().setup(); 
WebDriver driver = new ChromeDriver(); 
// Open HTML file directly (NO Tomcat) 
driver.get("file:///S:/selenium-addition-new/src/main/webapp/index.html"); 
driver.findElement(By.id("num1")).sendKeys("10"); 
driver.findElement(By.id("num2")).sendKeys("20"); 
driver.findElement(By.tagName("button")).click(); 
String result = driver.findElement(By.id("result")).getText(); assertEquals("Result: 30", result); 
driver.quit(); 
} 
} 


# Step 11: Update the File Path

Modify this line according to your project location:

```java
driver.get("file:///S:/hello-world-webapp/src/main/webapp/index.html");
```

Example:

```java
driver.get("file:///D:/Projects/hello-world-webapp/src/main/webapp/index.html");
```

---

# Step 12: Add Dependencies in `pom.xml`

Open `pom.xml`.

<project xmlns="http://maven.apache.org/POM/4.0.0" 
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
http://maven.apache.org/maven-v4_0_0.xsd"> 
<modelVersion>4.0.0</modelVersion> 
<groupId>com.example.selenium</groupId> 
<artifactId>selenium-addition-new</artifactId> 
<packaging>war</packaging> 
<version>1.0-SNAPSHOT</version> 
<name>selenium-addition-new Maven Webapp</name> 
<url>http://maven.apache.org</url> 
<dependencies> 
<!-- Selenium Java for WebDriver API --> 
<dependency> 
<groupId>org.seleniumhq.selenium</groupId> 
<artifactId>selenium-java</artifactId> 
<version>4.18.0</version> 
</dependency> 
<!-- JUnit for testing --> 
<dependency> 
<groupId>junit</groupId> 
<artifactId>junit</artifactId> 
<version>4.13.2</version> 
<scope>test</scope> 
</dependency> 
<!-- WebDriverManager to automatically manage browser drivers --> <dependency> 
<groupId>io.github.bonigarcia</groupId>
<artifactId>webdrivermanager</artifactId> 
<version>5.5.3</version> 
</dependency> 
</dependencies> 
<build> 
<finalName>selenium-addition-new</finalName> 
</build> 
</project> 


---

# Step 13: Save `pom.xml`

After editing, save the file.

---

# Step 14: Clean the Project

Run:

```bash
mvn clean
```

This removes old build files.

---

# Step 15: Build the Project

Run:

```bash
mvn package
```

Maven will:

* Download dependencies
* Compile code
* Build the web application

If successful, you will see:

```text
BUILD SUCCESS
```

---

# Step 16: Run Tests

Execute:

```bash
mvn test
```

This will:

* Launch Chrome browser
* Open your HTML page
* Execute Selenium test
* Close browser automatically

---

# Step 17: Expected Output

Console output:

```text
Hello World
BUILD SUCCESS
```

---

# Step 18: Important Notes

## ChromeDriver Setup

Download ChromeDriver matching your Chrome version.

Place it in:

```text
C:\chromedriver\
```

Update path if stored elsewhere.

---

# Step 19: Final Commands Summary

## Generate Project

```bash
mvn archetype:generate -DgroupId=com.example -DartifactId=hello-world-webapp -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

## Enter Project

```bash
cd hello-world-webapp
```

## Clean Project

```bash
mvn clean
```

## Build Project

```bash
mvn package
```

## Run Tests

```bash
mvn test
```

---

# Conclusion

In this experiment:

* A Maven web application was created
* HTML web page was added
* Selenium test automation was implemented
* Maven build lifecycle commands were executed
* Automated testing was successfully performed
