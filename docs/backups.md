
# Backup System

The backup script is installed at:

    /usr/local/sbin/minecraft-backup

A repository copy is stored at:

    scripts/minecraft-backup

## Intended backup process

The script is designed to:

1. Stop the Minecraft service cleanly.
2. Create a compressed archive of the server files.
3. Verify that the archive can be read.
4. Restart the Minecraft service.
5. Remove backups older than the configured retention period.

## Run a backup

    sudo /usr/local/sbin/minecraft-backup

## List existing backups

    sudo ls -lh /opt/minecraft/backups

## Check whether an archive is readable

Replace `BACKUP_FILE.tar.gz` with the real filename:

    sudo tar -tzf /opt/minecraft/backups/BACKUP_FILE.tar.gz >/dev/null

## Restoration testing

A backup is not considered fully tested merely because the archive exists.

A proper test should:

1. Extract the archive into a temporary directory.
2. Confirm that a world `level.dat` file exists.
3. Confirm that the production server still starts.
4. Eventually test restoration using a separate test directory or VM.

Backup archives and world files are intentionally excluded from GitHub.
