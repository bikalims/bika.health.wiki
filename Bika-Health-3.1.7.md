You are here: [Home](https://github.com/bikalabs/bika.health/wiki) · [Changelog](https://github.com/bikalabs/bika.health/wiki/changelog) · Bika Health 3.1.7
***

Bika Health LIS 3.1.7 is a new [minor release](https://github.com/bikalabs/Bika-LIMS/wiki/Release-cycle).
Analysis Request creation per path lab standard form, all the [enhancements and fixes inherited from Bika LIMS 3.1.8](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-3.1.8) and bug fixes are included.

###Before your upgrade

**Be sure to verify all pending Analysis Requests**

This new release includes new functionality regarding Detection Limits (LDL and UDL), as well as Uncertainty management. After the upgrade, the user will not be able to manually set the detection limits in results for previously created analyses. 

You can change this behaviour by enabling "Display a Detection Limit selector" and/or "Allow Manual Detection Limit input" options in Analysis Service edit tabs, but these changes will not take any effect on previously created analyses.

**[Review carefully the release notes and upgrade instructions for Bika LIMS 3.1.8](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-3.1.8)**.

**Remember to [make a backup](http://docs.plone.org/manage/deploying/backup.html)**

###Upgrade instructions

Bika Health 3.1.7 is a minor release, and there is no need for further changes or modifications elsewhere in the Bika Health instance. If your instance to be updated has been customised, please review whether the customisations are affected by the update by checking the [CHANGELOG.txt file published with the release](https://raw.githubusercontent.com/bikalabs/bika.health/3.1.7/docs/CHANGELOG.txt). 

See [Installing/Upgrading Bika Health LIS extension](https://github.com/bikalabs/bika.health/wiki/Installing-Bika-Health-Extension)

###After your upgrade
- Use the [health users](http://groups.google.com/forum/?hl=en#!forum/bika-health), [LIMS users](http://lists.sourceforge.net/lists/listinfo/bika-users) users, [designers](https://groups.google.com/forum/?hl=en) and [developers](http://lists.sourceforge.net/lists/listinfo/bika-developers) lists or IRC ([irc://freenode.net/#bika](http://webchat.freenode.net?randomnick=1&channels=%23bika&uio=d4)) if you have any question or feedback (free support),
- Please help us spread the word about Bika Health and Bika LIMS! Maybe you can write about the project on your blog, website, talk about Bika Health LIS at conferences, or let your friends and colleagues know this feature rich FOSS LIS. With your help we can grow the community!    
- To improve Bika Health in your language consider [contributing to translations](https://www.transifex.com/projects/p/bika-lims/),
- Log issues, feature requests, or bugs in the [Issue Tracker](https://jira.bikalabs.com/browse/HEALTH/?selectedTab=com.atlassian.jira.jira-projects-plugin:issues-panel),
- Enable your Bika LIMS instance to [report bugs to us automatically](https://github.com/bikalabs/Bika-LIMS/blob/3.1.7/docs/INSTALL.rst#log-errors-to-sentrybikalabscom).
- Contact any of the [Certified Professional Bika Service Providers](http://www.bikalims.org/support-and-service-provision) with any specific questions or to learn more about making the most of Bika LIMS.

### Tickets closed
- [HEALTH-245](https://jira.bikalabs.com/browse/HEALTH-245): Set-up data load. Patient ID conversion, alternatives
- [HEALTH-227](https://jira.bikalabs.com/browse/HEALTH-227): Converting Patient IDs before import
- [HEALTH-228](https://jira.bikalabs.com/browse/HEALTH-228): Load Setup data bugs
- [HEALTH-140](https://jira.bikalabs.com/browse/HEALTH-140): AR Create per path lab standard form
- [HEALTH-251](https://jira.bikalabs.com/browse/HEALTH-251): Add guarantor details in insurance companies
