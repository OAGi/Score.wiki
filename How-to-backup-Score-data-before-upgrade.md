We recommend that you back up your current data before upgrading your Score.

Backs up data using [Workbench](https://www.mysql.com/products/workbench/) software based on Mysql, which is currently in use by the Score by default.
Workbench is available on Windows and Mac, and on Linux you can back it up using the [mysqldump](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) command.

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

## 2. Export

You can access the Export/Import screen through the menu of the Workbench.

Select the "oagi" schema on the screen and all tables and proceed to Start Export.

![menu_import_export](https://user-images.githubusercontent.com/10194354/96602275-d7e40d80-12c0-11eb-9d88-18308a7baa4e.png)

![export](https://user-images.githubusercontent.com/10194354/96602270-d74b7700-12c0-11eb-9cd9-6b695d1ba19e.png)

## 3. Import

When you want to recall backed up data, enter the Import screen and import the dump files created in the Export step.

![import](https://user-images.githubusercontent.com/10194354/96602266-d581b380-12c0-11eb-93d0-d0804e91df00.png)


## 4. mysqldump command

Users in the Linux family can use `mysqldump` command to back up their data.

`mysqldump` can be installed [here](https://dev.mysql.com/doc/refman/5.7/en/linux-installation.html).

### Export
> mysqldump --column-statistics=0 -h0.0.0.0 -uoagi -poagi oagi > score_dump.sql

### Import
> mysqldump -h0.0.0.0 -uoagi -poagi oagi < score_dump.sql
