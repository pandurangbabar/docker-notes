# MariaDB Database Backup Using Docker

## 1. Backup Database

Use the following command to take a backup of the Magento database running inside a Docker container.

### Command

```bash
docker exec hurst2-db-1 mariadb-dump \
    -u magento \
    -pmagento \
    --single-transaction \
    --quick \
    --routines \
    --triggers \
    magento \
    > /media/pandurang/Skilfulcode/Work/Clients/ShawnRobertson/hurst2/db/local/local_db_30dec.sql
```

### Command Explanation

| Option | Description |
|---|---|
| `docker exec` | Execute a command inside a running Docker container. |
| `hurst2-db-1` | MariaDB Docker container name. |
| `mariadb-dump` | Export the database into an SQL file. |
| `-u magento` | Database username. |
| `-pmagento` | Database password. |
| `--single-transaction` | Take a consistent backup without locking InnoDB tables for the duration of the dump. |
| `--quick` | Retrieve records progressively to reduce memory usage. |
| `--routines` | Include stored procedures and functions. |
| `--triggers` | Include database triggers. |
| `magento` | Database name. |
| `>` | Redirect the dump output to a file on the host machine. |

## 2. Backup File Location

The backup file is saved on the Ubuntu host machine, not inside the Docker container.

```text
/media/pandurang/Skilfulcode/Work/Clients/ShawnRobertson/hurst2/db/local/local_db_30dec.sql
```

## 3. Verify Database Backup

Check whether the backup file exists:

```bash
ls -lh /media/pandurang/Skilfulcode/Work/Clients/ShawnRobertson/hurst2/db/local/local_db_30dec.sql
```

Check the beginning of the SQL file:

```bash
head -n 20 /media/pandurang/Skilfulcode/Work/Clients/ShawnRobertson/hurst2/db/local/local_db_30dec.sql
```

## 4. Important Notes

- Ensure the MariaDB Docker container is running before executing the backup command.
- Ensure the destination directory exists.
- Use `--single-transaction` for InnoDB database tables.
- Check the command exit status to ensure the backup completed successfully.
- Avoid committing database backup files or database passwords to GitHub.
- Store production database backups in a secure location.
