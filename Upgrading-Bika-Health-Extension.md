You are here: [Home](https://github.com/bikalabs/bika.health/wiki) · Upgrading Bika Health Extension
***
### Table of Contents
1. [Introduction](#introduction)
2. [Backup your Bika LIMS instance](#backup-your-bika-lims-instance)
3. [Test and Production LIMS instances](#test-and-production-lims-instances)
4. [Data migration and changes](#data-migration-and-changes)
5. [Upgrading Bika Health](#upgrading-bika-health)
6. [Frequently Asked Questions](#frequently-asked-questions)

***

### Introduction
The current release of Bika Health hangs from Bika LIMS 3.1 version. Substantial architecture and code refactoring have been done since the latest version used by Bika Health. This might cause issues and **we insistently advise to backup your current instance before doing any upgrade**.

If you haven't already done, **we recommend Test and Production LIMS instances per site**. The test server is used for acceptance and testing of future upgrades, and thereafter training and 'e-learning' where users can familiarise themselves with the system without interrupting the production environment.

Each institution uses Bika Health in unique ways to meet the needs of their lab. Institutions have numerous customizations and integrations, and users prioritize the use of different tools in their instances for many different purposes. Therefore, with each new release, **it is essential that you test Bika Health against your institution's unique requirements**.
***

### Backup your Bika LIMS instance
**TODO** - Refer to generic Bika LIMS documentation

***

### Test and Production LIMS instances
**TODO** - Refer to generic Bika LIMS documentation

***

### Data migration and changes
**TODO**

***

### Upgrading Bika Health
**TODO**

***

### Frequently Asked Questions

####1. Is my data preserved when I upgrade?
When you upgrade from one version to a later version, the data in your database and all uploaded files are preserved. However, there's a risk that something goes wrong during the upgrade so it is still important to take a full backup of your installation. 

See [2. Will Bika Health continue using my current database?](#2.-will-bika-health-continue-using-my-current-database?)

####2. Will Bika Health continue using my current database?
When you upgrade from one version to a later version, Bika LIMS will continue using the same database as before. The upgrade process will update the database table structure so that it is compatible with the new version of Bika LIMS and Bika Health. However, this means signatures from some entities might be changed, as well as its behavior. Bika LIMS (and Bika Health) uses upgrade steps to ensure the compatibility, but maybe the new features and behavior don't fit well with your needs. Please, check the list of new features, caveats and new data model before doing the upgrade.

####3. How can I tell the version of Bika Health I am using?
If you have installed Bika Health using the git repository, the easiest way is to run the following git command inside ``src/bika.lims`` and ``src/bika.health`` directories:
```bash
$ git log -n 1
```
It will display the current commit (hash) from the repository your current instance hangs from:
```
commit 5cd861e607e27f2134cf0de86798cfef9377ebbe
Author: Campbell <campbell@·······.com>
Date:   Fri May 16 15:11:08 2014 +0200

    Fix for retraction workflow: missing emails
```