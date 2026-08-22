# DevOps Maven Tomcat Practice

A small Java web application created specifically to practice:

GitHub → Jenkins Freestyle → Maven → WAR → Tomcat

## Project structure

- `pom.xml` - Maven build configuration
- `src/main/webapp/index.jsp` - application page
- `src/main/webapp/WEB-INF/web.xml` - web application configuration
- `src/main/java/com/example/web/HealthServlet.java` - simple servlet
- `Jenkinsfile-example.txt` - optional reference for later Pipeline practice

## Build locally

```bash
mvn clean package
```

WAR output:

```text
target/devops-practice.war
```

## Deploy manually to Tomcat

Copy:

```text
target/devops-practice.war
```

to Tomcat's `webapps` directory.

Then open:

```text
http://SERVER-IP:8080/devops-practice/
```

Health endpoint:

```text
http://SERVER-IP:8080/devops-practice/health
```

## Jenkins Freestyle practice

Create a Freestyle project.

Source Code Management:
- Git
- Repository URL: your GitHub repository

Build:
```bash
mvn clean package
```

The generated WAR is:

```text
target/devops-practice.war
```

For automatic Tomcat deployment, a later exercise can copy this WAR into Tomcat's `webapps` directory.

## Important

This project intentionally does NOT use Spring Boot, Spring Framework, a database, Hibernate, or any application framework. It is designed only for basic GitHub/Jenkins/Maven/WAR/Tomcat practice.
