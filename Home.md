Siebel Script And Web Template Editor is a Visual Studio Code extension, which enables editing Siebel object server scripts and web templates directly in VS Code, using the Siebel REST API.

# 1. Installation

The Siebel Script And Web Template Editor can be installed from the Visual Studio Code Extensions Marketplace.

Alternatively, it can be installed with the siebelscriptandwebtempeditor-\<VERSION_NUMBER\>.vsix extension file, which is found in the repository. To install the extension from the .vsix file, run the following command:

```
code --install-extension <DOWNLOAD_PATH>\siebelscriptandwebtempeditor-<VERSION_NUMBER>.vsix
```

The command shall respond with:

```
Extension 'siebelscriptandwebtempeditor-<VERSION_NUMBER>.vsix' was successfully installed.
```

> Some other/warning messages may be displayed, but that's OK as long as the installation is successful.

A new icon appears in the left sidebar to access the extension's UI:

![icon](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/refs/heads/main/icon.png)

# 2. Usage

__IMPORTANT__: Make sure to open a folder before using the extension to store the downloaded scripts and web templates. You can name this folder any way you want (in the example below it's named `siebelvscodeworkspace`):

![wsfolder](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/ws.png)

## 2.1. Configuration

To open the extension, click on its icon in the left sidebar. To use the extension, at least one Siebel Connection must be configured. Click on the __New Connection (+)__ button in the Datasource panel, and a dedicated GUI opens:

![settings](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/newconnection.png)

Where:

- `Connection Name` is a unique name to identify the connection. It is the name displayed in the extension's UI when selecting the connection. Use something that identifies the connection for you easily, such as SANDBOX, DEV, INT, etc. This cannot be changed later.
- `Siebel REST API Base URI` defines access to the Siebel REST API in the following format: _`https://Server Name:Port/siebel/v1.0`_, where:
  - `Server Name` is the URL of the Siebel server.
  - `Port` is the HTTP port where the Siebel listens for connections.
  - e.g. if the Siebel Server URL is _`https://dev.testserver.local`_, and the port is `443`, then it shall be _`https://dev.testserver.local:443/siebel/v1.0`_.
- `Username` is the username used to access the Siebel with basic authentication.
- `Password` is the password used to access the Siebel with basic authentication with `Username`.

Use the __Test Connection__ button to test if the connection is working, an information message is shown if it is ok, or an error message if something is amiss. Then save with the __Save Connection__ button, and the panel changes to the Edit Connection GUI, with three more settings appearing:

![settings](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/editconnection.png)

- __Workspaces__: You workspaces are listed here, to add a new, fill in its name in the input field, then press Enter or click __Add__. The workspaces have two buttons near them, __Set As Default__ sets them to the default workspace for the connection, and for the default workspace, it is inactive and its text content is __Default__ instead, while __Delete__ removes them. Changes in the __Workspaces__ setting are immediately reflected. The MAIN workspace is present by default, and cannot be removed. If the entered workspace name contains invalid characters or is already on the list, the __Add__ button is inactive.
- __Default Connection__: sets the connection to which the extension defaults.
- __Get Workspaces From The Siebel REST API__: if this checkbox is set to true, the workspaces for the connection are fetched from the Siebel REST API, without manually adding workspaces in the __Workspaces__ setting. Only workspaces belonging to the given username and having status either Created, Checkpointed or Edit-In-Progress are available. The extension tests if the connection is eligible, and unchecks the setting if not. There are two possiblities to use this option:

  __Recommended__ (fast and compatible with all Siebel versions):
  -  Download the Base Workspace integration object from the GitHub repository: [BaseWorkspaceIOB.sif](https://github.com/endoit/siebelScriptsEditor/blob/main/BaseWorkspaceIOB.sif), which enables to get information about workspaces (name, status and who created it) through REST.
  - Import the integration object into a workspace in Siebel.
  - Merge it into the workspace used by the EAI Object Manager (typically MAIN).

  __Alternative__ (available from Siebel IP 23.5, but slower):

  From IP 23.5 onward, you can use dynamic integration objects (no need to import the Base Workspace integration object), but this method may take a few seconds to retrieve workspace data
  - Set the EnableDynamicIOInREST parameter of the EAI Object Manager to true.
    ```
    change param EnableDynamicIOInREST=true for comp EAIObjmgr_enu
    ```
  - In the Inbound REST API Access view, add a new record:
    - Name: Workspace
    - Integration Object: leave it empty (the Base Workspace integration object can be added later if imported into Siebel for better performance)
    - Grant Access: Y

You can edit any connection by selecting it from the Connection dropdown, then clicking on the __Edit Connection (pencil)__ button. Multiple connections can be provided, which is useful if you have access to different environments/clients/etc. When changing any setting from the GUI, the __Save Connection__ button has to be pressed to save the changes, except for the __Workspaces__ setting. The __Delete Connection__ button removes the connection after a confirmation dialog box.

> If there is no valid certificate installed for a Siebel connection, the REST API calls result in the following error: Error using the Siebel REST API: self signed certificate in certificate chain. The recommended solution is to get and install a valid certificate for the given Siebel endpoint, other possibility is to set the following environment variable, __WARNING: THIS IS HIGHLY DISCOURAGED FOR SECURITY REASONS__:

```
NODE_TLS_REJECT_UNAUTHORIZED = 0
```

## 2.2. Settings

Settings can be opened with __Settings (cogwheel)__ button from the Datasource panel:

Currently there are seven settings for the extension, the first and third should be only modified from the New/Edit Connection panels, [see the section above](#21-configuration):

![settings_1](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/settings_1.png)

- __Connections__: contains the connection data, do not modify this in the settings.json. When updating the extension from older (< 2.0.0) versions, the deprecated settings related to connection and workspace configurations are migrated here in suitable format.
- __Default Connection__: name of the default connection, do not modify here, set using the __Default Connection__ checkbox on the Edit Connection GUI.

The other settings customize the behavior of the extension. Changes in them are reflected immediately:

![settings_2](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/settings_2.png)

- __Default Script Fetching__: default method for fetching server scripts when clicking on a Siebel object:
  - None - always ask: always asks how to fetch (default).
  - Only method names: fetches only the script names of the Siebel object.
  - All scripts: always downloads all scripts of the Siebel object. The behavior of already downloaded files depends on the __Default Action When File Exists__ setting.
- __Local File Extension__: the default file extension for the downloaded server scripts, .js (default) or .ts. If you use explicit types in your eScript scripts, .ts is recommended, else errors are shown for using types in a .js file.
- __Max Page Size__: number of records to fetch from the Siebel REST API. Cannot be greater than the value of the MaximumPageSize parameter of the component EAI Object Manager (default is 100, in Siebel and in the extension as well), otherwise Siebel responds with an error.
- __Single File Auto Download__: if this setting is true (default is false), scripts and web templates are downloaded without asking for permission when clicking on them. The behavior when clicking on already downloaded files depends on the __Default Action When File Exists__.
- __Default Action When File Exists__: the default action when selecting an already downloaded script or web template from the tree views:
  - None - always ask: always asks what to do, if multiple scripts are downloaded, then it is asked for each existing file (default).
  - Open file: opens the file from the disk, which can be refeshed manually with the pull button.
  - Overwrite: pull the content from Siebel before opening it. __WARNING__: this overwrites files which are already downloaded!

## 2.3. User interface

The UI consists of six different panels, the uppermost is used for selecting the connection and workspace from where the data is fetched, the type of the Siebel object and a search bar:

![selectds](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/selectds.png)

This panel has three or four buttons in its title bar:

- __Refresh Workspaces (refresh)__: only shown when the __Get Workspaces From The Siebel REST API__ is true, synchronizes the workspaces with Siebel, which is useful if new workspaces were created, their status changed or a connection error occured
- __New Connection (+)__: opens the New Connection GUI to create a new connection.
- __Edit Connection (pencil)__: opens the Edit Connection GUI to edit the selected connection, if there are no connections, it opens the New Connection GUI as well.
- __Open Settings (cogwheel)__: opens the settings of the Siebel Script And Web Template Editor extension.

The other five panels display the list of Siebel objects (Business Services, Business Components, Applets, Applications and Web Templates) and for the first four, their respective server scripts, and they have __Collapse All__ button too, which collapses the opened scripts in the tree view. Individual panels can be hidden from the top __Views and More Actions menu__ (`...`) menu.

To get Siebel server scripts or web templates, select a connection, a workspace and an object type. Start typing the name of sought object into the search field, wildcard character `*` can be used (is added automatically to the end of the search string). The matching results are shown in the corresponding panel:

![fullui](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/fullui.png)

### 2.3.1. Getting server scripts from Siebel

Click on an object in the list in a panel, and if the __Default Script Fetching__ setting is `None - always ask`, a dialog box opens in the bottom right corner with three buttons, else one of its first two options happen instead:

- __Yes__: gets and downloads all server scripts for the object (same as the `All scripts` option).
- __Only method names__: gets only the method names (same as the `Only method names` option) as children of the object in the list, which can be downloaded individually by clicking on their names if the __Single File Auto Download__ setting is true, otherwise after a confirmation.
- __No__: closes the dialog box.

A checkmark is displayed in front of each object which has at least one method downloaded, and checkmarks in front of script names indicate which ones are already on disk. 

![getscripts](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/checkmark.png)

Scripts are stored in the first VS Code workspace folder (only one should be open) as javascript or typescript files with `.js` or `.ts` extension depending on the __Local File Extension__ setting, in the following folder structure:

```
ConnectionName\WorkspaceName\ObjectType\ObjectName\MethodName.js
```

![getscripts](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/script.png)

Refer to the [folder structure chapter](#4-folder-structure) for complete folder layout reference.

### 2.3.2. Getting web templates from Siebel

Click on a web template, and depending on the __Single File Auto Download__ setting, the web template gets downloaded instantly or after a confirmation. A checkmark is displayed in front of the web templates if they exist on disk. Web templates are stored in the first VS Code workspace folder (only one should be open) as html files with `.html` extension in the following folder structure:

```
ConnectionName\WorkspaceName\webtemp\WebTemplateName.html
```

![getwts](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/webtemp.png)

Refer to the [folder structure chapter](#4-folder-structure) for complete folder layout reference.


### 2.3.3. Pulling, pushing and comparing scripts/web templates

Three command buttons are shown in top right corner of the VS Code editor when eligible files are open. The downward pointing chevrons pull the object being edited from Siebel, while the upward pointing ones push it to Siebel, and the rectangle with the two-way arrow compares the downloaded object with the ones stored in different Siebel workspaces. Pull and push must be confirmed by dialog box displayed in the bottom right corner.

![pushpullbutton](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/pushpullcomparebutton.png)


- __Pull__: the current file is overwritten from Siebel. 
- __Push__: the object is overwritten in Siebel, and a success message is shown. Pushing is only allowed into workspaces created by the username specified in the connection; it is not permitted into the MAIN or integration workspaces (the button will be hidden in those cases).
- __Compare__: shows a workspace selection at the top of the screen, either all Siebel workspaces if __Get Workspaces From The Siebel REST API__ is enabled, or only the ones present in the connection. After choosing a workspace to compare the current file against, a difference editor is opened, with the object from the choosen Siebel workspace on the left side, and the current file on the right, changes can be reverted in the downloaded one:

![compare](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/compare.png)

If anything goes astray, a message containing the error is displayed. When pushing server scripts, if the file name differs from the contained function name, an error is thrown by the extension, only `(declarations)` is exempt from this check.

New server scripts can be created by making new files in the appropriate folder with the same file name as the future function name, and having .js or .ts extension. Subsequently pushing them to Siebel create them as new server scripts of the Siebel object. This does not work for web templates, an error is thrown if they do not already exist in Siebel.

The object currently being compared from Siebel is saved in a separate file named compare with the same extension as the the file it is compared to, within the compare folder inside the Siebel VS Code workspace.

# 3. Autocompletion and semantic checking

Files index.d.ts and jsconfig.json are created in the Siebel VS Code workspace folder if not present already. The index.d.ts contains type definitions and documentation for Siebel specific constants, objects and interfaces, so the Visual Studio Code has greatly improved autocompletion and semantic checking features. Errors are raised if problems are detected, e.g. using non-existing methods on a given Siebel object.

For the best experience, ensure the following setting is set to true in the Visual Studio Code preferences:

- JavaScript > Suggest > Complete Function Calls

![autocomplete](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/snippetgif.gif)

# 4. Folder structure

Folder structure for the scripts and web templates:

```
Visual Studio Code Workspace folder
├── Connection Name
│   ├── Workspace Name
│   │   ├── service
│   │   │   ├── Business Service Name
│   │   │   │    ├── Service_PreInvokeMethod.ts
│   │   │   │    └── CustomScript1.ts
│   │   │   └── Other Business Service Name
│   │   │        └── CustomScript2.js
│   │   ├── buscomp
│   │   │   └── Business Component Name
│   │   │       ├── Buscomp_PreInvokeMethod.js
│   │   │       └── CustomScript3.js
│   │   ├── applet
│   │   │   └──Applet Name
│   │   │       ├── WebApplet_PreInvokeMethod.ts
│   │   │       └── CustomScript4.ts
│   │   ├── application
│   │   │   └───Application Name
│   │   │       └── CustomScript5.js
│   │   └── webtemp
│   │       └── Custom Web Template.html
│   └── Other Workspace Name
│       ...
├── Other Connection Name
│   └── Another Workspace Name
│        ...
├── compare
│   ├── compare.js
│   ├── compare.ts
│   └── compare.html
├── index.d.ts
└── jsconfig.json
```