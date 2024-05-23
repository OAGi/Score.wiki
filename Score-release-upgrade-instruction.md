# How to upgrade from Score 3.0.x to 3.1.0

1. Make a backup data from your instance using MySQL Workbench or other third-party database management tools.  Ensure that is downloaded from your Docker srt-repo image, if you using docker exec command for the backup.

2. Stop docker-compose instances using the 'docker-compose down' command

3. Delete existing volumes to clean data.
     -  In order to find the docker DB volume, run the following command:
	    docker volume ls | grep db-volume | awk '{print $2;}'
     -  Remove the volume
	    docker volume rm {volume_name}

4. Update the tag in docker-compose.yml from 3.0.x to 3.1.0

5. Run docker-compose instances using the 'docker-compose up -d' commands

6. After a few minutes, it will initiate, and import a backup data to the instance

7. Run the following 'post process' script to make all DB tables have the 1B+ ID numbers.

```sql
-- Post processes --

ALTER TABLE `acc` AUTO_INCREMENT = 100000001;
ALTER TABLE `acc_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `agency_id_list` AUTO_INCREMENT = 100000001;
ALTER TABLE `agency_id_list_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `agency_id_list_value` AUTO_INCREMENT = 100000001;
ALTER TABLE `agency_id_list_value_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `app_user` AUTO_INCREMENT = 100000001;
ALTER TABLE `ascc` AUTO_INCREMENT = 100000001;
ALTER TABLE `ascc_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `bcc` AUTO_INCREMENT = 100000001;
ALTER TABLE `bcc_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `asccp` AUTO_INCREMENT = 100000001;
ALTER TABLE `asccp_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `bccp` AUTO_INCREMENT = 100000001;
ALTER TABLE `bccp_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `bdt_pri_restri` AUTO_INCREMENT = 100000001;
ALTER TABLE `bdt_sc_pri_restri` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_awd_pri` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_awd_pri_xps_type_map` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_ref_spec` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_sc_awd_pri` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_sc_awd_pri_xps_type_map` AUTO_INCREMENT = 100000001;
ALTER TABLE `cdt_sc_ref_spec` AUTO_INCREMENT = 100000001;
ALTER TABLE `code_list` AUTO_INCREMENT = 100000001;
ALTER TABLE `code_list_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `code_list_value` AUTO_INCREMENT = 100000001;
ALTER TABLE `code_list_value_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `dt` AUTO_INCREMENT = 100000001;
ALTER TABLE `dt_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `dt_sc` AUTO_INCREMENT = 100000001;
ALTER TABLE `dt_sc_manifest` AUTO_INCREMENT = 100000001;
ALTER TABLE `log` AUTO_INCREMENT = 100000001;
ALTER TABLE `namespace` AUTO_INCREMENT = 100000001;
ALTER TABLE `seq_key` AUTO_INCREMENT = 100000001;

-- End of 'Post processes' --
```
