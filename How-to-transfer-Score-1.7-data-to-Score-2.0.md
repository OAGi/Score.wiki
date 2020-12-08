### 0. Pre-Data Verification
Check the data in Score 1.7 for accurate data transfer.
 
You can connect to the data base in Score 1.7 and use the following query to determine if there is any invalid data.


- This query updates the ASBIEP that references deduplicated ASCCP in Oagis 10.6. 
```
-- Check
SELECT 
	`asbiep`.`guid`, `ascc`.`den`, `target_asccp`.`asccp_id`
FROM
	`asbiep`
	JOIN `asbie` ON `asbiep`.`asbiep_id` = `asbie`.`to_asbiep_id`
	JOIN `ascc` ON `asbie`.`based_ascc_id` = `ascc`.`ascc_id`
	JOIN `asccp` AS `target_asccp` ON `ascc`.`to_asccp_id` = `target_asccp`.`current_asccp_id`
    LEFT JOIN `asccp` ON `asbiep`.`based_asccp_id` = `asccp`.`asccp_id`
WHERE
    `asccp`.`asccp_id` IS NULL;

-- Fix
UPDATE `asbiep` SET `based_asccp_id` =  {`target_asccp`.`asccp_id`} WHERE `guid` = '{`asbiep`.`guid`}';

-- Example 
UPDATE `asbiep` SET `based_asccp_id` =  7468 WHERE `guid` = 'oagis-id-35553cae45db42b5a07234dff2d18fc0';
```

- If 'Value Domain Restriction' is not specified in BBIE_SC, update to default value.
```
-- Check
SELECT
    `dt_sc`.`guid`, `dt_sc`.`property_term`, `dt_sc`.`representation_term`
FROM
    `bbie_sc`
    JOIN `dt_sc` ON `bbie_sc`.`dt_sc_id` = `dt_sc`.`dt_sc_id`
WHERE
    `bbie_sc`.`dt_sc_pri_restri_id` IS NULL AND `bbie_sc`.`code_list_id` IS NULL AND `bbie_sc`.`agency_id_list_id` IS NULL;

-- Fix to default value
UPDATE
    `bbie_sc` 
     JOIN `dt_sc` ON `bbie_sc`.`dt_sc_id` = `dt_sc`.`dt_sc_id`
     JOIN `bdt_sc_pri_restri` ON `bdt_sc_pri_restri`.`bdt_sc_id` = `dt_sc`.`dt_sc_id` AND `bdt_sc_pri_restri`.`is_default` = 1
SET
    `bbie_sc`.`dt_sc_pri_restri_id`  = `bdt_sc_pri_restri`.`bdt_sc_pri_restri_id`
WHERE
    `bbie_sc`.`dt_sc_pri_restri_id` IS NULL AND `bbie_sc`.`code_list_id` IS NULL AND `bbie_sc`.`agency_id_list_id` IS NULL;
```

