# Purpose
This is a simple guide to install the OAGIS Repository on [Oracle XE 11g](http://www.oracle.com/technetwork/database/database-technologies/express-edition/overview/index.html)docker image and SRT Application on [Tomcat 8](http://tomcat.apache.org/) docker image using [Docker Toolbox](https://www.docker.com/products/docker-toolbox). It only shows basic commands and use default configurations. Keep in mind that the main purpose of Docker deployment is for testing of the application.

# Caveat
The OAGIS Repository image relies on an Oracle XE Docker image maintained by a third party. In the event that the person takes down the image, the installation will fail.

# Obtaining and Installing Docker Toolbox

Docker Toolbox is an executable installer package to easily provide a [Docker](https://www.docker.com/) environment on a computer system. You can obtain this via Docker Toolbox Homepage or the below links:

Windows User: https://download.docker.com/win/stable/DockerToolbox.exe
Mac User: https://download.docker.com/mac/stable/DockerToolbox.pkg

After it is downloaded on your local machine, you can double-click the file and follow the instruction.

# Setting up the OAGIS Repository and the OAGIS SRT Application from their Docker Hub images

The [OAGIS Repository](https://hub.docker.com/r/oagi1docker/srt-repo/) and the [OAGIS SRT Application](https://hub.docker.com/r/oagi1docker/srt-web/) are posted on the Docker Hub as two separate Docker images. You can access it if you have appropriate permission. This tutorial used a [Docker Compose](https://docs.docker.com/compose/) to pull down and run the images for novice users. 

First, you need to create a Docker Compose file as shown below (using a text editor). This file can be located at anywhere on your local machine but needs to be named ‘docker-compose.yml’.

    version: "3.0"   
    services:
      db:
        image: oagi1docker/srt-repo
        ports:
          - 1521:1521
          - 18080:8080 
      web:
        image: oagi1docker/srt-web
        ports:
          - 8080:8080
        links:
          - db:srt-repo
        depends_on:
          - db
[docker-compose.yml]

If you want to pull images with a specified tag name, you can provide it as follows:

    version: "3.0"
    services:
      db:
        image: oagi1docker/srt-repo:20180126
        ports:
          - 1521:1521
          - 18080:8080
    
      web:
        image: oagi1docker/srt-web:20180126
        ports:
          - 8080:8080
        links:
          - db:srt-repo
       depends_on:
      - db
[docker-compose.yml with ‘20180126’ tag]

See available tags (i.e., releases) at https://hub.docker.com/r/oagi1docker/srt-web/tags/ and https://hub.docker.com/r/oagi1docker/srt-repo/tags/ (note that ‘latest’ is a docker built-in tag, it does not mean the latest. Basically, ignore it.). See release notes at https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/Release-Detail. 

Ensure that port numbers 1521, 18080, and 8080 are free on your local machine (for example, if you have an Oracle database running locally using 1521, you need to shut it down or change your local database to use other ports). You can use netstat >> out.txt command on your OS terminal to output all the network activities. Open the out.txt, which should be in the same directory where you execute the netstat command, and search for the those port numbers to make sure that they are not used.

Next, open the Docker Quickstart Terminal, which was installed as part of the Docker Toolbox.



After the terminal opens, you will see a screen like above. You need to note down the IP address as highlighted. This can be different on your machine.

Log in with your Docker Hub credential
Because the SRT images are in private docker repositories, you have to login to Docker Hub first as follows:

$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: <type your username>
Password: <type your password>
Login Succeeded
$


Now, execute the following command at the location of a Docker Compose file (for example, if you put the file in say, c:\temp, you need to execute first in Windows - “$ cd \c\temp” - then execute the below command):

$ docker-compose up
Creating dockerimages_db_1 ... 
Creating dockerimages_db_1 ... done
Creating dockerimages_web_1 ... 
Creating dockerimages_web_1 ... done
Attaching to dockerimages_db_1, dockerimages_web_1
db_1   | Database not initialized. Initializing database.
...

This will pull the images down from the Docker Hub, create containers for the OAGIS Repository and the OAGIS SRT Application, and run the Oracle database and Tomcat. It will take a several minutes for the first execution. The process completes when you can see the following messages:d

For the OAGIS Repository:
User altered.
or
Starting Oracle Database 11g Express Edition instance.
or
Database ready to use. Enjoy! ;)

For the OAGIS SRT Application:
INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["http-nio-8080"]
INFO [main] org.apache.coyote.AbstractProtocol.start Starting ProtocolHandler ["ajp-nio-8009"]

Note: Unfortunately, sometimes these messages never show up on the screen. If the screen does not print out any message for several minutes, move to the next step to test the environment. 

Important: Every time the ‘docker-compose up’ command is executed, the latest images will be pulled from the Docker Hub when there is no tag specific and there is an update.

Testing the OAGIS SRT environment
You can test the OAGIS SRT environment after the installation has completed. Open the browser and type the following URL (note the IP address you remember from earlier):

192.168.99.100:8080

Go ahead and create a end user account so that you can log in to the application. To log in as an OAGIS developer, use oagis/oagis as the user name as password. If web page loads but you cannot log in, it perhaps means that the database is not successfully created. Try removing the volumes line (and its following line) and do execute the ‘docker-compose up’ again.

If you want to access the OAGIS Repository directly via a database client, use the following parameters:

Hostname: 192.168.99.100
Port: 1521
SID: xe
Username: oagi
Password: oagi
How to shutdown the container?
You can hit Ctrl+C on the Docker tool box terminal.

^CGracefully stopping... (press Ctrl+C again to force)
Stopping dockerimages_web_1 ... done
Stopping dockerimages_db_1 ... done
$
How to restart?
Execute the ‘docker-compose up’ again. 

Warning: Every time the ‘docker-compose up’ command is executed, the latest images will be pulled from the Docker Hub if there is any update. If the SRT repository image has been updated, the restart will fail. In that situation, you need to remove the database volume first. See next section for how to do this. Keep in mind that you will lose the data you have created in the system.

At present, there is no way to restart the container with the existing, local images that prevent pulling of the latest images.
How to get a clean install again?
You can remove all images and data in the docker machine named ‘default’ which created by the Docker Toolbox as follows:

$ docker-machine rm default



It will be recreated when you open the Docker Quickstart Terminal again.
