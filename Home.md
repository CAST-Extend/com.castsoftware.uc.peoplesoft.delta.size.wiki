Welcome to the com.castsoftware.uc.peoplesoft.delta.size wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "peoplesoft.delta.size Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.
***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction

This extension adds productivity measurement on top of a regular PeopleSoft analysis. Specific transactions are computed by Extension SDK running both at analysis and application levels. 
PeopleSoft objects are linked to custom end points to materialize artificial transactions, and allow for functional size measure. However, the result is a **custom measure**, named **PeopleSoft Delta Size**. This measure is custom and cannot compare with the traditional AEP, since the Entry points used for these artificial transactions are made of many PeopleSoft object types, by design.

# CAST AIP compatibility

This extension requires and depends on Technology Extension for PeopleSoft v5.0.x.     
It is compatible with PeopleSoft Analyzer v5.1.x also.     
Please refer to appropriate Technology Extension for PeopleSoft's version release notes: 
[CASTAIPcompatibility](http://doc.castsoftware.com/display/DOCEXT/PeopleSoft+5.0+-+Release+Notes#PeopleSoft5.0-ReleaseNotes-CASTAIPcompatibility)

Urgent notice on AIP compatibility:    
  This extension (as well as PeopleSoft extension 5.1.4) requires a patch for a correct guid generation.     
  On 8.2.5, this is 8.2.5.97.     
  This is now available since **AIP 8.2.13** and **AIP 8.3.6** and later releases in respective branches.     

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 


# Installation instructions

Select the following custom extension:

**com.castsoftware.uc.peoplesoft.delta.size.5.1.x**, seen in Manage Extension dialog as:
**Peoplesoft Delta size**

Note: a dependency has been set with com.castsoftware.peoplesoft.5.0.3, so you don't need to select the latter, it will be downloaded and installed automatically. This is to ensure com.castsoftware.uc.peoplesoft.delta.size is never installed alone.

# Configuration instructions

Once registered, this extension is integrated to the normal process of a PeopleSoft analysis.
To start with, **Manage Extension** is required on an a new or existing triplet (**Project** triplet only).
Since v5.0.13, additional operations are needed:

## 1. Add a DMT package for analysis level trigger
	Select folder Extensions\com.castsoftware.uc.peoplesoft.delta.measure\source_for_UA_AU
	The file PeopleSoftDeltaSizeEndPointDefinition.nope will be analysed.
![DMT packages for PeopleSoft analysis with Delta size](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.delta.size/blob/master/DMT%20packages%20for%20peoplesft.delta.size.png)

## 2. Add a Universal Analysis Unit, in addition to the 2 standard Analysis Units, Universal Import and PL/SQL analysis 
Select **PsftDeltaSize** as Universal Language    
Select the folder containing file **PeopleSoftDeltaSizeEndPointDefinition.nope** provided in extension folder structure at com.castsoftware.uc.peoplesoft.delta.size.5.1.x\source_for_UA_AU    
Save    

Scree-shot of the manual Analysis Unit:
![Manual Analysis Unit](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.delta.size/blob/master/Manual_AU_defined.png)

## 3. Add a User Defined Module, in addition to the 2 standard UDMs, named xxx_Added and xxx_Modified.

Name of the module: default or DeltaSizeModule    
Filter name:default    
Filter on object types    
Select all 5 PSftDeltaSize object types     
Save    

The aim of this module is to make the 5 End points part of the application. This is required for transaction identification.




## 4. In TCC, import the config file provided

Current config file is located at Configuration\TCC\DeltaSize config - as run in test v1-v4 7-8May2018.TCCSetup

For AIP 8.2.x, this operation is required to be performed manually.    
For AIP 8.3.x, this operation is performed automatically, thanks to the Configuration\TCC naming convention. 



# Operation instructions

After each analysis, it is important to check manually (can be automated) the SDK application level log file.
Only this file will tell if the specific processing has been performed correctly.
The file name is **ApplicationExtensions.castlog**.    (name gets a timestamp for IP 8.3.x and above).
Location is in **LISA folder** and can be found from CAST MS task list as follow:

![Select task corresponding to Application Level extensions execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/ope_guide_select_task_001.png)

Then click on the link in **Statistics** panel, and check the log messages.
![Sample log with correct execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.delta.size/blob/master/EndApplicationLog.png)

Normal log messages:
Identify the section with **statistics**:

![Sample log with correct execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.delta.size/blob/master/EndApplicationLogZoom.png)

INFO:root:##########################################################################################
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects loaded from KB : 486516
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects having a checksum : 508
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects having a szlastUpdDttm : 265347
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects linked to an end point : 486008
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects in GroupA : 35661
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects in GroupB : 261275
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects in GroupC : 172490
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects in GroupD : 2456
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects in GroupE : 14126
INFO:root:STATISTICS for AIA expectation: Number of PeopleSoft objects not assigned to a group : 0
INFO:root:##########################################################################################

the above numbers show:
- a large number of PeopleSoft objects loaded from KB : can vary from 400K to 2M+.    
- a small number of PeopleSoft objects having a checksum. This is OK for first execution. This extension will equip more objects with checksum, in order to determine the Added, Modified and Delete ones.    
- variable numbers of PeopleSoft objects in GroupA to GroupE. Each group has a different size.   
- Number of PeopleSoft objects not assigned to a group must be 0. If not the case, then please report the full log, so that the extension is fixed to include the missing object type(s).


Abnormal execution will be reported as an uncaught exception, or other managed message.     

Sample of Traceback :
WARNING:root:plugin has encountered the following error : Traceback (most recent call last):
  File "D:\SOURCES\DEV\com.castsoftware.uc.peoplesoft.delta.size\lib_cast_upgrade_1_5_16.zip\lib_cast_upgrade_1_5_16\internal\find_plugins.py", line 68, in call_application_level_extensions
    parameter._run_amt_saver()
...
  File "D:\SOURCES\chantiers\7.3.6\ThirdParty\Python34\lib\site-packages\pg8000\core.py", line 1761, in handle_messages
    raise self.error
pg8000.ProgrammingError: (b'ERROR', b'22003', b'value "4234319128" is out of range for type integer')
INFO:root:Done running plugin com.castsoftware.uc.peoplesoft.delta.size.



# Extension processing runtime

The normal execution time on a high-end laptop (Core i7 2,30 GHz) for a CRM application is between 300 and 500 seconds, that is **between 5 and 8 minutes.**
Any lower runtime should be considered as suspect, and trigger inspection of the log.

# Troubleshooting

## No custom objects in KB    
When the 5 custom objects are not created, the message can be seen in the log:    
_**Number of end points retrieved different from 5 : 0**_    

1. check correct installation of extension:    
select * from sys_package_version should list both PeopleSoft and PeopleSoft Delta Size extensions    
if not, rerun ServMan, Manage Extensions.    
 
1. check correct configuration of Analysis Unit:
a custom AU should have been created manually see above.    

## The 5 custom objects have been created, but no transaction    
1. check correct configuration of the new User Defined Module, for delta size    
the 5 object should be made internal to the application.    
1. check correct definition of Entry point and Data entities in TCC    
the custom .tccsetup file should have been imported    


# What results can you expect?

Delta size custom metric will be computed, using AEFP metrics as a placeholder.    
Quality rules won't be affected.

## Where to find the delta measure in TCC, CED and AAD (HD)?

AEFP metrics are the placeholder. No specific AAD (HD) tile have been developed. This is not deemed possible, due to the nature of productivity measures : they are not simple metrics, they need a delta.     

The AEFP metrics are also accessible from the various Dashboards supporting Functional Measures, provided the appropriate license key is set.     
Please refer to the corresponding **End User Guides** in doc.castsoftware.com.

Using HD of AIP 8.3.x : http://doc.castsoftware.com/display/DOC83/Health+Dashboard#HealthDashboard-Landingpage , see paragraph §Automated Enhancement Point.

## How to query the AEFP metrics with the REST-API?

Metrics :    
**10400** - Added AEFP    
**10410** - Deleted AEFP    
**10420** - Modified AEFP    
**10430** - AEFP (Total of AEFP for the application)    

URL: To be completed.

## List of quality rules
none

# Extension versions Release Notes

## Version 5.0.5
Initial version. Package initialization. Not for use.

## Version 5.0.6
Integration tests on VM. Not for use.

## Version 5.0.7
Refined version.
Moved 5 end point creation to application level (Update CAST KB wrappers)
Tested on 7.3.6 and 8.2.5
TCC config not included.

## Version 5.0.8
Refined version.
Still KO with 2 issues, 1 blocking in AMT saving.

## Version 5.0.9
Refined version.
Enhanced logic for subgroups of objects.
Fixed issue with CRC out of range for type integer.
Initial TCCsetup file.

## Version 5.0.10
Upgrade to cast_upgrade_1_5_20
**version KO**

## Version 5.0.11
Fix previous v5.0.10.

## Version 5.0.12
Adding fix for SCRAIP-31740 - An artifact created using a Update CAST KB task is not visible in Enlighten until the task is executed twice.    
specific .pck will replace the standard procedure CI_P_ADDOBJECT.

## Version 5.0.13
Removed (commented out) above .pck    
Moved to analysis level for End point creation.    
New Configuration instructions (doc), for DMT package and UDM.

## Version 5.0.14
Tests done on 5.0.13 : validated
Final TCCsetup file in Configuration\TCC folder 
New Configuration instructions (doc), for TCC import and default AEFP mode.
Cleaning

## Version 5.1.0
upgrade to API 1.5.23      
Filtering of object types tracked by this computation : only the 40 object types child of DisplayType are taken into account.    
This is merly all objects having code and associated to screen.     
Code cleaning.     

Upside:     
maybe calibration of the 5 Data entities (#FTR, #DET).     
Adding a CRC for objects not yet taken into account (not having property PSoft_Object.szlastUpdDttm), using their name.     

