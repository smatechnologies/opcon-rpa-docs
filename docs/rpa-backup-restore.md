---
sidebar_label: 'Back Up and Restore the Database'
title: Back up and restore the OpCon RPA database
description: "How to back up the RPA Agent's local database before an update, how to restore it, and how to use a backup to return to an earlier version of OpCon RPA."
tags:
  - Procedural
  - System Administrator
  - RPA
hide_title: true
---

# Back Up and Restore the Database

## What is it?

The RPA Agent keeps everything it owns in one folder: `C:\Program Files\RPAAgent\DataCache`. That folder holds the local database, `SQLiteStorage.db`, which contains your tasks and all their versions, your drafts, your user variables, and your encrypted Windows credentials.

Backing it up is a matter of stopping the service and copying the folder. It takes a minute, and it is the only way back from an update.

:::danger Back up before you update, not after
The database records which Agent version last wrote to it, and the Agent stamps that record every time it starts. Once 1.2.0 has started even once, the database is marked as 1.2.0 and an earlier Agent will refuse to open it.

The mark is the Agent's full four-part version, build number included, and the comparison is on the whole of it. Going back to an earlier build of the same release is blocked for the same reason as going back to 1.1.0.

A backup taken **before** the update is therefore the only route back to an earlier version. There is no way to convert the database afterwards.
:::

## Back up the database

You need local administrator rights on the RPA host. Starting in 1.3.2, only SYSTEM and Administrators can read the `DataCache` folder, plus the service account on a Background only Agent, so the steps use an elevated PowerShell window instead of File Explorer.

To back up the database, complete the following steps:

1. Press the Windows key and enter `PowerShell`.
2. Right-click **Windows PowerShell** and select **Run as administrator**.
3. Stop the RPA Agent service:

    ```powershell
    Stop-Service RPA.Agent
    ```

4. Copy the folder into an existing backup folder that only administrators can read, such as `D:\RPABackup`. Give the copy a new name with the version you are backing up from, the Agent mode, and the date. The name must not exist yet: if it does, PowerShell puts the copy inside the existing one.

    ```powershell
    Copy-Item "C:\Program Files\RPAAgent\DataCache" "D:\RPABackup\DataCache_1.3.1_Full_2027-01-15" -Recurse
    ```

5. Start the RPA Agent service again:

    ```powershell
    Start-Service RPA.Agent
    ```

6. Move the copy off the RPA host: to a network share, a backup volume, or wherever your organization keeps recovery material. The copy does not keep the folder's restricted permissions, so choose a location that only administrators can read there too.

The backup is a complete copy of the `DataCache` folder.

:::note Take the whole folder, not just the database file
While the database is in use, SQLite keeps working files beside it — `SQLiteStorage.db-wal` and `SQLiteStorage.db-shm`, or `SQLiteStorage.db-journal`, depending on the mode the database is in. Either way they are part of the database rather than scratch files, and a `-wal` file can hold completed changes that are not in `SQLiteStorage.db` yet — so copying the database on its own can silently leave recent work behind. Stop the RPA Agent service first: a clean shutdown folds those files into the database and removes them. Then copy the entire `DataCache` folder, and if any `SQLiteStorage.db-*` files are still present, include them.

Stopping the service first is what makes the copy consistent. The Agent can be running when you take the backup, but then you are copying a database that is being written to.
:::

:::tip Name the backup after the version it came from
The Agent refuses to open a database written by a newer version than itself, so a backup is only useful for the version it was taken from. Putting the version in the name, such as `DataCache_1.3.1_Full_2027-01-15`, is what makes that obvious a year later.
:::

