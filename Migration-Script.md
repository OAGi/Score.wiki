# Migration Script
This page describes what the migration script is, and how to execute it when the OAGIS Repository database image which built by Docker, [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo/) (_srt-repo_ for short), needs to be updated.

## What is the migration script
When we release the updated version of our application, SRT, sometimes the existing database schema and initial data which kept on your machine by the Docker volume need to be also updated. Since the _srt-repo_ image was designed such that the the schema and data are initialized only when the volume is empty, your existing installation will not be affected  even if you change the _srt-repo_ tag.

Thus, we provide the method to keep consistency with updated releases by a file written in the vendor-specific SQL, namely the migration script, which consists of DDL and DML statements.

## Where is the migration script
When we announce the updated release in need of updating the database schema and data, we will update the script location in this page.

### Oracle XE 11g
* Justransform_08212017 to 1.0: [mig_ Justransform_08212017_to_1.0_oracle.sql](https://drive.google.com/open?id=1gTNJZezUSZ91833q3XN3Apv6c-UFoQjl)  
* 1.0.0 to 1.1.0: [mig_1.0_to_1.1_oracle.sql](https://drive.google.com/open?id=1AyP9tstCbDH4xIn5HtLkwIHzXqnoDa1M)

### MySQL 5.7
* 1.0.0 to 1.1.0: [mig_1.0_to_1.1_mysql.sql](https://drive.google.com/open?id=1Ki9Hf-A2izFHYLbDkj62VYUT6MD_ihCq)
* 1.1.0_0 to 1.1.0_3d: [mig_1.1.0_0_to_1.1.0_3d_mysql.sql](https://drive.google.com/open?id=1ZnndNKg0tlPURYW-eVf9t9RaN7NVxzBA)
* 1.1.0_3d to 1.1.1.2d: [mig_1.1.0.3d_to_1.1.1.2d_mysql.sql](https://drive.google.com/open?id=1xryO4W-43SDF79a41hFFyedh9CEQzNW8)
* 1.1.2.x to 1.1.2.3: [mig_1.1.2_to_1.1.2.3_mysql.sql](https://drive.google.com/file/d/1VmrPXA1eUTDlXU-BrdxvorklEXIRrQ0h/view?usp=sharing)
* 1.1.2.3 to 1.2.0: [mig_1.1.2.3_to_1.2.0.sql](https://drive.google.com/file/d/1yjX5CwO2Ng9nuCXw-PShDvDf7Uez4fog/view?usp=sharing)
* 1.2.0 to 1.3.0: [mig_1.2.0_to_1.3.0.sql](https://drive.google.com/open?id=1uFTmoR41UyDg4OmOl2kIHXxi7PQ_Oi-0)
* 1.3.0 to 1.4.0: [mig_1.3.0_to_1.4.0.sql](https://drive.google.com/file/d/16oFJtAzmoPqwANEkVRaetUexFjaw6oUD/view?usp=sharing)
* 1.4.0 to 1.5.0: [mig_1.4.0_to_1.5.0.sql](https://drive.google.com/file/d/1poq294W9c4H3fNg0Pf_DJE9IrXOnKhXV/view?usp=sharing)
* 1.5.0 to 1.6.0: [mig_1.5.0_to_1.6.0.sql](https://drive.google.com/file/d/1kevSnJ2mA6fUjrJbpJquj6yiCre9mEDA/view?usp=sharing)
* 1.6.0 to 1.7.0: [mig_1.6.0_to_1.7.0.sql](https://drive.google.com/file/d/14SN0KCiqqzR3cmHhBjCZsPXYNnrwyJbJ/view?usp=sharing)

### OAGIS
* 10.5 to 10.6: [oagis_10_5_to_10_6.sql](https://drive.google.com/open?id=1obPP_C64u1NK1_Nq465tQfqebQXmGx5x)
** Patch 10.5 to 10.6: [patch_oagis_10_5_to_10_6.sql](https://drive.google.com/file/d/1dmetmZg4N33x99KBOiVQwBrPOe6MezWj/view?usp=sharing)

## How to execute the migration script
Note that if you have an experience executing the migration script, you can skip this section.

### Oracle XE 11g
You can execute the migration script using SQL clients such as the [Oracle SQL Developer](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index.html). If you don't have Oracle SQL Developer installed, please download and install it on your HOST machine. The following is the instruction to execute the migration script in the Oracle SQL Developer. If you are using other SQL clients, you might find the process to be similar but it is not covered here.

1. Open Oracle SQL Developer and create a connection to SRT database within the docker container. If a connection already exists simply make the connection and skip the rest of this step.

[Create Connection Menu]  
![Create Connection Menu](https://user-images.githubusercontent.com/16102116/41252809-493b7ed2-6d8c-11e8-9637-dd35ed5aa66e.png)

[New / Select Database Connection]  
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



