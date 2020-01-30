The latest Spring Boot Keycloak Starter dependencies can be found on Maven Central.

The Keycloak Spring Boot adapter capitalizes on Spring Boot’s auto-configuration, so all we need to do is add the Keycloak Spring Boot starter to our project.

Within the dependencies XML element, we need the following to run Keycloak with Spring Boot:

`<dependency>`
    `<groupId>org.keycloak</groupId>`
    `<artifactId>keycloak-spring-boot-starter</artifactId>`
`</dependency>    `   

After the dependencies XML element, we need to specify dependencyManagement for Keycloak:            
`<dependencyManagement>`
    `<dependencies>`
        `<dependency>`
            `<groupId>org.keycloak.bom</groupId>`
            `<artifactId>keycloak-adapter-bom</artifactId>`
            `<version>3.3.0.Final</version>`
            `<type>pom</type>`
            `<scope>import</scope>`
        `</dependency>`
    `</dependencies>`
`</dependencyManagement>  ` 

##  Keycloak Configuration
Here's the basic, mandatory configuration in `application.properties`:

`keycloak.auth-server-url=http://localhost:8180/auth`
`keycloak.realm=SpringBootKeycloak`
`keycloak.resource=login-app`
`keycloak.public-client=true`    

As we recall, we started Keycloak on port 8180, hence the path specified in keycloak.auth-server-url. We enter the realm name we created in the Keycloak admin console.

The value we specify in keycloak.resource matches the client we named in the admin console.

Here are security constraints we'll be using:

`keycloak.security-constraints[0].authRoles[0]=user`
`keycloak.security-constraints[0].securityCollections[0].patterns[0]=/home/*  `               

The above security restraints state ensure every request to /home/* will only be authorized if the one requesting it's an authenticated user with the role “user”.   

#  Demonstration
Now, we're ready to test our application. To run a Spring Boot application, we can start it easily through an IDE like Spring Tool Suite (STS) or run this command in the terminal:

`mvn clean spring-boot:run `  