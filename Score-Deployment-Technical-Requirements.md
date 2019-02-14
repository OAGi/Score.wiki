This is documented as of release 1.1.1.1

# Major software components
## Tomcat

We chose the [Apache Tomcat](http://tomcat.apache.org/) as a web application server for SRT, because it is an open-source project under the [Apache License](https://www.apache.org/licenses/) 2.0 license and is stable for typical web applications. Although SRT can be deployed on any servers which support the Java Servlet Container technology such as Glassfish, JBoss, Oracle WebLogic, we have no plans to provide any preferences or configurations for that. In spite of the fact that the latest release of the Apache Tomcat is 9, we have been using the [Tomcat 8 release](https://tomcat.apache.org/download-80.cgi) for maintaining stability.

## MySQL

We chose the [MySQL](https://www.mysql.com/) relational database management system (RDBMS) as a data persistence facility for SRT. Note that we have no plans to support other vendor systems since each RDBMS vendor provides a structured query language (SQL) in their own way. In spite of the fact that the latest release of the MySQL is 8, we have been using the [MySQL 5.7 release](https://dev.mysql.com/doc/relnotes/mysql/5.7/en/) for maintaining stability.


# There are two deployment options
1. In a docker container
2. Without a docker container

# In a docker Container
......provide details here ...........


# Without a docker container
......provide details here ...........
