Welcome to the com.castsoftware.labs.ctl.link wiki!


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links with other objects](#linksother)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for creating links between Mainframe Control Parms/Cards and cobol db2 program.
Use it along with com.castsoftware.labs.ctl.discover.


Code-scanner-config.xml 
<discoverer extensionId="com.castsoftware.uc.asmzos" dmtId="asmzosfilediscoverer"
            fileExtensions=".asm;.ASM;.mlc;.MLC;.asmacro;.ASMACRO;" label="ASM zOS Files"/>
<discoverer extensionId="com.castsoftware.labs.ctl.link" dmtId="ctlzosfilediscoverer"
            fileExtensions=".CTL;.ctl;.ndm;.NDM;" label="CTL zOS Files"/>
<discoverer extensionId="com.castsoftware.labs.rexx" dmtId="rexxzosfilediscoverer"
            fileExtensions=".REXX;.rexx;" label="REXX zOS Files"/>    
<discoverer extensionId="com.castsoftware.labs.focus" dmtId="focuszosfilediscoverer"
            fileExtensions=".FEX;.MAS;.FOC;.fex;.mas;.foc;" label="focus zOS Files"/>    
<discoverer extensionId="com.castsoftware.uc.easytrieve" dmtId="esyzosfilediscoverer"
            fileExtensions=".ESY;.MAC;.esy;.mac;" label="ESY zOS Files"/>    
<discoverer extensionId="com.castsoftware.labs.zos.basesas" dmtId="saszosfilediscoverer"
            fileExtensions=".sas;.SAS;" label="SAS zOS Files"/> 
dependencies-matrix.xml 
<technology symbol="Mainframe Control Parms" type="language">
    <allow symbol="SQL"/>
</technology>
<technology symbol="Assembler" type="language">
    <allow symbol="SQL"/>
</technology>
<technology symbol="Rexx Language" type="language">
    <allow symbol="SQL"/>
</technology> 
<technology symbol="Easytrieve Plus Language" type="language">
    <allow symbol="SQL"/>
</technology>
<technology symbol="FOCUS Language" type="language">
    <allow symbol="SQL"/>
</technology>

<technology symbol="BaseSAS" type="language">
    <allow symbol="SQL"/>
</technology>

<a name="situation"></a>
# In what situation should you install this extension?
If your application consists of control parameter files,along with com.castsoftware.labs.ctl.discover, use this extension to create link between Cobol DB2 Program and JCL Step.

Use Cases of Extension:
- 
Analyze Mainframe Control Parameter files and create link between Cobol DB2 Program and JCL Step.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It relies on UA.  It also an application end extension.  
Furthermore, it has been tested with:    
- CAST AIP 8.3.9

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Note:

1. Use it along with com.castsoftware.labs.ctl.discover to create '.ctl' files.
2. Select this extension UA for analyzing Control parameter folder.
3. Add dependency between CTL AU to SQL AU.


![zOS_control_to_cobol](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/CTL_TO_SQL_dependency.JPG)

<a name="analysis"></a>
## Analysis processing
It has UA + End application step.
UA Creates ctl objects.
End application step creates link between JCL Step and CTL object, also CTL Object and Cobol DB2 Program.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
# What results can you expect?

## List of custom objects
|4200006|Unknown JCL Dataset|

CTL objects in kb will be created.
Unknown JCL Dataset Object Will be created while scanning DMBATCH utility and if JCL Dataset object is not found in KB.

## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| accessLink      | JCL Step        | CTL File        |                                                                 |
| callLink        | CTL File        | Cobol program   |                                                                 |
| accessLink      | JCL Step        | JCL Dataset     | for DMBATCH Utility                                             |
| xxxLink         | CTL Code ?      | <DB Object>     | DB Object can be a Table, a View, a Procedure, created by SQL Analyzer. |

<a name="linksother"></a>
## List of links with other  objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| callLink        | CTL Code | FOCUS Procedure | for syntax "EXEC focusprocedure"                                |

<a name="graphical"></a>
## Sample graphical view in Enlighten
![zOS_control_to_cobol](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/LinkFromCTLPgmToCobolProgram.JPG)
![zOS_control_to_cobol2](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.link/blob/master/Link_between_JCLSTEP_and_DSNMIN10.png)
![JCL_TO_COBOL](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.link/blob/master/JCL%20To%20Cobol.jpg)
![JCL_TO_COBOL2](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.link/blob/master/JCL%20To%20Cobol%20Pattern2.png)
![JCL_TO_CONTROL](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.link/blob/master/JCLDataset_To_Control_Card.JPG)
![JCL_TO_UnknownJCLDATASET](https://github.com/CAST-Extend/com.castsoftware.labs.ctl.link/blob/master/JCLtep_to_Unknown_JCLDATASET.JPG)
![CTL_TO_SQL](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/CTL_TO_SQL.JPG)
![CTL_TO_FOCUS](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/Capture.JPG)


### NDM flows:
![NDMFlow1](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/NDM_Flow3.JPG)
![NDMFlow2](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/NDM_Flow2.JPG)
![NDMFlow3](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.ctl.link/master/NDM_Flow1.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
None

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.
support of RUN PROGRAM, RUN PROG commands.

## Version 1.0.1 Release Notes
* Support of DSNMIN10 utility.
Sample: DB2P,SYS1,DSNMIN10,,A,-,,IMBBTPL,IYM4318

## Version 1.0.2 Release Notes
support of RUN PROGRAM, RUN PROG commands in JCL/PROC.
//ST04   EXEC PGM=IKJEFT1B,DYNAMNBR=20,COND=(0,NE),                             
//         PARM='%RUNPROG DB0P PMKN0307 PLAN(ABPTAPIR) PARM(24)'  

## Version 1.0.3 Release Notes
Fixed a minor issue

## Version 1.0.4 Release Notes
Now extension will create links to JCL Dataset and the control card name irrespective of type of DD Card. Thus supports SYSIN, SYSTSIN, DSNMIN10 DDIT etc

## Version 1.0.5 Release Notes
Support DMBATCH utility found in JCL.

Create Unknown JCL Dataset Object if dataset object is not available in kb.

## Version 1.0.6 Release Notes
Support DMBATCH utility found in externalized control parm files.
## Version 1.0.7 Release Notes
Updated Pre processor script
## Version 1.0.8 Release Notes
Updated Pre processor script
## Version 1.0.9 Release Notes
Fixed a bug
## Version 1.0.10 Release Notes
Create a new CTLPGM object and link it to JCL cobol program instead of ctl source file to cobol program. 
## Version 1.0.11 Release Notes
Fixed a bug
## Version 1.0.12 Release Notes
Fixed a bug
## Version 1.0.13 Release Notes
Fixed for change in mainframe analyzer metamodel type 'CAST_JCL_ResolvedDataset'.
## Version 1.0.14 Release Notes
Introduced Cobol Unknown program when invoked from Control Card, which otherwise is not supported in mainframe analyzer.
## Version 1.0.15 Release Notes
Support of VSAM Files in Control Parameter Files
## Version 1.0.16 Release Notes
Enhanced Support of VSAM Files in Control Parameter Files
## Version 1.0.17 Release Notes
Reverted VSAM Support due to issue.
## Version 1.0.18 Release Notes
Support NDM Commands executed via CDBATCH,DGADBATC,DMBATCH
## Version 1.0.19 Release Notes
fixed a bug
## Version 1.0.20 Release Notes
fixed a bug with NDM
## Version 1.0.21 Release Notes
Optimised NDM processing
## Version 1.0.22 Release Notes
Optimised regex
## Version 1.0.23 Release Notes
fixed looping issue
## Version 1.0.24 Release Notes
fixed issue with variable resolution. 
## Version 1.0.25 Release Notes
Supports creating HFS unix file as Unknown JCL Dataset. 
## Version 1.0.26 Release Notes
Fixed a Bug
## Version 1.0.27 Release Notes
optimised creating unknown cobol program object

## Version 1.0.28 Release Notes
remove creation of .tmp files and added dependency to com.castsoftware.labs.cobol.swcopy.update

## Version 1.0.29 Release Notes
SQL Content in the CTL file is analyzed and appropriate links to DB objects are created. Add dependency from CTL AU to SQL AU.

## Version 1.0.30 Release Notes
Source code will now be auto discovered in the console and AU is created.
## Version 1.0.31 Release Notes

Updated DMT Discoverer.

Changes needs to be done in console configuration files.

Code-scanner-config.xml

        <discoverer extensionId="com.castsoftware.labs.ctl.link" dmtId="ctlzosfilediscoverer"

                    fileExtensions=".CTL;.ctl;.ndm;.NDM;" label="CTL"/>

dependencies-matrix.xml

<technology symbol="CTL" type="language">
    <allow symbol="SQL"/>
</technology>

## Version 1.0.32 Release Notes
created link from CTl to focus procedure for syntax "EXEC focusprocedure"
