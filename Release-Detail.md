From latest to oldest.

# 1.1.0
This release has a beta JSON schema generation function. It is beta because OAGi JSON/Mobile working group has not finalized the JSON schema Naming and Design Rules and respectively the necessary production rules to generate JSON schema from the SRT repository. Please make sure that your `docker-compose.yml` file points to the image tags 1.1.0 for both the `oagi1docker/srt-repo` and `oagi1docker/srt-web`. Please read below if you are not doing a clean docker-based installation of 1.1.0. 

**IMPORTANT** Please note that there are database changes in this release. For the docker-based deployment, if you have used the prior version of the docker image with a specific [volume](https://docs.docker.com/storage/volumes/) and try to update by changing the tag to 1.1.0, it does not affect any changes to the existing schema and data, because the `oagi1docker/srt-repo` image designed that the initial script only will be executed when the volume is empty. Thus, in that case, you MUST alter your schema and data by executing this downloadable [migration script](https://drive.google.com/open?id=1AyP9tstCbDH4xIn5HtLkwIHzXqnoDa1M) that contains DDL and DML statements for updating database described in this [1.0.0 to 1.1.0 document](https://drive.google.com/open?id=1kvmNsvmtI9F6wXNXLW0pJmTzl4aBsXLKD6Q4NNHmRpg). 
In order to run the script, you can use any SQL clients like the [Oracle SQL Developer](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index.html). Instead, the SQL\*Plus in the docker container also can be used. The following command prompt sequences describe how to run the script in the SQL\*Plus.

```
> CNT_ID=`docker container ls | grep srt-repo | awk '{print $1}'` # Suppose that the srt-repo is running.
> docker cp mig_1.0_to_1.1_oracle.sql $CNT_ID:/u01/app/oracle     # Copy the script file to the container.
> docker exec -it $CNT_ID /bin/bash                               # Execute /bin/bash of the container.

root:/# su - oracle                                               # Change the session to the 'oracle' user.
oracle:~$ sqlplus oagi/oagi                                       # Execute SQL\*Plus

SQL> @mig_1.0_to_1.1_oracle.sql                                   # Run the script
```

# 1.0.1
The significant change in this release is the UI update. Menus have been changed to consistently use Core Component terminology as the main label while standard specific (such as OAGIS) terms are in the UI component's tool tip and parenthesis of form labels. To display tool tips, the user click on the username drop down menu and select the specific terminology.

It is also IMPORTANT to note that this release has no database change (and hence there is no 1.0.1 tag in the SRT-repo docker repository). However, there is a UI simplification that may affect existing data. Specifically, on the BIE (formerly Profile BOD) page, if you have specified Definition in the text box other than ASBIE Definition and BBIE Definition, the UI in 1.0.1 no longer display those definitions. We assume that no one has used other definitions other than the ASBIE Definition box and the BBIE Definition box. 

Other minor fixes and enhancements are also included. Check the "1.0.1 Milestone" in the Issues log.  

We have created a link between 1.0.1 tag and 1.0 tag of the srt-web docker images. In this way, the user who pull 1.0 tag will automatically get 1.0.1 tag of the srt-web and going forward the latest 1.0.x releases. This is described in more detail in the [OAGIS SRT Environment Installation Guide using Docker](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/OAGIS-SRT-Environment-Installation-Guide-using-Docker)

# 1.0-mysql
This is the release 1.0 but with MySQL database backend. It is IMPORTANT to note that this is a development test to use MySQL as the backend database. It has not received much testing. 

# Tag: 20180126. This tag is synonymous with 1.0 tag
* CC revision was added.
* Release management was added, although still not quite stable.
* User management was added.
* Profile BOD (or now any component can be profiled) can now be managed with multiple OAGIS releases. Although the extension is limited to OAGIS CCs. The end user defined CC (EUDCC) management still need an enhancement.
* Ownership of CCs can be transferred.
* There are also many other bug fixes and UI improvements such as on the Profile BOD editing page - changing the update successful message to a floating dialog box and that the tree position is not reset to the top after the update.

# Tag: Justransform_08122017
This is the version given to JT. It can handle only one OAGIS release. Limited CC editing, i.e., The user can create/update CC but cannot revise. The profile BOD, Context, and Code List managements are stable. The user can only extend a profile BOD using OAGIS CCs and end user defined CCs.

