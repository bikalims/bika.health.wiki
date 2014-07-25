You are here: [Home](https://github.com/bikalabs/bika.health/wiki) · Installing Bika Health Extension
***
### Table of Contents
1. [Introduction](#introduction)
2. [Installing Bika Health](#installing-bika-health)
3. [Upgrading Bika Health](#upgrading-bika-health)

***

### Introduction

Bika Health is an extension for [Bika LIMS](http://github.com/bikalabs/Bika-LIMS) developed specifically for health care laboratories, with patient samples and clinical cases the central elements in the lab workflow. Bika Health can be installed on Windows, Mac OS X, Linux, BSD and other platforms.

### Installing Bika Health

Follow the same steps described in [Bika LIMS installation guide](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-Installation), but

**on the step 3, add the egg** `bika.health` **in the buildout.cfg instead of** `bika.lims`. 

Buildout will download the required version of bika.lims, as well as other dependencies.
The `eggs` section might look like:
```
eggs =
    Plone
    Pillow
    bika.health
```

### Upgrading Bika Health

Follow the same steps described in [Bika LIMS installation guide](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-Installation) for upgrading Bika LIMS.