- 'mig_1.1.2_to_1.1.2.3_mysql.sql' was not executed.
```
-- Check
SELECT
    `acc`.`guid`, `acc`.`object_class_term`
FROM
    `abie`
    JOIN `acc` ON `abie`.`based_acc_id` = `acc`.`acc_id`
WHERE
    `acc`.`oagis_component_type` = 3;
```
For this case you can download the [migration file](https://drive.google.com/file/d/1CC_NeCmpbm2WiY1pcAdx417yUrSDLK-F/view?usp=sharing) and import this to Score 1.7 DB to fix.

- 'Carrier Route Base. Status. Status' remains in BIE. It should be removed in 'Oagis_10_5_to_10_6.sql'.
```
SELECT
	`asbie`.`guid`, `ascc`.`den`, `asbie`.`is_used`
FROM
	`asbie`
	JOIN `ascc` ON `asbie`.`based_ascc_id` = `ascc`.`ascc_id`
WHERE
	`ascc`.`den` = 'Carrier Route Base. Status. Status';
	
-- Remove association in BIE.
DELETE FROM `asbie` WHERE `guid` = '{`asbie`.`guid`}';	
-- E.g.
DELETE FROM `asbie` WHERE `guid` = 'oagis-id-94468137bb3d44638afad6c682f1cedc';
```



### 1. Copy and create new docker-compose file

Add a Transfer service to the existing Score 1.7 services and save it as `docker-compose-1-7.yml`.

```
version: "3.1"
services:
  frontend:
    image: oagi1docker/srt-web:1.7.0.2
    ports:
      - 80:80
    links:
      - backend
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:1.7.0.2
    ports:
      - 8080:8080
    links:
      - db
      - redis
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - db
      - redis

  transfer:
    image: oagi1docker/srt-transfer:1.0
    ports:
      - 5000:5000
    links:
      - db
    depends_on:
      - db

  db:
    image: oagi1docker/srt-repo:1.7.0
    ports:
      - 3306:3306
    volumes:
      - db-volume:/var/lib/mysql

  redis:
    image: redis:4
    ports:
      - 6379:6379
    volumes:
      - redis-volume:/data

volumes:
  db-volume:
  redis-volume:
```

The default port for the Score transfer service is 5000.

The network where Score 1.7 is being serviced must be accessible as port 5000.
Or change it to an available port.

### 2. Stop current running Score 1.7 and restart with the `docker-compose-1-7.yml`

Turn on the terminal to exit the existing Score 1.7 docker-compose.

`docker-compose stop`

Restart Score 1.7 with the new settings.

`docker-conpose -f docker-compose-1-7.yml up`

### 3. Score 1.7 data export
You can now access http://{your host name}:{your port number} through a browser.

Based on localhost, the connection address is http://localhost:5000.

#### Connect to Score 1.7 database
Enter the information to access the Score 1.7 database.
The default settings for the Score are as follows.

Host: `db`

Username: `oagi`

Password: `oagi`

Database Schema: `oagi`

Port: `3306`

After entering the information, click `Save & Next` button to move on to the next step.

![transfer-source](https://user-images.githubusercontent.com/10194354/101513376-181f4e00-394a-11eb-8dd8-169c790e28f7.png)

#### Exporting Score 1.7 data
At this stage, you can export the data by click the `Start` button.

When exporting is complete, the browser automatically starts downloading the `score.xml` file.

![transfer-export](https://user-images.githubusercontent.com/10194354/101513374-1786b780-394a-11eb-8fe5-d6bec8ea608b.png)

You have completed all required tasks in Score 1.7.

If you launch Score 2.0 from the same instance, you can press Ctrl+C to stop the Score 1.7 on terminal.

### 4. Run Score 2.0 
Run Score 2.0 with the Transfer service with the following settings:
```
version: "3.1"
services:
  frontend:
    image: oagi1docker/srt-web:2.0.0b
    ports:
      - 80:80
    links:
      - backend
    environment:
      - GATEWAY_HOST=backend
      - GATEWAY_PORT=8080
    depends_on:
      - backend

  backend:
    image: oagi1docker/srt-http-gateway:2.0.0b
    ports:
      - 8080:8080
    links:
      - db
      - redis
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - db
      - redis

  transfer:
    image: oagi1docker/srt-transfer:1.0
    ports:
      - 5000:5000
    links:
      - db
    depends_on:
      - db

  db:
    image: oagi1docker/srt-repo:2.0.0b
    ports:
      - 3306:3306
    volumes:
      - db-volume:/var/lib/mysql

  redis:
    image: redis:4
    ports:
      - 6379:6379
    volumes:
      - redis-volume:/data

volumes:
  db-volume:
  redis-volume:
```  
Same as in Score 1.7, the Transfer service running at port 5000. Connect to the Transfer service with the hostname of Score 2.0 and port number.

Based on localhost, the connection address also same as http://localhost:5000.

#### Connect to Score 2.0 database
Same as Score 1.7, the default settings of 2.0 are as follows.

Host: `db`

Username: `oagi`

Password: `oagi`

Database Schema: `oagi`

Port: `3306`

After entering the information, click `Save & Next` button to move on to the next step.

![transfer-destination](https://user-images.githubusercontent.com/10194354/101513371-1786b780-394a-11eb-96e0-a6bd781ab42e.png)

#### Update the `score.xml` file
Upload the `score.xml` file that you received from Score 1.7.

![transfer-upload](https://user-images.githubusercontent.com/10194354/101513370-1786b780-394a-11eb-96c8-721d7b0c83a0.png)

#### Setup a non-standard Namespace

In Score 2.0, Namespace must be specified for all Core components. 
Create a non-standard Namespace to use as the default of End-user Core components. 
Non-standard namespace can only be created by End-user, so we need at least one End-user account.
You can enter the URI and it must follow the [URI format](https://tools.ietf.org/html/rfc3986).

![transfer-namespace](https://user-images.githubusercontent.com/10194354/101513368-16ee2100-394a-11eb-870b-84912739db66.png)

#### Import data to Score 2.0

You can import the data by click the `Start` button.

Once the import is complete, validation proceeds and automatically downloads the `Diff.txt` file.

If there is data different from 1.7 and 2.0, it will be show up in the diff file.

![transfer-import](https://user-images.githubusercontent.com/10194354/101513364-16558a80-394a-11eb-90bb-6c5b9ec45946.png)






