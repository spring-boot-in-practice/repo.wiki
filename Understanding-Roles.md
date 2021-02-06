# Introduction
In this article, let us quickly see the concept and purpose of a role in a Spring Security application. In a Spring Security application, you use the notion of ROLE and GRANTED_AUTHORITIES to control what a logged-in user is authorized to view and perform in the application. You can think of a role or authority as the permission or right of a user.  

# Application
You'll use the CourseTracker application to implement roles. In the application, you'll use two users - user and admin. The user is created with the _USER _role and the admin is created with the _ADMIN _role. The admin is additionally allowed to view an admin page along with all other pages. The user is not authorized to access the admin page. You can find the complete application [here](https://github.com/spring-boot-in-practice/repo/tree/main/ch05/understanding-roles).

## pom.xml changes
We are using Thymeleaf to manage the UI. Thymeleaf provides additional dependency to manage the security in the application UI. Let us add this dependency in the pom.xml file:
```xml        
<dependency>
    <groupId>org.thymeleaf.extras</groupId>
    <artifactId>thymeleaf-extras-springsecurity5</artifactId>
</dependency>
```
