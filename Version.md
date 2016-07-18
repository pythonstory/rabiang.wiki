# Version

| Item | Version |
|------|---------|
| JDK | JDK7 or JDK8 |
| Gradle | 2 |
| Servlet | 3.1 |
| JSP | 2.2 |
| EL | 3.0 |
| Jetty | 9 |
| Tomcat | 8 |

## Tomcat / Jetty Versions

| Servlet | JSP | EL | WebSocket | JDK | Tomcat | Jetty | 
|---------|-----|----|-----------|-----|---------------|-------|
| 3.1 | 2.3 | 3.0 | 1.1 | JDK 7 | Tomcat8 | Jetty9 |
| 3.0 | 2.2 | 2.2 | 1.1 | JDK 6/7 | Tomcat7 | Jetty8 |
| 2.5 | 2.1 | 2.1 | N/A | JDK 5 | Tomcat6 | Jetty7 |

## Spring-Data-JPA and Spring-ORM, Spring-JDBC, Spring-TX

The ```spring-data-jpa``` is dependent on ```spring-orm```, ```spring-jdbc``` and ```spring-tx``` libraries, but ```spring-data-jpa``` usually specifies old version of them. Thus, we'd better include the same version of ```spring-webmvc``` explicitly.

## Hibernate-Core and Hibernate-EntityManager

As of 5.2, ```hibernate-entitymanager``` is deprecated and integrated with ```hibernate-core```. We don't have to include ```hibernate-entitymanager```, but the latest version of spring framework is required.
