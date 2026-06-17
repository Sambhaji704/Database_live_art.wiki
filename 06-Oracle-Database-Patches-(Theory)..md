## What Is patching ?
An Oracle Patch is a software update released by [Oracle Corporation](https://www.oracle.com/?utm_source=chatgpt.com) to fix bugs, improve security, and enhance database stability and performance.

## Why Apply Patches? 
* Fix known software bugs.
* Resolve security vulnerabilities.
* Improve database performance and reliability.
* Add support for new operating systems or hardware.
* Prevent future issues.

## Common Oracle Patch Types -
Oracle releases different types of patches to address bugs, security issues, and product improvements.

## 1. RU (Release Update) -
 ****Quarterly patch bundle containing security fixes, bug fixes, and functional improvements. Recommended for Oracle 19c and later.****

## 2. RUR (Release Update Revision) -
****Additional fixes for a specific RU without introducing all fixes from newer RUs. Available for some releases.****

## 3. One-Off Patch -
****A patch created to fix a specific bug affecting a particular customer or environment.****

## 4. OJVM Patch -
****Updates the Oracle Java Virtual Machine components inside the database. Usually applied with the RU.**** 

## 5. Combo Patch -
****Combines multiple patches (for example, Database RU and OJVM RU) into a single installation package.****

## 6. Interim Patch -
****Temporary patch provided before the fix is included in a future RU. Often synonymous with a one-off patch.****

## 7. PSU (Patch Set Update) -
****Older quarterly patch type (11g/12c) focused mainly on security and high-priority bug fixes. Replaced by RUs in newer releases.****

## 8. Datapatch -
****Datapatch is an Oracle utility that applies the SQL portion of a patch to the database after the binary patch has been installed with OPatch.****
****OPatch updates Oracle Home binaries, while Datapatch updates the database dictionary and SQL objects. Both steps are required for a patch to be fully applied.****

## OPatch Pre-Conflict Check -
****A Pre-Conflict Check is performed before applying a patch to determine whether the new patch conflicts with patches already installed in the Oracle Home.****
### Why Run a Pre-Conflict Check?
* Detect patch conflicts before patching.
* Prevent patch application failures.
* Identify patches that need to be rolled back.
* Verify patch compatibility with the current Oracle Home.

## Readme HTML -
****README.html is the most important document included with every Oracle patch. It contains the official instructions and requirements for applying that specific patch.****

### Why Read README.html?
* Patch description and purpose
* Supported Oracle versions
* Prerequisites and required OPatch version
* Conflicts and known issues
* Installation steps
* Datapatch requirements
* Post-installation tasks
* Rollback procedures

## Prerequisites for Oracle Patching -
  ****Prerequisites are the checks and requirements that must be completed before applying an Oracle patch to ensure a successful installation.****

****Prerequisites are the mandatory checks and preparations performed before applying an Oracle patch, such as verifying OPatch version, checking conflicts, ensuring sufficient disk space, reviewing the README, and taking backups.****

## Bug -
****Oracle Bug = A flaw in Oracle software code that causes incorrect behavior and is usually fixed by a patch.****

A bug is a defect or error in Oracle software that causes the database, listener, ASM, or other Oracle components to behave incorrectly, produce errors, crash, or perform unexpectedly.

### Oracle Bugs -
* Database instance unexpectedly crashes.
* Incorrect query results are returned.
* High CPU or memory usage due to a software defect.
* ORA errors occur even though the configuration is correct.
* Data Guard, ASM, or RAC components fail unexpectedly.

## OPatch Utility Tool -
****OPatch is an Oracle-supplied utility used to apply, roll back, and manage patches in the Oracle Home.****

****It updates the Oracle software binaries without requiring a full software reinstallation.****

### Main Functions of OPatch -

* Apply patches
* Roll back patches
* Check patch conflicts
* View installed patches
* Verify Oracle Home inventory

****OPatch is Oracle's utility tool used to apply, roll back, and manage software patches in the Oracle Home.****

## Oracle RAC (Real Application Clusters)-
****Oracle RAC (Real Application Clusters) is an Oracle database architecture that allows multiple servers (nodes) to access the same database stored on shared storage simultaneously.****

****Oracle RAC enables multiple database instances running on different servers to work together as a single database for high availability and scalability.****

<img width="1565" height="762" alt="Screenshot 2026-06-17 184953" src="https://github.com/user-attachments/assets/9c5cb53a-f4a7-44ae-9d8d-a483a262516c" />




