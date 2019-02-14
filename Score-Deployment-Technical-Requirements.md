This is documented as of release 1.1.1.1

# Major software components
## Tomcat

We chose the [Apache Tomcat](http://tomcat.apache.org/) as a web application server for SRT, because it is an open-source project under the [Apache License](https://www.apache.org/licenses/) 2.0 license and is stable for typical web applications. Although SRT can be deployed on any servers which support the Java Servlet Container technology such as Glassfish, JBoss, Oracle WebLogic, we have no plans to provide any preferences or configurations for that. In spite of the fact that the latest release of the Apache Tomcat is 9, we have been using the [Tomcat 8 release](https://tomcat.apache.org/download-80.cgi) for maintaining stability.

## MySQL

We chose the [MySQL](https://www.mysql.com/) relational database management system (RDBMS) as a data persistence facility for SRT. Note that we have no plans to support other vendor systems since each RDBMS vendor provides a structured query language (SQL) in their own way. In spite of the fact that the latest release of the MySQL is 8, we have been using the [MySQL 5.7 release](https://dev.mysql.com/doc/relnotes/mysql/5.7/en/) for maintaining stability.

# Deployment options

Users can deploy SRT on the local machine using either a standalone deployment by a WAR packaging file or containerization by Docker containers. The following describes these two options.

## Standalone
1. Install MySQL 5.7

The following steps must be executed as a `root` user.

* [Create database](https://dev.mysql.com/doc/refman/5.7/en/create-database.html)
```
CREATE DATABASE IF NOT EXISTS oagi DEFAULT CHARACTER SET = utf8;
```
* [Create user](https://dev.mysql.com/doc/refman/5.7/en/create-user.html)
```
CREATE USER 'oagi'@'%' IDENTIFIED BY 'oagi';
```
* [Grant privileges](https://dev.mysql.com/doc/refman/5.7/en/grant.html)
```
GRANT ALL PRIVILEGES ON oagi.* TO 'oagi'@'%';
```
* [Reload privileges](https://dev.mysql.com/doc/refman/5.7/en/flush.html#flush-privileges)
```
FLUSH PRIVILEGES;
```

The following step must be executed as a `oagi` user.

* Execute a [schema script](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/v1.1.0_3d/srt-import/src/main/resources/schema-mysql.sql) for creating table

* Execute a [data script](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/v1.1.0_3d/srt-import/src/main/resources/data-mysql.sql) for initial data

2. Install Apache Tomcat 8

* Setting _<user_tomcat_path>/conf/context.xml_ for linking database resources
```
<?xml version="1.0" encoding="UTF-8"?>
<Context>
    <Resource
        name="jdbc/oagiDB" type="javax.sql.DataSource"
        url="jdbc:mysql://127.0.0.1:3306/oagi?useSSL=false"
        driverClassName="com.mysql.jdbc.Driver"
        username="oagi" password="oagi"
    />
</Context>
```

* Install MySQL JDBC Driver

See [here](https://dev.mysql.com/doc/connector-j/5.1/en/).

* Deploying _srt-webapp-<version>.war_ package file for a ROOT('/') path
```
cp srt-webapp-<version>.war <user_tomcat_path>/webapp/ROOT.war
```


## Docker containerization
See [here](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/OAGIS-SRT-Environment-Installation-Guide-using-Docker).