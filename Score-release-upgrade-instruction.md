	# How to upgrade from Score 3.0.x to 3.1.0

        1. Make a backup data from your instance using MySQL Workbench or other third-party database management tools. 

        2. Stop docker-compose instances using the 'docker-compose down' command

	3. Delete existing volumes to clean data.
		3.1. In order to find the docker DB volume, run the following command:
			docker volume ls | grep db-volume | awk '{print $2;}'
		3.2. Remove the volume
			docker volume rm {volume_name}

	4. Update the tag in docker-compose.yml from 3.0.x to 3.1.0

	5. Run docker-compose instances using the 'docker-compose up -d' commands

	6. After a few minutes, it will initiate, and import a backup data to the instance

	7. Run the 'post process' script to make all DB tables have the 1B+ ID numbers.
