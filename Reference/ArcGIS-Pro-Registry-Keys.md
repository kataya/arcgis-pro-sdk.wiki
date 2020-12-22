```
Language:      C#
Subject:       ArcGISPro Registry Settings
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, http://www.esri.com
Date:          11/24/2020
ArcGIS Pro:    2.7
Visual Studio: 2017, 2019
```

The following registry keys can be set to configure ArcGIS, ArcGIS Pro add-ins, and configurations.

Note: Please refer to [Pro Plugin registry key](#pro-plugin-registry-keys) settings for use with Pro Plugin data sources.

## HKey Local Machine

These are administrator settings. They are located at `HKLM\Software\ESRI\ArcGISPro\Settings`

### Settings <u>_Values_</u>

#### AdminAddInLock  

REG_DWORD. When set to 0x01 (True), a user cannot change the Administrator **BlockAddIns** security level (via the Add-In Manager or the HKCU BlockAddIns Key). False is the default if no registry key is set.

#### AdminSettingsPath
String (REG_SZ). Set the value data to the path of the network share or local folder that contains the deployed Pro.settingsConfig file. For example above,  \\\dataserver1\ProSettings.

[Configure user machines to use Pro.settingsConfig](https://pro.arcgis.com/en/pro-app/latest/get-started/application-setting-management.htm#GUID-55E1EC8E-354A-46C7-98A3-B6DAF848AA78)

#### BlockAddIns

REG_DWORD. These Blockaddins keys apply to add-ins and configurations.  

Use the following table of values:


<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Load all add-ins regardless of whether or not they have digital signatures</td></tr>
<tr><td>1</td><td>Only load and use add-ins that are digitally signed by a trusted certificate authority</td></tr>
<tr><td>2</td><td>Only load and use add-ins that have been published by ESRI</td></tr>
<tr><td>3</td><td>loads add-ins from only administrative folders and that are digitally signed by a trusted publisher</td></tr>
<tr><td>4*</td><td>Do not load or execute any add-ins in this application</td></tr>
<tr><td>5</td><td>Load add-ins only from the administrator folders</td></tr>
</table>

Level 0 is the default if no registry key is set.   
*A value of 6 or greater can also be set.

Note: When set under HKLM, these are administrator settings. A user can only change the security level to something more secure than the administrator setting (via the Add-In Manager or the HKCU BlockAddIns Key). For example, if an administrator specifies that only trusted add-ins can load (level 1), a user can only change the setting to level 2 or greater.

The BlockAddIns security levels are equivalent to the following Add-In Manager Options settings in ArcGIS Pro:

<table>
<tr><td><b>Option</b></td><td><b>Equivalent Security Level</b></td></tr>
<tr><td>Load all Add-Ins without restrictions (Least Secure)</td><td>0</td></tr>
<tr><td>Require Add-Ins to be digitally signed by a trusted publisher</td><td>1</td></tr>
<tr><td>Load only Esri provided Add-Ins (Most Secure)</td><td>2</td></tr>
</table>

#### BlockCustomizeDialog  

REG_DWORD. Set to 0x01 (True) to disable Customize the Ribbon property sheet and 0x0 (False) to allow the Customize the Ribbon property sheet. False is the default if no registry key is set. The Customize the Ribbon property sheet is accessed via the Project options, Option button.

blockCustomizeDialog = 0x0 (False) (note the Customize the Ribbon option)

<div><span title="blockCustomizeDialog False"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/Options1.png" style="width: 80%; height: 80%"></span></div>

blockCustomizeDialog = 0x01 (True) (note the Customize the Ribbon option is removed)

<div><span title="blockCustomizeDialog True"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/Options2.png" style="width: 80%; height: 80%"></span></div>

#### BlockMajorUpdateNotifications

DWORD.  Set it to 1 to block major version software updates only.

Refer to [Get ArcGIS Pro software updates](https://pro.arcgis.com/en/pro-app/latest/get-started/arcgis-pro-installation-administration.htm#ESRI_SECTION1_CDFD8AFE2B4B4E5A912CB49E26A9B672)

#### CheckForUpdatesAtStartup  

REG_DWORD. Set to 0x01 (True) to check for Pro Updates at start up and 0x0 (False) to prevent the check. True is the default if no registry key is set.

#### ConfigurationFolder

A string value (REG_SZ) whose value is the path to a local directory or share to search for configurations (.proConfigX). `ConfigurationFolder` will always be searched first before the default folder location at `C:\Users\<UserName>\Documents\ArcGIS\AddIns\ArcGISPro\Configurations`.    
**Note:** 
1. This registry key is deprecated and will be removed at the 3.0 release.  Use the [Configuration Folders](#configuration-folders) registry key to set additional well-known folders to load Configurations from.
1. Only one path can be specified in `ConfigurationFolder`.  

#### ConfigurationName

A string value (REG_SZ) whose value is the name of a configuration (i.e. a .proConfigX) that will always be loaded on Pro start-up. `ConfigurationName` overrides any other configuration that has been specified (whether on the command line or in the ArcGISPro.Config.xml.

### Settings <u>_Keys_</u>

#### Add-In Folders  

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. The Value data will be empty. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

In this example, two additional Add-in folders have been added: `C:\Data\AddinFolder1` and `C:\Data\AddinFolder2`

<div><span title="Add-in Folders Registry Key"><img src="https://github.com/esri/arcgis-pro-sdk/blob/gh-pages/images/Reference/AddInFoldersRegKey.png"></span></div>

<br/>
<br/>

Notes:  
* Within a configuration, in the Config.daml `AdditionalWellKnownFolders` can be specified which will be probed for add-ins before the folders specified in the registry. Consult [ProConcepts Configurations, AdditionalWellKnownFolder](ProConcepts-Configurations#additionalwellknownfolder) for details.
* When Configuration well-known folders are defined using the [Configuration Folders registry key,](#configuration-folders) these folders are automatically added to the add-in search path as well. So add-ins placed in these Configuration well-known folders will be loaded by Pro when you run the Configuration in that folder.

#### Configuration Folders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Configurations. The Value data will be empty. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

In this example, two additional Configuration folders have been added: `C:\Data\ConfigurationFolder1` and `C:\Data\ConfigurationFolder2`

<div><span title="Configuration Folders Registry Key"><img src="https://Esri.github.io/arcgis-pro-sdk/images/Reference/ConfigurationFoldersRegKey.png"></span></div>

<br/>
<br/>

#### UsePublicConfigurationFolders
Prior to ArcGIS Pro 2.2, Configurations were loaded by default from `C:\Users\Public\Documents\ArcGIS\ArcGISPro\Configurations` folder.  Use this key to load Configurations from this original location.

## HKey Current User

These are per user settings. They are located at `HKCU\Software\ESRI\ArcGISPro\Settings`

### Settings <u>_Values_</u>

#### BlockAddIns

REG_DWORD. BlockAddIns security level can be set by the user under the following conditions:

* There is no Administrator BlockAddIns security level set or the user BlockAddIns security level is greater than the Administrator BlockAddIns security level*
* The value of AdminAddInLock is 0x0 (False) or the value is not present

*If a user sets the BlockAddIns security level to a level less than an Administrator BlockAddIns security level it is ignored.

### Settings <u>_Keys_</u>

#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Add-ins. This is in addition to any Administrator folder locations specified in `HKLM\Software\ESRI\ArcGISPro\Settings\Add-In Folders`. This is equivalent to adding additional folders via the Add-In Manager Options in ArcGIS Pro.

## Pro Plugin Registry Keys

Pro Plugins use a different set of registry keys than Pro Add-ins and Configurations. Please use the following registry keys to configure Pro Plugins.  

Note: Plugin registry keys can only be set by hand. They **cannot** be set via the Pro Add-In Manager.

### Versioned Registry keys

Plugin registry keys follow the general pattern of:

`HKLM or HKCU\Software\ESRI\ArcGISPro<version>\Settings`  

Notice the `ArcGISPro<version>` component of the path. `<version>` must be the equal to or less than the current version of ArcGIS Pro installed. For example, if your current version of Pro is 2.4 then the key would be `ArcGISPro2.4`. If your current version of Pro is 2.3 then the key would be `ArcGISPro2.3` and so on.

Pro Plugins are forwards compatible same as Add-ins so 2.3 settings are read by 2.3 and 2.4, 2.2 settings are read by 2.2, 2.3, and 2.4 and so on. The same holds true for registry keys. In other words a `ArcGISPro2.3` registry key will be read by both 2.3 _and_ 2.4. So there is no need to add duplicate registry keys under a "ArcGISPro2.4" key for use by ArcGIS Pro 2.4 if an "ArcGISPro2.3" key has already been established. 2.4 will simply use the 2.3 keys. The same will be true with a 2.5, a 2.6 and so on. They would also read the 2.3 keys (and any 2.4 keys for that matter).

### HKLM

These are administrator settings. They are located at `HKLM\Software\ESRI\ArcGISPro<version>\Settings`.

#### AdminAddInLock  

REG_DWORD. When set to 0x01 (True), a user cannot change the Administrator **BlockAddIns** security level (via the HKCU BlockAddIns Key) for Plugins. False is the default if no registry key is set.

#### BlockAddIns

REG_DWORD. These Blockaddins keys apply to **Plugins**. The BlockAddIns security levels for Plugins are independent of the BlockAddIns security levels set for Add-ins.

Use the following table of values:

<table>
<tr><td><b>Security level</b></td><td><b>Description</b></td></tr>
<tr><td>0 (default)</td><td>Load all plugins regardless of whether or not they have digital signatures</td></tr>
<tr><td>1</td><td>Only load and use plugins that are digitally signed by a trusted certificate authority</td></tr>
<tr><td>2</td><td>Only load and use plugins that have been published by ESRI</td></tr>
<tr><td>3</td><td>loads plugins from only administrative folders and that are digitally signed by a trusted publisher</td></tr>
<tr><td>4</td><td>Do not load or execute any plugins in this application</td></tr>
</table>

Level 0 is the default if no registry key is set.   

#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Plugins. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

### HKCU

These are per user settings. They are located at `HKCU\Software\ESRI\ArcGISPro<version>\Settings`

#### BlockAddIns

REG_DWORD. BlockAddIns security level can be set by the user under the following conditions:

* There is no Administrator BlockAddIns security level set for Plugins or the user BlockAddIns security level is greater than the Administrator BlockAddIns security level*
* The value of AdminAddInLock in the HKLM hive (for Plugins) is 0x0 (False) or the value is not present

*If a user sets the BlockAddIns security level to a level less than an Administrator BlockAddIns security level it is ignored.
  

#### AddinFolders

Add one or more string values (REG_SZ) whose names are the full paths to the folder locations or UNC shares that are to be searched for Plugins. Folders that are logical drive path letters only (e.g. "C:\", "D:\", "E:\", etc.) are **not** allowed.

