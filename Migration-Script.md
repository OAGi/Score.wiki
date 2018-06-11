# Migration Script
This page describes what the migration script is, and how to execute it when the OAGIS database image which built by Docker, [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo/) (_srt-repo_ for short), needs to be updated.

## What is the migration script
When we release the updated version of our application, SRT, sometimes the existing database schema and data which kept on your machine by the Docker volume need to be also updated. Since the _srt-repo_ designed when the initializing of the schema and data would execute only when the volume is empty, it will not affect to your existing one even if you change the _srt-repo_ tag.

Thus, we provide the method to keep consistency with updated releases by a file written in the vendor-specific SQL, the migration script in which consists of DDL and DML statements.

## Where is the migration script
When we announce the updated release in need of updating the database schema and data, we will update the script location in this page.

### Oracle XE 11g
* Justransform_08212017 to 1.0: [mig_ Justransform_08212017_to_1.0_oracle.sql](https://drive.google.com/open?id=1gTNJZezUSZ91833q3XN3Apv6c-UFoQjl)  
* 1.0 to 1.1: [mig_1.0_to_1.1_oracle.sql](https://drive.google.com/open?id=1AyP9tstCbDH4xIn5HtLkwIHzXqnoDa1M)

### MySQL 5.7
* 1.0 to 1.1: [mig_1.0_to_1.1_mysql.sql](https://drive.google.com/open?id=1Ki9Hf-A2izFHYLbDkj62VYUT6MD_ihCq)

## How to execute the migration script
Note that if you have an experience executing the migration script, you can skip this section.

### Oracle XE 11g
You can execute the migration script using SQL clients such as the [Oracle SQL Developer](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index.html). The following instruction explain the way to execute the migration script in the Oracle SQL Developer. If you are using other SQL clients, you might be able to find the instruction as a similar way.

1. Access to the docker container

![](https://user-images.githubusercontent.com/16102116/41205763-a40f65dc-6cc7-11e8-8e95-f8edd63d0827.png)

* Username: oagi
* Password: oagi
* Hostname:  
&nbsp;&nbsp;&nbsp; localhost (if you use the Docker CE, a newer Docker distributed binary)  
&nbsp;&nbsp;&nbsp; 192.168.99.100 (if you use the Docker Toolbox, but it might be different under your circumstances)
* Port    : 1521
* SID     : XE

2. Open the migration script file

* Click File > Open menu.
* Choose the migration script file.

![](https://user-images.githubusercontent.com/16102116/41205971-0b8ef378-6ccb-11e8-8b98-db5863c0e971.png)

3. Run statements

* Click `Run Script` button which located on the left-upper side.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ![](https://user-images.githubusercontent.com/16102116/41206007-63b54b88-6ccb-11e8-80cf-4ae0ec2dead4.png)



