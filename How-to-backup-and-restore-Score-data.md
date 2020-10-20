The following instructions describe how to create Score backups to keep data for purposes such as preparing Score upgrade. If you are familiar with making a dump from database schemas, you can skip this. 

Although there are a lot of SQL client programs supported MySQL database, we recommend to use [MySQL Workbench](https://www.mysql.com/products/workbench/), a visual SQL development software powered by MySQL development team and it is available on Windows, Linux, and Mac OS X environments. Instead of using MySQL workbench, you can use [mysqldump](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html) command in MySQL client programs. The next sections illustrate steps to create backup data in both ways.

# Using MySQL Workbench

## 1. Connect to Score database

Connect to mysql on the host where Score database is installed.

> Host: "127.0.0.1" (default)
>
> User: "oagi" (default)
>
> Password: "oagi" (default)
>
> Default Schema: "oagi"

![host](https://user-images.githubusercontent.com/10194354/96602574-298c9800-12c1-11eb-9839-cad0e6217d22.png)

## 2. Use `Data Export` to back up.

- Go to *Server > Data Export* menu.
- Select the `oagi` schema for the target database schema and check all checkboxes for tables.
- Choose `Export to Self-Contained File` option in export options. The path in the input text field will use to write data.
- If you do not want to stop Score services, check `Create Dump in a Single Transaction` option. *We strongly recommend to not use this option. Instead, make sure that no one can use Score services during making a dump file.*
- Click `Start Export` button to proceed.
- After the process is finished, you can find the dump file at a path specified on `Self-Contained File` export options.

![menu_import_export](https://user-images.githubusercontent.com/10194354/96602275-d7e40d80-12c0-11eb-9d88-18308a7baa4e.png)

![export](https://user-images.githubusercontent.com/10194354/96602270-d74b7700-12c0-11eb-9cd9-6b695d1ba19e.png)

## 3. Use `Data Import` to restore

- Go to *Server > Data Import* menu.
- Choose `Import from Self-Contained File` import option and select the dump file you exported before.
- Select `oagi` schema for the target database schema.
- Click `Start Import` button.

![import](https://user-images.githubusercontent.com/10194354/96602266-d581b380-12c0-11eb-93d0-d0804e91df00.png)


# Using mysqldump command

Alternatively, you can use `mysqldump` command to make a dump file. Please see [the MySQL installation instruction](https://dev.mysql.com/doc/refman/8.0/en/installing.html) to obtain this. You also can find details at [the mysqldump reference manual page](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html).

The general syntax of mysqldump command is in the following,
> shell> mysqldump [options] db_name

- Options
   - -h: Hostname, "127.0.0.1" (default)
   - -u: Username, "oagi" (default)
   - -p: Password, "oagi" (default)
   - db_name: Database name, "oagi" (default)

## 1. Export
> mysqldump -h127.0.0.1 -uoagi -poagi oagi > score_dump.sql

## 2. Import
> mysqldump -h127.0.0.1 -uoagi -poagi oagi < score_dump.sql
