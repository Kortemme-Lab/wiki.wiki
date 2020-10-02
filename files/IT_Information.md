---
title: IT Information
permalink: /IT_Information/
---

Network storage
---------------

Our data storage server is

|                               |                           |                             |                           |
|-------------------------------|---------------------------|-----------------------------|---------------------------|
| <b> Location </b>             | <b> Backup frequency </b> | <b> Backup destination </b> | <b> Backup method </b>    |
| /kortemmelab/home/\[user\]    |                           |
| /kortemmelab/data/\[user\]    |                           |
| /kortemmelab/archive/\[user\] | nightly                   | zin                         | nightly cron job on ganon |

Backups occur every night and data should be recoverable for up to a month.

PDB
---

The PDB is rsynced onto ganon nightly and is available at: /kortemmelab/shared/mirror/pdb.