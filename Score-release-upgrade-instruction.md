	4.1. Make a backup data from all instances using MySQL Workbench
	4.2. Stop docker-compose instances using the 'docker-compose down' command
	4.3. Delete existing volumes to clean data.
		4.3.1. In order to find the docker DB volume, run the following command:
			docker volume ls | grep db-volume | awk '{print $2;}'
		4.3.2. Remove the volume
			docker volume rm {volume_name}

	4.4. Update the tag in docker-compose.yml from 3.0.x to 3.1.0
	4.5. Run docker-compose instances using the 'docker-compose up -d' commands
	4.6. After a few minutes, it will initiate, and import a backup data to the instance.
	4.7. Run the 'post process' script (See the next Slack message) to make all DB tables have the 1B+ ID numbers.
5. Update the 'Release Detail' page (https://github.com/OAGi/Score/wiki/Release-Detail)