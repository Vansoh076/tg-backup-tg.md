![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-5.png)
![alt text](image-6.png)
![alt text](image-7.png)

# TG Backup Bot

A lightweight Telegram-based backup and restore utility for Linux.

## Overview

This project provides a simple shell-based system to archive directories, upload the archive parts to a Telegram bot, and restore files later from the saved manifest.

The main components are:

- `manage.sh` — interactive menu for backup, restore, maintenance, and setup reset.
- `tgbackup.sh` — creates split ZIP archives and uploads them to Telegram.
- `tgrestore.sh` — downloads archived parts from Telegram and reconstructs the backup.
- `install.sh` — scaffolds the system and creates the required scripts.

## Backup Flow

1. Run `./manage.sh`.
2. Choose `1) Backup`.
3. Enter a new directory path or choose a previously backed-up path.
4. The script compresses the target directory into a split ZIP archive.
5. Each archive part is uploaded to Telegram via bot API.
6. Upload metadata is saved in `~/.tg_manifest` for future restore operations.

## Restore Flow

1. Run `./manage.sh`.
2. Choose `2) Restore`.
3. Pick a backed-up folder from the manifest list.
4. The script downloads each archive part from Telegram.
5. It combines the split ZIP files and extracts the original contents.
6. Restored data is placed in `~/Restored/<folder-name>`.

## Key Files

- `~/.tgconfig` — stores `TOKEN` and `CHAT_ID` for Telegram bot access.
- `~/.tg_manifest` — records uploaded archive metadata and file IDs.
- `~/.tg_paths` — remembers previous backup paths for quick reuse.
- `~/tmp` — temporary storage for archive parts during backup.

## Notes

- Backup archive parts are split at `49m` to stay under Telegram upload limits.
- Restore uses the manifest to locate and download the correct files.
- `manage.sh` can reset the configuration if you need to update bot credentials.

## Usage

```bash
./install.sh
./manage.sh
```

Then follow the interactive prompts to backup or restore your directories.
