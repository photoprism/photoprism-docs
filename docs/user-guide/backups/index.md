# Creating Backups

At a minimum, a backup of PhotoPrism should include the files in [your *originals* folder](../../getting-started/docker-compose.md#photoprismoriginals) and a copy of the index database. We also recommend backing up [the *storage* folder](../../getting-started/docker-compose.md#photoprismstorage) so you do not need to recreate thumbnail or sidecar files and your backup includes the complete configuration.

!!! tldr ""
    The easiest way to create a full backup is to first run the backup command to generate a database dump as shown below.
    Then back up your *originals* and *storage* folders using any standard file backup utility.

## Scheduled Backups

The default configuration creates daily database backups. It keeps the 7 newest SQL dumps, the newest dump of each of the last 7 days with backups, and all dumps of the most recent day. Dumps of earlier days are compressed to `.sql.gz` files. You can change the schedule, enabled backup types, and retention limits in the [backup configuration](../../getting-started/config-options.md#backup).

If you create several backups per day, `PHOTOPRISM_BACKUP_RETAIN` applies to all of them, including those you create manually without specifying a filename. For example, with a value of `14` and two backups per day, both backups of the last 7 days are kept, as well as the newest backup of each of the 7 days before that. Days without backups do not count.

Older SQL dumps are only removed when a new one is created. If database backups are disabled or `PHOTOPRISM_BACKUP_RETAIN` is set to a negative value, all existing dumps are kept. Data you delete remains in older dumps until they are removed.

If free disk space falls below the [threshold you have configured](../library/originals.md#free-storage-threshold) with `PHOTOPRISM_STORAGE_FREE`, scheduled backups are skipped and the backup command reports an error. A storage limit set with `PHOTOPRISM_FILES_QUOTA` does not affect backups.

We recommend creating a full backup of all files, including your configuration and index database, before starting a [server migration](#mariadb-server-migration) or making any other major changes.

## Backup Command

If you are using Docker Compose, you can run the following command [in a terminal](../../getting-started/docker-compose.md#command-line-interface) to manually create a new MariaDB or SQLite database backup:

```
docker compose exec photoprism photoprism backup -i -f
```

By default, a backup is created in a driver-specific subdirectory such as `storage/backup/mysql/[YYYY-MM-DD_hhmmss].sql` or `storage/backup/sqlite3/[YYYY-MM-DD_hhmmss].sql`. Omit `-f` if you do not want to overwrite an existing file with the same name. You can change the backup base folder with [`PHOTOPRISM_BACKUP_PATH`](../../getting-started/config-options.md#backup).

If you are using Podman on a Red Hat-compatible Linux distribution, replace `docker compose` with `podman-compose`.

Our [Advanced Backup Guide](../../getting-started/advanced/backups.md#sqlite-backups) shows additional ways to create SQLite dumps.

To use another folder for a single backup, specify it with `--database-path`. It is created if it does not exist, and the command fails if it is not writable.

### Custom file names

You can specify a custom filename as an argument to store the dump in a file of your choice. Use `-f` if you want to overwrite an existing file:

```
docker compose exec photoprism photoprism backup -i my_custom_dump.sql
```

If you pass only a filename, it is created in the current working directory inside the container, typically `/photoprism/`. For example, to store the file in the default backup directory:

```
docker compose exec photoprism photoprism backup -i /photoprism/storage/backup/mysql/my_custom_dump.sql
```

You can also use `-` as the filename to write the SQL dump to [stdout](../../getting-started/advanced/backups.md).

!!! tldr ""
    Note that our examples use the new `docker compose` command by default. If your server does not yet support it, you can still use `docker-compose` or alternatively `podman-compose` on Red Hat-compatible distributions.

## Important Directories

### Originals

The [*originals* folder](../../getting-started/docker-compose.md#photoprismoriginals) contains your original photo and video files. You can back it up and restore it using any standard file backup program if you have not already set this up.

[Learn more ›](folders.md#originals)

### Storage

SQLite, config, cache, backup, thumbnail, and sidecar files are saved in [the *storage* folder](../../getting-started/docker-compose.md#photoprismstorage). As with the *originals* folder, the exact path on your computer [depends on your configuration](../../getting-started/config-options.md#storage).

We recommend backing up this folder as well so you do not need to recreate thumbnails and have a complete copy of your configuration. As with the *originals* folder, you can use any standard file backup utility for this.

[Learn more ›](folders.md#storage)

### Database

If you are [using MariaDB](../../getting-started/troubleshooting/mariadb.md) or [another dedicated database server](../../getting-started/faq.md#should-i-use-sqlite-mariadb-or-mysql) instead of [SQLite](../../getting-started/troubleshooting/sqlite.md), they will store their data in a separate *database* folder whose location depends on your configuration, e.g. in the `mariadb` service section of [your `compose.yaml` file](../../getting-started/docker-compose.md#database).

## MariaDB Server Migration

For detailed information on how to move your [MariaDB database](#database) to another server or virtual machine, please see the [Server Migration](../../getting-started/troubleshooting/mariadb.md#server-migration) section of our [MariaDB Troubleshooting Guide](../../getting-started/troubleshooting/mariadb.md).

[Learn more ›](../../getting-started/troubleshooting/mariadb.md#server-migration)
