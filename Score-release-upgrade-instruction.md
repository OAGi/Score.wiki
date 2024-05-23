# How to upgrade from Score 3.0.x to 3.1.0

1. Score 3.0.x user MUST upgrade DB schemas through the migration script [mig_3.0.4_to_3.1.0.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.0.4_to_3.1.0.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.

2. Make a backup of your data from your instance using MySQL Workbench or other third-party database management tools. Ensure that it is downloaded from your Docker `srt-repo` image, if you are using the `docker exec` command for the backup.

3. Stop docker-compose instances using the `docker-compose down` command.

4. Delete existing volumes to clean data.
     -  In order to find the docker DB volume, run the following command:
        ```bash
        docker volume ls | grep db-volume | awk '{print $2;}'
        ```	    
     -  Remove the volume
        ```bash
        docker volume rm {volume_name}
        ```

5. Update the tag in `docker-compose.yml` from 3.0.x to 3.1.0.

6. Run docker-compose instances using the `docker-compose up -d` command.

7. After a few minutes, the instance will initiate. Import the backup data to the instance.

8. Run the following 'post-process' script to ensure all DB tables have the 1B+ ID numbers.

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
