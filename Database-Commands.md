The following commands can be used to directly access the database you want to manipulate.

Note that there is an existing `tdb` command that can do all this for you.

### PostgreSQL

```bash
tdocker exec pgsqlXX psql -U postgres
```
```sql
CREATE DATABASE my_totara_db;
```

### MySQL 8
```bash
tdocker exec mysql8 mysql -u root -p"root"
```
```sql
CREATE DATABASE my_totara_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_cs;
```

### MySQL 5.7
```bash
tdocker exec mysql mysql -u root -p"root"
```
```sql
CREATE DATABASE my_totara_db DEFAULT CHARACTER SET utf8 COLLATE utf8_bin;
```

### MariaDB 10.6+
```bash
tdocker exec mariadb106 mysql -u root -p"root"
```
```sql
CREATE DATABASE my_totara_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_as_cs;
```

### MariaDB 10.5 and earlier
```bash
tdocker exec mariadbXXX mysql -u root -p"root"
```
```sql
CREATE DATABASE my_totara_db DEFAULT CHARACTER SET utf8 COLLATE utf8_bin;
```

### Microsoft SQL Server 2017
```bash
tdocker exec php-7.3 /opt/mssql-tools/bin/sqlcmd -S mssql -U SA -P "Totara.Mssql1"
```
```sql
CREATE DATABASE my_totara_db COLLATE Latin1_General_CS_AS ALTER DATABASE my_totara_db SET ANSI_NULLS ON ALTER DATABASE my_totara_db SET QUOTED_IDENTIFIER ON ALTER DATABASE my_totara_db SET READ_COMMITTED_SNAPSHOT ON;
GO
```
