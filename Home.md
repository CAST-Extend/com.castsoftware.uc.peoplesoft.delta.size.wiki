Welcome to the com.castsoftware.uc.peoplesoft.delta.size wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "peoplesoft.delta.size Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.
***
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction

This extension adds AFP and AEP metrics on top of a regular PeopleSoft analysis. Transactions are computed by Extension SDK running both at analysis and application levels. 
PeopleSoft objects are linked to custom end points to materialize artificial transactiosn, and allow for functional size measure. However, the results is no OMG-compliant, since the Entry points are made of all PeopleSoft objects, by design.

# CAST AIP compatibility

This extension requires and depends on Technology Extension for PeopleSoft v5.0.x.
Please refer to appropriate Technology Extension for PeopleSoft's version release notes: 
[CASTAIPcompatibility](http://doc.castsoftware.com/display/DOCEXT/PeopleSoft+5.0+-+Release+Notes#PeopleSoft5.0-ReleaseNotes-CASTAIPcompatibility)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 


# Installation instructions

Select the following custom extension:

**com.castsoftware.uc.peoplesoft.delta.size.5.0.x**, seen in Manage Extension dialog as:
**Technology Extension For Peoplesoft - Delta size add-on**

5.0.x

Note: a dependency has been set with com.castsoftware.peoplesoft.5.0.3, so you don't need to select the latter, it will be downloaded and installed automatically. This is to ensure com.castsoftware.uc.peoplesoft.delta.size is never installed alone.

# Configuration instructions

Once registered, this extension is integrated to the normal process of a PeopleSoft analysis.
Only **Manage Extension** is required on an existing triplet (Project triplet).
Since v5.0.13, due to analysis level usage, additonal operations are needed:

## Add a DMT package for analysis level trigger
	Select folder Extensions\com.castsoftware.uc.peoplesoft.delta.measure\source_for_UA_AU
	The file PeopleSoftDeltaSizeEndPointDefinition.nope will be analysed.
![DMT packages for PeopleSoft analysis with Delta size](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.delta.size/blob/master/DMT%20packages%20for%20peoplesft.delta.size.png)

## Add a User Defined Module, in addition to the 2 standard UDM, named xxx_Added and xxx_Modified.

Name of the module: default or DeltaSizeModule    
Filter name:default    
Filter on object types    
Select all 5 PSftDeltaSize object types     
Save

The aim of this module is to make the 5 End points part of the application. This is required for transaction identification.

# Operation instructions

After each analysis, it is important to check manually (can be automated) the SDK application level log file.
Only this file will tell if the specific processing has been performed correctly.
The file name is **ApplicationExtensions.castlog**.
Location is in **LISA folder** and can be found from CAST MS task list as follow:

![Select task corresponding to Application Level extensions execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/ope_guide_select_task_001.png)

Then click on the link in **Statistics** panel, and check the log messages.
![Sample log with correct execution](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/ope_guide_appext_log_sample001.png)

Normal log messages:
Identify the section with **statistics**:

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

The normal execution is expected between 300 and 500 seconds, that is **between 5 and 8 minutes.**
Any low runtime should be considered as suspect.

# What results can you expect?

AFP count and AEP count will be enabled in CAST Dashboards.

## Where to find the delta measure in TCC, CED, AED (ED) and AAD (HD)?

TODO : How to access each of the pages.
TODO : Screen-shot with values highlighted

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


Upside:     
Final TCCsetup file.

