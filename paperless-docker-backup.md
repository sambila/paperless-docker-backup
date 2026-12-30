# Paperless-ngx Docker Backup Scripts

Bash scripts to back up and restore a Paperless-ngx container running in Docker. The container has to be running and reachable via `docker exec` from the host.

## Scripts

| Script | Purpose |
| --- | --- |
| `paperless_smart_backup.sh` | Full backup on Fridays, incremental on other days, cleans up old backups |
| `paperless_smart_restore.sh` | Restores the latest backup or a backup from a given date |
| `paperless_backup.sh` | Full backup every time it runs |

## Smart backup

- Friday: full backup (database dump, originals, archive, thumbnails, configuration)
- Saturday to Thursday: files changed in the last 28 days, plus a fresh metadata export
- Each run also exports tags, correspondents, document types, storage paths, documents and users as JSON
- Cleanup removes full backups older than 28 days and incremental backups older than 35 days

The backup log is written to `/backup/paperless/backup.log`.

## What gets backed up

- Database dump (`manage.py dumpdata`)
- `documents/originals`, `documents/archive`, `documents/thumbnails`
- Paperless configuration
- JSON exports for tags, correspondents, document types, storage paths, document metadata and users

## Setup

Download the scripts:

```bash
wget https://raw.githubusercontent.com/sambila/paperless-docker-backup/main/paperless_smart_backup.sh
wget https://raw.githubusercontent.com/sambila/paperless-docker-backup/main/paperless_smart_restore.sh
wget https://raw.githubusercontent.com/sambila/paperless-docker-backup/main/paperless_backup.sh
chmod +x paperless_smart_backup.sh paperless_smart_restore.sh paperless_backup.sh
```

Then set the container name in every script:

```bash
CONTAINER_NAME="paperless-ngx"
```

For daily backups, add this to crontab:

```cron
0 2 * * * /path/to/paperless_smart_backup.sh
```

The simple full backup can be scheduled weekly instead:

```cron
0 2 * * 0 /path/to/paperless_backup.sh
```

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `CONTAINER_NAME` | `paperless-ngx` | Docker container name |
| `BASE_BACKUP_DIR` | `/backup/paperless` | Backup location |
| `INCREMENTAL_DAYS` | `28` | Files changed within this many days go into an incremental backup |

A network or NAS mount works as backup destination too:

```bash
BASE_BACKUP_DIR="/mnt/nas/paperless-backups"
```

## Backup layout

```
/backup/paperless/
├── backup.log
├── full_20250819_020000/
│   ├── database_dump.json
│   ├── originals_full.tar.gz
│   ├── archive_full.tar.gz
│   ├── thumbnails_full.tar.gz
│   ├── tags.json
│   └── ...
└── incremental_20250820_020000/
    ├── incremental_documents.json
    ├── originals_incremental.tar.gz
    ├── tags_current.json
    └── ...
```

`paperless_backup.sh` creates one directory `backup_YYYYMMDD_HHMMSS` per run with `backup.log`, `backup_info.txt`, `restore_instructions.txt`, the database dump, the tarballs and the JSON exports.

## Restore

```bash
# latest available backup
./paperless_smart_restore.sh latest

# newest full backup on or before this date, plus all newer incrementals
./paperless_smart_restore.sh 2025-08-15
```

The restore script:

1. finds the newest full backup on or before the requested date
2. finds all incremental backups after that full backup
3. dumps the current database and media to `/backup/paperless/pre_restore_<timestamp>` before touching anything
4. loads the full backup, then applies the incrementals in order
5. rebuilds the search index and prints document, tag and correspondent counts

Manual restore, if the script fails:

1. stop the container
2. restore the database dump and the file archives
3. apply incremental backups in chronological order
4. fix file permissions and rebuild the search index
5. start the container

## Notes

- The Friday full backup must run regularly; incrementals only cover files changed in the last 28 days
- The container must be running during backup and restore
- Test the restore on a copy before relying on it in production
- A full backup takes the space of the data plus roughly 20% for one round of incrementals
- With a docker-compose setup, `docker exec <container>` is still the right call as long as `CONTAINER_NAME` matches the compose container name

## Troubleshooting

- `Permission denied`: run the script as a user that may talk to the Docker socket
- `Incremental ... fehlgeschlagen`: check that a Friday full backup exists and disk space is left
- Restore fails: check that the full backup contains `database_dump.json` and all three tarballs
- Both scripts write logs to `/backup/paperless/backup.log` or to the restore output

## License

MIT. See `LICENSE`.
