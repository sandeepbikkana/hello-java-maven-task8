# hello-java-maven-task8

# Jenkins + Maven Build Task (TASK 8 - DevOps Internship)

## 📌 Objective
Learn how to use Jenkins to build a simple Java application using Maven — your first step into CI/CD.

---

## 🛠 Tools Required
- Jenkins (installed locally on Ubuntu)
- Java JDK 8, 11, or 17 (we will use JDK 11)
- Maven
- Git (optional — can run from local folder)

---

## 🚀 Jenkins Installation on Ubuntu

### 1️⃣ Update System
```bash
sudo apt update && sudo apt upgrade -y


2️⃣ Install Java
sudo apt install openjdk-11-jdk -y
java -version

3️⃣ Add Jenkins Repository Key
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

4️⃣ Add Jenkins Repository
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

5️⃣ Install Jenkins
sudo apt update
sudo apt install jenkins -y

6️⃣ Start and Enable Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
sudo systemctl status jenkins

7️⃣ Get Initial Admin Password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword


Open Jenkins in your browser:

http://<your-server-ip>:8080

📦 Maven Installation on Ubuntu
sudo apt install maven -y
mvn -version

🧭 Steps to Complete the Task

Create a Java App

src/main/java/HelloWorld.java

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Jenkins + Maven!");
    }
}


Create pom.xml

<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>hello</artifactId>
    <version>1.0</version>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>


Configure Maven in Jenkins

Manage Jenkins → Global Tool Configuration → Add Maven (e.g., Maven 3.8.6)

Create a Freestyle Project in Jenkins

Add Invoke top-level Maven targets

Goal: clean package

Run Build

Console Output should show:

[INFO] BUILD SUCCESS


JAR file will be in:

target/hello-1.0.jar
