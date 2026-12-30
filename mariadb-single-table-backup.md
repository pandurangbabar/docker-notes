# MariaDB Single Table Backup Using Docker

## 1. Backup Single Table

Use `mariadb-dump` to export a specific table from a MariaDB database running inside a Docker container.

### Command

```bash
docker exec magento-db-1 mariadb-dump \
    -u magento \
    -pmagento \
    --single-transaction \
    --quick \
    magento \
    core_config_data \
    > core_config_data_30dec.sql
```

### Command Explanation

| Option | Description |
|---|---|
| `docker exec` | Execute a command inside a running Docker container. |
| `magento-db-1` | MariaDB Docker container name. |
| `mariadb-dump` | Export database or table into an SQL file. |
| `-u magento` | Database username. |
| `-pmagento` | Database password. |
| `--single-transaction` | Take a consistent backup without locking InnoDB tables for the duration of the dump. |
| `--quick` | Retrieve records progressively to reduce memory usage. |
| `magento` | Database name. |
| `core_config_data` | Table name to export. |
| `>` | Redirect output to a file on the host machine. |

## 2. Backup Multiple Tables

You can also export multiple tables in a single command.

```bash
docker exec magento-db-1 mariadb-dump \
    -u magento \
    -pmagento \
    --single-transaction \
    --quick \
    magento \
    catalog_product_entity \
    catalog_product_entity_varchar \
    > product_tables_30dec.sql
```

## 3. Verify Backup

Check whether the backup file exists and its size.

```bash
ls -lh core_config_data_30dec.sql
```

Check the SQL file content.

```bash
head -n 20 core_config_data_30dec.sql
```

## 4. Important Notes

- Ensure the MariaDB Docker container is running.
- Replace `catalog_product_entity` with the required table name.
- Specify the database name before the table names.
- The backup file is saved on the Ubuntu host machine, not inside the Docker container.
- `--single-transaction` is recommended for InnoDB tables.
- Avoid committing database backups and passwords to GitHub.
