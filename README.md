# Maven Java Prerequisite

Basic Java console project for SE external practice: Maven Java, Jenkins Java, Git/GitHub and Docker.

## Requirements
- JDK 17
- Maven 3.8+ (or Eclipse's embedded Maven)
- Docker Desktop (optional)

## Eclipse
1. File → Import → Maven → Existing Maven Projects.
2. Select this folder and Finish.
3. Right-click `App.java` → Run As → Java Application.

## Maven commands
```bash
mvn clean compile
mvn test
mvn package
mvn install
java -jar target/Maven-Java-Prerequisite-1.0-SNAPSHOT.jar
```

## Docker
```bash
docker build -t metro-java:1.0 .
docker run --rm metro-java:1.0
```

## Jenkins
Create a Pipeline job, configure this GitHub repository, select Pipeline script from SCM → Git, and set Script Path to `Jenkinsfile`. On a Windows Jenkins agent, Maven must be installed and available as `mvn` on PATH.

## GitHub
Create an empty repository named `Maven-Java-Prerequisite`, then from this folder:
```bash
git init
git add .
git commit -m "Add Maven Java prerequisite"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/Maven-Java-Prerequisite.git
git push -u origin main
```
