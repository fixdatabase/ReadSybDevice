# ReadSybDevice

**English** · [简体中文](README.zh-CN.md) · [Product page](https://www.fixdatabase.com/product/12) · [Get the software](mailto:fixdatabase@163.com?subject=ReadSybDevice)

**Sybase ASE data recovery**

ReadSybDevice examines Sybase ASE device files offline when a database cannot come online. It extracts readable records and definitions for views, stored procedures and triggers.

**Versions listed by FixDatabase**　Sybase ASE 10.0.x, 11.0.x, 11.5.x, 11.9.x, 12.0.x, 12.5.x, 15.0.x, 15.5.x, 15.7.x, 16.0.x, 16.1.x

## Choose a recovery path

Preserve the originals and work on copies. Identify the tables and time range you need before extracting rows.

| Situation | What to check |
| --- | --- |
| Data devices | Identify the affected database and tables, then inspect column definitions and readable rows on copies of the devices. |
| Only log devices survive | Locate retained transactions for priority tables. The available history depends on which log records remain. |
| A volume cannot be mounted | Inspect a disk image for ASE fragments and determine whether device files can be reconstructed. |

## Map database devices before extraction

One ASE database may span several data and log devices. Inventory all of them before deciding what a single `.dat` file contains. When only some objects fail, inspect the relevant system tables such as `sysobjects` and their indexes. If a backup fails to load, check which pages remain readable.

In a separate ASE 15.7 SP103 case, a Linux ext4 partition would not mount. The team identified device fragments in a disk image, reconstructed the devices and recovered the medical records database the customer specified. The reported 500 GB describes the environment. The customer assessed the requested database separately.

## Inside the tool

![Table statistics help prioritize checks. Compare row counts with business reports.](public-ReadSybDevice-01-TableStats-Yuhan.jpg)

Table statistics help prioritize checks. Compare row counts with business reports.

![View definition from the same project. Check columns and referenced tables before testing queries.](public-ReadSybDevice-02-View-Yuhan.jpg)

View definition from the same project. Check columns and referenced tables before testing queries.

## Recovery cases

### [Why did two sets of ASE device files involve three business databases?](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-eking-goldtop.md)

Two file lists show 17 entries. Three databases could not come online. See how to cross-check recovered records using shipping notices and item numbers in GOLDTOP ERP.

### [How to investigate ASE errors 1142 and 1108 together](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-raid-1142-1108.md)

A RAID failure left a 36 GB health insurance interface database offline. Compare the OAM page error and the extent deallocation error, then check the object and index IDs.

### [ASE error 3401: What does the checkpoint message tell us?](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-3401-checkpoint-makop.md)

Three application databases could not come online. This case explains the checkpoint error and how to match each set of books to its database.

### [Are ASE device files of the same size copies of each other?](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-windows-his-raid.md)

A RAID failure left a hospital’s 60 GB HIS database offline. The case examines what the device file listing, application screen and outpatient query results can each verify.

### [How to read a master database recovery failure in the ASE startup log](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-aix-master-200gb.md)

After an unexpected power loss on AIX, a Sybase ASE 12.5.2 instance failed to start. The checkpoint error and exit message show where recovery of master stopped.

### [Does “online” in the ASE log mean the application database is ready?](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-aix-jxc-269gb.md)

After a disk array failure on AIX, the 269 GB JXC database could not come online. This case separates engine status, recovery actions and application access in the startup log.

### [Recovering a telecom operator’s damaged 1.2 TB Sybase ASE database for Xiaoxuntong](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-xiaoxuntong.md)

The production database and its compressed backup were both damaged. The restore stopped at 98%. Engineers verified the teacher table’s columns and indexes using a 32 GiB device file sample, then extracted student, parent and teacher records page by page from the damaged backup.

### Error 692 in Sybase ASE 12.5.0.3

On Windows, a 21.1 GB ASE 12.5.0.3 database could not come online after partial device damage. The server reported error 692. Engineers examined two data devices and two log devices, recovered rows and object definitions, and the customer reported that the application ran normally.

[Read the project details](https://www.fixdatabase.com/news/112)

## Can an affected device be recovered without a backup?

Inspect the readable pages on each remaining device. Missing or overwritten pages may leave gaps. The result from one incident cannot predict another.

## Software access and support

This repository contains product documentation. For software access or a recovery assessment, email [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=ReadSybDevice) with the database version, incident time, operating system, device inventory and ASE error number. Include only redacted error messages. Keep database files, credentials and customer data out of public issues.

---

[Recovery guides](https://github.com/fixdatabase/database-recovery-guide) · [Case studies](https://github.com/fixdatabase/database-recovery-cases)
