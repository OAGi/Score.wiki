This page describes how to back up the connectCenter (Score) database and restore it from a backup, for example before upgrading connectCenter. If you are already familiar with dumping a database, you can skip it.

The connectCenter database is a **MariaDB** database named `oagi`. Any SQL client that works with MariaDB can be used, and it makes no difference whether the database runs directly on a host or in a Docker container. Two ways are shown:

| Method | Use it when |
|---|---|
| [A graphical SQL client](#a-using-a-graphical-sql-client-mysql-workbench-as-an-example) (MySQL Workbench is used as the example) | You prefer a GUI. Other clients, such as DBeaver or HeidiSQL, have equivalent export and import functions. |
| [The command line](#b-using-the-command-line) (`mariadb-dump` / `mariadb`) | You work on a server, script your backups, or run the database in a container. |

> **Before you back up:** make sure nobody is using connectCenter while the dump is being made, so that no data changes in the middle of the backup. If you cannot stop connectCenter, use the single-transaction option (`--single-transaction` on the command line, or *Create Dump in a Single Transaction* in MySQL Workbench). It takes the dump from one consistent snapshot, so changes made by others while the dump is running are not mixed in. All connectCenter tables use InnoDB, which supports this.
>
> **Include triggers and routines in the backup.** The command-line examples below do this explicitly. In a GUI client, make sure the corresponding options (for example *Dump Stored Procedures and Functions* and *Dump Triggers*) are enabled and that *Skip Triggers* is **not** selected.

# A. Using a graphical SQL client (MySQL Workbench as an example)

## 1. Connect to Score database

Connect to the database server where connectCenter's database is installed. The default connection values are:

| Setting | Default |
|---|---|
| Host | `127.0.0.1` |
| Port | `3306` |
| User | `oagi` |
| Password | The password set for your installation. Ask your connectCenter administrator if you do not know it. |
| Default Schema | `oagi` |

If you run connectCenter's `docker-compose.yml` as provided, the database is published on a different host port (for example `3307`) to avoid clashing with a database already installed on the host. Check the `ports` entry of the `db` service.

![host](https://user-images.githubusercontent.com/10194354/96602574-298c9800-12c1-11eb-9839-cad0e6217d22.png)

## 2. Export (back up)

In MySQL Workbench:

1. Go to **Server > Data Export**.
2. Select the `oagi` schema and check all of its tables.
3. Choose **Export to Self-Contained File**. The path in the text field is where the dump will be written.
4. Make sure triggers and routines are included (see the note above).
5. Click **Start Export**.
6. When it finishes, find the dump file at the path you specified.

![menu_import_export](https://user-images.githubusercontent.com/10194354/96602275-d7e40d80-12c0-11eb-9d88-18308a7baa4e.png)

![export](https://user-images.githubusercontent.com/10194354/96602270-d74b7700-12c0-11eb-9cd9-6b695d1ba19e.png)

## 3. Import (restore)

In MySQL Workbench:

1. Go to **Server > Data Import**.
2. Choose **Import from Self-Contained File** and select the dump file you exported.
3. Select the `oagi` schema as the target.
4. Click **Start Import**.

![import](https://user-images.githubusercontent.com/10194354/96602266-d581b380-12c0-11eb-93d0-d0804e91df00.png)

# B. Using the command line

MariaDB provides `mariadb-dump` (back up) and `mariadb` (restore). In older MariaDB versions, and in MySQL client packages, the same programs are called `mysqldump` and `mysql`; the options below are the same.

| Option | Meaning | Default |
|---|---|---|
| `-h` | Hostname | `127.0.0.1` |
| `-P` | Port | `3306` |
| `-u` | User | `oagi` |
| `-p` | Ask for the password. Type it when prompted rather than on the command line, so it does not stay in your shell history. | (the password set for your installation) |
| last argument | Database name | `oagi` |

## 1. Export (back up)

```bash
mariadb-dump -h127.0.0.1 -P3306 -uoagi -p \
  --single-transaction --routines --triggers \
  oagi > score_dump.sql
```

## 2. Import (restore)

Restoring uses the **`mariadb`** client (not `mariadb-dump`) and reads the dump file as input. The target database `oagi` must already exist.

```bash
mariadb -h127.0.0.1 -P3306 -uoagi -p oagi < score_dump.sql
```

## If the database runs in a Docker container

Run the same commands inside the container, so no port or client installation on the host is needed. With connectCenter's `docker-compose.yml`, the database service is named `db`.

```bash
# Type the password once (nothing is echoed); it is passed to the container, not written on the command line
read -rs MYSQL_PWD && export MYSQL_PWD

# Back up
docker compose exec -T -e MYSQL_PWD db \
  mariadb-dump -uoagi --single-transaction --routines --triggers oagi > score_dump.sql

# Restore
docker compose exec -T -e MYSQL_PWD db mariadb -uoagi oagi < score_dump.sql
```

The `-T` option turns off the pseudo-terminal. It is needed because the dump is redirected to or from a file.

## Troubleshooting

- **`Unknown table 'COLUMN_STATISTICS' in information_schema`**: this happens when a MySQL 8 `mysqldump` (including the one bundled with MySQL Workbench) is used against MariaDB. Add `--column-statistics=0` to the command.
- **`mariadb-dump` or `mariadb`: command not found**: your installation is probably older, or only the MySQL client is installed. Use `mysqldump` and `mysql` instead; the options are the same.

For more details, see the [MariaDB documentation for `mariadb-dump`](https://mariadb.com/kb/en/mariadb-dump/).
