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

## Inside the tool

![Table statistics help prioritize checks. Compare row counts with business reports.](public-ReadSybDevice-01-TableStats-Yuhan.jpg)

Table statistics help prioritize checks. Compare row counts with business reports.

![View definition from the same project. Check columns and referenced tables before testing queries.](public-ReadSybDevice-02-View-Yuhan.jpg)

View definition from the same project. Check columns and referenced tables before testing queries.

## From a recovery project

On Windows, a 21.1 GB ASE 12.5.0.3 database could not come online after partial device damage. The server reported error 692. Engineers examined two data devices and two log devices, recovered rows and object definitions, and the customer reported that the application ran normally.

[Read the project details](https://www.fixdatabase.com/news/112)

## Can an affected device be recovered without a backup?

Inspect the readable pages on each remaining device. Missing or overwritten pages may leave gaps. The result from one incident cannot predict another.

## Software access and support

This repository contains product documentation. For software access or a recovery assessment, email [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=ReadSybDevice) with the database version, incident time, operating system, device inventory and ASE error number. Include only redacted error messages. Keep database files, credentials and customer data out of public issues.

---

Adapted from the ReadSybDevice product introduction by [FixDatabase](https://github.com/fixdatabase). · [Recovery guides](https://github.com/fixdatabase/database-recovery-guide) · [Case studies](https://github.com/fixdatabase/database-recovery-cases)
