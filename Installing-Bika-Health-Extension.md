You are here: [Home](https://github.com/bikalabs/Bika-LIMS/wiki) · [Developing Bika LIMS](https://github.com/bikalabs/Bika-LIMS/wiki/Developing-Bika-LIMS) · Creating an Instrument Import Interface
***
### Table of Contents
1. [Introduction](#introduction)
2. [Step-by-step Installation](#step-by-step-installation)

***

### Introduction

Bika Health is an extension for [Bika LIMS](http://github.com/bikalabs/Bika-LIMS) developed specifically for health care laboratories, with patient samples and clinical cases the central elements in the lab workflow. Bika Health can be installed on Windows, Mac OS X, Linux, BSD and other platforms.

**This document describes how to install Bika Health using [Bika LIMS 3.1](https://github.com/bikalabs/Bika-LIMS/tree/release/3.1), which is the recommended version of Bika LIMS to be used with this extension on production environments.** You can either use the latest [Bika LIMS (develop)](https://github.com/bikalabs/Bika-LIMS/tree/develop) branch at your own risk.
***
### Step by step installation

#### 1. Follow the steps 1 to 5 from [Bika LIMS installation guide](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-Installation).

Be sure to use the release/3.1 branch (**step 4**)

#### 2. Downloading Bika Health
In this recipe, the Bika Health develop branch is used, which is currently the preferred version for production environments. It will replace master branch in short.

```bash
$ cd ../bika/zinstance
$ git clone -b develop http://github.com/bikalabs/bika.health.git src/bika.health
```

#### 3. Edit de buildout.cfg
Open the buildout.cfg (in zinstance dir) and add the bika.health's egg and source 
  ```
   eggs = 
       Plone
       Pillow
       bika.lims
       bika.health

   develop =
       src/bika.lims
       src/bika.health
```

#### 4. Follow the steps 6 to 8 from [Bika LIMS installation guide](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-Installation). 
On [step 9](https://github.com/bikalabs/Bika-LIMS/wiki/Bika-LIMS-Installation#9-add-the-plone-instance-with-bika-lims-extension), ensure that only **Bika Health is checked**.



