The following instructions only work for Score 1.7.x. Thus, if you are not working on it, please see [Release Detail page](https://github.com/OAGi/Score/wiki/Release-Detail) to make it up-to-date. Also, you should know how to connect the database through MySQL client programs.

### 0. Pre-Data Verification

This is a data validation step to make sure that current data in Score 1.7.x are correct. When you execute the following queries, the results should be empty if your data are valid.

- Check if there is a referential integrity problem in ASBIEP.
```sql
SELECT `asbiep`.`guid`, `ascc`.`den`, `target_asccp`.`asccp_id`
FROM `asbiep`
JOIN `asbie` ON `asbiep`.`asbiep_id` = `asbie`.`to_asbiep_id`
JOIN `ascc` ON `asbie`.`based_ascc_id` = `ascc`.`ascc_id`
JOIN `asccp` AS `target_asccp` ON `ascc`.`to_asccp_id` = `target_asccp`.`current_asccp_id`
LEFT JOIN `asccp` ON `asbiep`.`based_asccp_id` = `asccp`.`asccp_id`
WHERE `asccp`.`asccp_id` IS NULL;
```

If you found rows in results, please execute the queries using the results as below,
```sql
UPDATE `asbiep` SET `based_asccp_id` = {`target_asccp`.`asccp_id`} WHERE `guid` = '{`asbiep`.`guid`}';
-- Example
-- UPDATE `asbiep` SET `based_asccp_id` = 7468 WHERE `guid` = 'oagis-id-35553cae45db42b5a07234dff2d18fc0';
```

- Check if there is a null reference to the primitives in BBIE_SC
```sql
SELECT `dt_sc`.`guid`, `dt_sc`.`property_term`, `dt_sc`.`representation_term`
FROM `bbie_sc`
JOIN `dt_sc` ON `bbie_sc`.`dt_sc_id` = `dt_sc`.`dt_sc_id`
WHERE `bbie_sc`.`dt_sc_pri_restri_id` IS NULL AND `bbie_sc`.`code_list_id` IS NULL AND `bbie_sc`.`agency_id_list_id` IS NULL;
```

If you found rows in results, please execute the following query,

```sql
UPDATE
    `bbie_sc` 
     JOIN `dt_sc` ON `bbie_sc`.`dt_sc_id` = `dt_sc`.`dt_sc_id`
     JOIN `bdt_sc_pri_restri` ON `bdt_sc_pri_restri`.`bdt_sc_id` = `dt_sc`.`dt_sc_id` AND `bdt_sc_pri_restri`.`is_default` = 1
SET
    `bbie_sc`.`dt_sc_pri_restri_id`  = `bdt_sc_pri_restri`.`bdt_sc_pri_restri_id`
WHERE
    `bbie_sc`.`dt_sc_pri_restri_id` IS NULL AND `bbie_sc`.`code_list_id` IS NULL AND `bbie_sc`.`agency_id_list_id` IS NULL;
```

- Check the case of that there is ABIEs refers to ACC whose `component_type` is a group.
```sql
SELECT
    `acc`.`guid`, `acc`.`object_class_term`
FROM `abie`
JOIN `acc` ON `abie`.`based_acc_id` = `acc`.`acc_id`
WHERE
    `acc`.`oagis_component_type` = 3;
```

If you found rows in results, please execute [mig_1.1.2_to_1.1.2.3_mysql.sql](https://drive.google.com/file/d/1CC_NeCmpbm2WiY1pcAdx417yUrSDLK-F/view?usp=sharing).

- Check the case that there is 'Carrier Route Base. Status. Status' ASBIEP.
```sql
SELECT `asbie`.`guid`, `ascc`.`den`, `asbie`.`is_used`
FROM `asbie`
JOIN `ascc` ON `asbie`.`based_ascc_id` = `ascc`.`ascc_id`
WHERE `ascc`.`den` = 'Carrier Route Base. Status. Status';
```

```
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

After filling the information out, click `Save & Next` button to move to the next step.

![transfer-source](https://user-images.githubusercontent.com/10194354/101513376-181f4e00-394a-11eb-8dd8-169c790e28f7.png)

#### Exporting Score 1.7 data
At this stage, you can export the data by clicking the `Start` button.

When exporting is complete, the browser automatically starts downloading the `score.xml` file.

![transfer-export](https://user-images.githubusercontent.com/10194354/101513374-1786b780-394a-11eb-8fe5-d6bec8ea608b.png)

Now, exporting step is over. If you want to launch Score 2.0 in the same machine, you should stop docker containers via the following command,

```bash
shell> docker-compose down
```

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

#### Setup a non-standard namespace

In Score 2.0, every core component including user extensions and code lists should have a namespace. Thus, a namespace for those should be created before the importing gets started. To do so, choose any end-user account to specify the owner of the namespace and put URI (mandatory, must follow the [URI format](https://tools.ietf.org/html/rfc3986)). You also can put prefix and description for the namespace.

![transfer-namespace](https://user-images.githubusercontent.com/10194354/101513368-16ee2100-394a-11eb-870b-84912739db66.png)

#### Import data to Score 2.0

You can import the data by clicking the `Start` button.

Once the import process is completed, validation procedure will proceed and it automatically downloads the `Diff.txt` file.

If there is a differential in between 1.7 and 2.0, it will be showed up in the diff file.

![transfer-import](https://user-images.githubusercontent.com/10194354/101513364-16558a80-394a-11eb-90bb-6c5b9ec45946.png)






