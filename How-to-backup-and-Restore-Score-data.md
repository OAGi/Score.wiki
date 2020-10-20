We recommend that you back up your current data before upgrading your Score. If there is any upgrade issue, you can restore the data as well.

You can back up data using [MySQL Workbench](https://www.mysql.com/products/workbench/) as MySQL DB is currently in use by Score by default.
Workbench is available on Windows and Mac, and on Linux. Use the [mysqldump](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) command to back up data.

## 1.Connect to Score Database 

Connect to mysql on the host where the DB of the Score is installed.

> Host: "{user_host_domain}"
>
> User: "oagi"
>
> Password: "oagi" (default)
>
> Default Schema: "oagi"

![host](https://user-images.githubusercontent.com/10194354/96602574-298c9800-12c1-11eb-9839-cad0e6217d22.png)

## 2. Use Export to back up.

You can access the Data Export under the Server menu of the Workbench.

Select the "oagi" schema on the screen and all tables and proceed to Start Export.

![menu_import_export](https://user-images.githubusercontent.com/10194354/96602275-d7e40d80-12c0-11eb-9d88-18308a7baa4e.png)

![export](https://user-images.githubusercontent.com/10194354/96602270-d74b7700-12c0-11eb-9cd9-6b695d1ba19e.png)

## 3. Use Import to restore

When you want to restore backed up data, use the Data Import under the Server menu. Specify the dump files backed up earlier.

![import](https://user-images.githubusercontent.com/10194354/96602266-d581b380-12c0-11eb-93d0-d0804e91df00.png)


## 4. Backup/Restore using mysqldump command

Users in the Linux family can use `mysqldump` command to back up their data.

`mysqldump` can be installed [here](https://dev.mysql.com/doc/refman/5.7/en/linux-installation.html).

### Export
> mysqldump --column-statistics=0 -h0.0.0.0 -uoagi -poagi oagi > score_dump.sql

### Import
> mysqldump -h0.0.0.0 -uoagi -poagi oagi < score_dump.sql
