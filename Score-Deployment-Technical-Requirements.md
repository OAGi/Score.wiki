This is documented as of release 1.1.1.2d

# Major software components
## Tomcat

We chose the [Apache Tomcat](http://tomcat.apache.org/) as a web application server for Score (formerly, SRT), because it is an open-source project under the [Apache License](https://www.apache.org/licenses/) 2.0 license and is stable for typical web applications. Although Score can be deployed on any servers which support the Java Servlet Container technology such as Glassfish, JBoss, Oracle WebLogic, we have no plans to provide any preferences or configurations for that. In spite of the fact that the latest release of the Apache Tomcat is 9, we have been using the [Tomcat 8 release](https://tomcat.apache.org/download-80.cgi) for maintaining stability.

## MySQL

We chose the [MySQL](https://www.mysql.com/) relational database management system (RDBMS) as a data persistence facility for Score. While it is possible to make Score compatible with multiple RDBMS; more resources are required to maintain configuration files and database update scripts. In spite of the fact that the latest release of the MySQL is 8, we have been using the [MySQL 5.7 release](https://dev.mysql.com/doc/relnotes/mysql/5.7/en/) for maintaining stability.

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

* Execute a [schema script](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/release/1.1.1.2d/srt-import/src/main/resources/schema-mysql.sql) for creating table

* Execute a [data script](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/release/1.1.1.2d/srt-import/src/main/resources/data-mysql.sql) for initial data

2. Install Apache Tomcat 8

* Setting _<your_tomcat_path>/conf/context.xml_ for linking database resources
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

Download [MySQL Connector/J](http://central.maven.org/maven2/mysql/mysql-connector-java/5.1.47/mysql-connector-java-5.1.47.jar) and copying MySQL Connector/J into Tomcat shared library directory
```
cp mysql-connector-java-5.1.47.jar <your_tomcat_path>/lib
```
See details at [here](https://dev.mysql.com/doc/connector-j/5.1/en/).

* Deploying [_srt-webapp-1.1.1.2d.war_](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/release/1.1.1.2d/docker-images/srt-web/mysql/srt-webapp-1.1.1.2d.war) package file for a ROOT('/') path
```
cp srt-webapp-1.1.1.2d.war <your_tomcat_path>/webapp/ROOT.war
```

* (Optional) Deploying [_docs.tar.gz_](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/blob/release/1.1.1.2d/docker-images/srt-web/mysql/docs.tar.gz) for the [User Guide](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/544)
```
rm -rf /<your_tomcat_path>/webapps/docs/*
tar -xzf docs/docs.tar.gz -C /<your_tomcat_path>/webapps/docs
```

## Docker containerization
See [here](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/OAGIS-SRT-Environment-Installation-Guide-using-Docker).