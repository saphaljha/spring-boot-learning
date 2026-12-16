### How to start with a spring boot project?

1. Instlal java and required stack into the system
2. Go to spring intilallzer to create a the spring boot app
https://start.spring.io/
3. Add dep spring web
4. select java version, Packaging and all other required data to create spring boot app
5. Now click on the generate button, after that a package will be downloaded
6. extract and run below command:
```cmd
mvn spring-boot:run
```
7. make sure you have installed MVN for running this project using CLI
8. Once run, your project is ready to start further development


### How to create a first API or controller:

create a new class of a name in below folder:

```path
src\main\java\com\capgemini\ems
```

Sample code:
```java
package com.capgemini.ems;

import java.util.HashMap;
import java.util.Map;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/project")
public class ProjectInfo {
    
    @GetMapping("/info")
    public ResponseEntity<Map<String, Object>> projectInfo() {
        Map<String, Object> Response = new HashMap<>();
                Response.put("status", "Active");
                Response.put("Project Name", "EMS");
                Response.put("Developed By", "Saphal Jha");

                return ResponseEntity.ok(Response);
    } 

}
```
@RestController - we are defining that this class work as API/Controller
@RequestMapping("/project") - On class only: We are defining the parent path
@GetMapping("/info") - On method only: here is the child path

NOTE: When you type the code dependency will automatically add by your editor, if not then you have to manually add those
---


## how to connect with DB, here we will connect with postgrey SQL
1. add 2 deps in the pom.xml (you can search on web for dependencies)
    - Spring Data JPA
    - PostgreSQL Driver

After adding decency, you editor will show notification to reload the deps, if not then manually do it using CLI  

Command to repload deps:

```cmd
here is the command

```
Now we need to update the properties in below file: src\main\resources\application.properties

```properties
spring.application.name=ems

# Database Connection
spring.datasource.url=jdbc:postgresql://localhost:5432/db_name
spring.datasource.username=db_user_name
spring.datasource.password=db_password

# JPA & Hibernate Settings
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

```


---- Folder structure --- 



----  Dependency list ---

### Spring Data JPA

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

### PostgreSQL Driver
```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

### Sring Security 
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```