:::caution A backup opens only on the machine it came from
The key that encrypts your credentials is stored in the database and can be opened only on the machine that created it. Reinstalling Windows counts as a different machine, so [export your tasks](./import-export-tasks-opcon-rpa.md) as well if you plan to rebuild the machine. Starting in 1.3.2, the key can also be opened only in the Agent mode the backup was taken in. A backup taken in 1.3.1 or earlier restores in either mode. After you [change an Agent's mode](./rpa-background-only-mode.md#switch-modes), take a new backup.
:::

The Agent's own settings live outside this folder, in `C:\Program Files\RPAAgent\appsettings.json`. Copy that file alongside the backup if you want to capture the Agent's configuration as well as its data.

## Restore the database

Restoring replaces the current database with the one in your backup. Everything created since the backup was taken is lost, including tasks, task versions, and credentials.

To restore the database, complete the following steps:

1. Open PowerShell as an administrator, and stop the RPA Agent service, as in steps 1 to 3 above. This is not optional for a restore: replacing the database under a running Agent corrupts it.
2. Rename the existing folder. This is your way back if the restore turns out to be wrong.

    ```powershell
    Rename-Item "C:\Program Files\RPAAgent\DataCache" DataCache.old
    ```

3. Confirm the folder is no longer there. The following command returns `False`:

    ```powershell
    Test-Path "C:\Program Files\RPAAgent\DataCache"
    ```

    If it returns `True`, the rename failed. Do not continue: a copy made now goes inside the old folder and restores nothing. Wait a few seconds and repeat step 2. If a `DataCache.old` from an earlier restore is in the way, rename or delete it first.

4. Copy your backup into its place. If your backup is a zip file, extract it into `C:\Program Files\RPAAgent` instead, so that a new **DataCache** folder is created.

    ```powershell
    Copy-Item "D:\RPABackup\DataCache_1.3.1_Full_2027-01-15" "C:\Program Files\RPAAgent\DataCache" -Recurse
    ```

5. Confirm the restored folder contains `SQLiteStorage.db`:

    ```powershell
    Get-ChildItem "C:\Program Files\RPAAgent\DataCache"
    ```

6. Run the installer for the installed version and select **Repair**. The restored folder does not have the permissions the installer sets, and Repair sets them again. If you gave another account its own permission on the folder, add it again.
7. If the RPA Agent service is not running, start it.
8. Open the RPA Tray Client and confirm your tasks are listed as expected.

The Agent runs with the tasks and credentials from the backup.

Once you are satisfied with the restore, delete `DataCache.old`.

:::caution Do not merge a backup into the existing folder
Restore the backup into a clean folder rather than overwriting the files in place. The folder you are replacing can hold `SQLiteStorage.db-wal`, `SQLiteStorage.db-shm`, or `SQLiteStorage.db-journal` files left behind by the Agent you are moving away from, and any of those paired with a database they do not belong to produces a state that neither Agent wrote.
:::

## Return to an earlier version

Use this when you have updated and need to go back to the version you updated from. It only works if you took a backup before the update.

To return to an earlier version, complete the following steps:

1. Confirm you have a backup taken **before** the update. Without one, stop here — an earlier Agent cannot open the newer database.
2. Stop the RPA Agent service and close the RPA Tray Client.
3. Note every setting you have changed in `C:\Program Files\RPAAgent\appsettings.json`, such as the **Https Url**. The uninstall removes the file.
4. Press the Windows key, enter `appwiz.cpl`, and press the **Enter** key.
5. Select the entry named **RPA Agent** followed by the installed version number — for example **RPA Agent 1.2.0.123** — and select **Uninstall**.
6. Restore your pre-update backup, following [Restore the database](#restore-the-database) steps 2 to 5, in PowerShell opened as an administrator. The uninstall leaves the `DataCache` folder in place, so the newer database is still there to replace.
7. Run the installer for the earlier version and complete the installation.
8. Apply the settings you noted in step 3 to the new `appsettings.json`, one setting at a time, and restart the RPA Agent service.
9. Start the RPA Agent service if it is not running, then confirm your tasks are listed in the Tray Client.

:::caution Credentials added on 1.2.0 do not come back to 1.1.0
Credentials encrypted by 1.2.0 cannot be decrypted by 1.1.0. Your restored backup contains the credentials as they were before the update, so any credential added or changed while you were on 1.2.0 must be entered again.
:::

:::danger Going back further than 1.1.0 is unguarded
The version check exists only in 1.1.0 and later. An Agent older than 1.1.0 does not look at the marker at all, so it will open a database it does not understand instead of refusing. Restore a backup taken from that older version rather than pointing it at a newer database.
:::

## Troubleshooting

| Symptom | Cause | What to do |
|---|---|---|
| Windows reports that a file is in use when you copy the folder | The service has not finished releasing the database | Confirm **RPA Agent** shows as stopped in Windows Services, wait a few seconds, and try again. The database stays locked briefly after the service stops |
| Windows denies access to the `DataCache` folder | Starting in 1.3.2, only SYSTEM and Administrators can read it, plus the service account on a Background only Agent | Run PowerShell as an administrator |
| A file is still locked after about 30 seconds | Something other than the service holds it — a half-stopped Agent process, or a database tool left open | Close any database tool, then check Task Manager for a lingering `RPA.Agent` process |
| The Agent will not start after a downgrade, reporting that the database was written by a newer version | The database is still the 1.2.0 one. The message reads `Database was written by a newer agent version (...); this agent is (...). Downgrade is not supported. Restore a pre-upgrade backup, or upgrade back to the latest agent version.` | Restore a backup taken before the update, or reinstall the newer Agent |
| The Agent will not start after a restore | The restored folder is incomplete, or the service was running during the restore | Restore again from the backup into a clean **DataCache** folder with the service stopped |
| The Agent will not start after a restore, and its log says the encryption key was wrapped for another account or on another machine | The backup was taken in the other Agent mode, or on another machine | See [The Agent does not start because it cannot open its encryption key](./troubleshooting-opcon-rpa.md#agent-does-not-start-encryption-key) |
| Tasks are missing after a restore | The backup predates them | Those tasks were created after the backup was taken and are not recoverable from it |

## FAQs

**Do I have to stop the service to take a backup?**
Not strictly, but you should. Stopping the service stops writes to the database, which is what makes the copy consistent. A backup taken while the Agent is running may capture a database mid-write.

**Can I back up just the database file?**
No. Take the whole `DataCache` folder — any `SQLiteStorage.db-wal`, `SQLiteStorage.db-shm`, or `SQLiteStorage.db-journal` file belongs with the database it came from, and a `-wal` file can hold completed changes the database itself does not have yet.

**How often should I back up?**
Before every update, without exception. Beyond that, as often as losing your tasks and credentials would hurt.

**Where should I keep the backup?**
Anywhere off the RPA host that only administrators can read. A backup sitting on the machine you are about to rebuild is not a backup.

**Why does the backup's name need a version number?**
Because a backup can only be restored into the version that wrote it, or a newer one. The Agent refuses to open a database written by a newer version than itself, so knowing which version a backup came from is what makes it usable.

**Can I restore a backup onto a different machine, or after reinstalling Windows?**
No. The Agent cannot open the encryption key there and does not start. To move tasks, see [Importing and Exporting Tasks](./import-export-tasks-opcon-rpa.md).

**Can I restore a 1.1.0 backup onto 1.2.0?**
Yes. Restoring an older database into a newer Agent is supported — the Agent migrates it at startup and re-stamps the version. It is the other direction that is blocked.

**I updated to 1.2.0 without taking a backup and need to go back.**
That is not possible. The database is stamped as 1.2.0 and 1.1.0 will refuse to open it, and there is no conversion. You would have to start from an empty database and rebuild your tasks.

**Does the backup include the Agent's settings?**
No. Settings live in `appsettings.json` in the install folder, not in `DataCache`. Copy that file too if you want them.

**Does uninstalling the Agent delete my database?**
No. The uninstall leaves the `DataCache` folder in place, which is why a downgrade has to replace it explicitly.

## Related topics

- [Update - OpCon RPA Agent and ACS plugin](./update-opcon-rpa.md)
- [Installation - OpCon RPA Agent and Netcom Relay](./installation-opcon-rpa.md)
- [Importing and Exporting Tasks](./import-export-tasks-opcon-rpa.md)
- [Robot Task](./robot-task-rpa.md)

## Glossary

| Term | Definition |
|------|-----------|
| DataCache | The folder under the Agent's install directory holding the local database — tasks, task versions, drafts, user variables, and encrypted credentials. |
| Version marker | The record inside the database of which Agent version last wrote to it. The Agent stamps it at startup and refuses to open a database stamped by a newer version. |
| RPA Agent service | The Windows service that owns the database. Service name `RPA.Agent`, displayed as **RPA Agent** in Windows Services. |
