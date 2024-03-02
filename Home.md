Siebel Script And Web Template Editor is a Visual Studio Code extension, which enables editing Siebel object server scripts and web templates directly in VS Code, using the Siebel REST API.

# 1. Installation

The Siebel Script And Web Template Editor can be installed from the Visual Studio Code Extensions Marketplace.

Alternatively, it can be installed with the siebelscriptandwebtempeditor-\<VERSION_NUMBER\>.vsix extension file, which can be found in the repository. To install the extension from the .vsix file, run the following command:
```
code --install-extension <DOWNLOAD_PATH>\siebelscriptandwebtempeditor-<VERSION_NUMBER>.vsix
```

The command shall respond with:

```
Extension 'siebelscriptandwebtempeditor-<VERSION_NUMBER>.vsix' was successfully installed.
```

> Some other/warning messages may be displayed, but that's OK as long as the installation is successful.

Start VS Code (or if it was already running, restart it). A new icon will appear in the left sidebar to access the extension's UI:

![icon](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/icon.PNG)

# 2. Usage

**IMPORTANT**: Make sure to open a folder before using the extension. It downloads scripts and other datafiles needed for its operation into this folder. You can name this folder any way you want (in the example below it's named `siebelvscodeworkspace`):

![wsfolder](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/ws.png)

## 2.1. Configuration

After clicking on the extension's icon and you do not have any connections configured yet, the settings for the extension will open:

![settings](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/settings.PNG)
![settings1](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/settings_ext_1.PNG)
![settings2](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/settings_ext_2.PNG)

Currently there are six settings for the extension:
- __Connections__: do not modifiy this in the settings.json, use the dedicated GUIs with the Create/Edit Connections buttons on the Datasource panel. See [Configuring Siebel REST API connections](#211-configuring-siebel-rest-api-connections).
- __Default Connection__: do not modify here, set using the __Default Connection__ checkbox on the dedicated Edit Connection GUI.
- __Default Script Fetching__: default method for fetching server scripts in the tree views when clicking on a Siebel object: 
  - None - always ask: always asks how to fetch (default).
  - Only method names: fetches only the method names of the Siebel object.
  - All scripts: always downloads all scripts of the Siebel object. Already downloaded files will be overwritten!
- __Single File Auto Download__: if this setting is true (default is false), scripts and web templates will be downloaded when clicking on one in the tree view, without asking for permission. Already downloaded files will be overwritten!
- __Local File Extension__: The default file extension for the downloaded server scripts, .js (default) or .ts., if you use explicit types in your eScript scripts, .ts is recommended, else error will be shown for using types in a .js file.
- __Max Page Size__: Number of records to fetch from the Siebel REST API. Can not be greater than the value of the MaximumPageSize parameter of the component EAI Object Manager (default is 100), otherwise Siebel will respond with an error.

### 2.1.1. Configuring Siebel REST API connections

To use the extension, at least one REST Endpoint Connection must be configured. Click on the __New Connection__ button ICON in the Datasource panel. 

Where:
- `Connection Name` is a unique name to identify the connection. It is the name displayed in the extension's UI when selecting the connection. Use something that identifies the connection for you easily, such as SANDBOX, DEV, INT, etc.
- `Siebel REST API Base URI` defines access to the Siebel REST API in the following format: _`https://Server Name:Port/siebel/v1.0`_, where:
  -  `Server Name` is the URL of the Siebel server.
  -  `Port` is the HTTP port where the Siebel listens for connections.
  - e.g. if the Siebel Server URL is _`https://dev.testserver.local`_, and the port is `443`, then it shall be _`https://dev.testserver.local:443/siebel/v1.0`_
- `Username` is the username used to access the Siebel with basic authentication.
- `Password` is the password used to access the Siebel with basic authentication with `Username`.



Use the **Test Connection** button to test if the connection is working, an information message will be shown, or error message if something is not working. Then save with **Save Connection** button, then the panel changes to the Edit Connection GUI, and more settings will appear:

- __Workspaces__: You workspces will be listed here, to add a new fill in its name in the input, then press the Enter key or click __Add__ button. The workspaces have two buttons, the __Set As Default__ will set them to teh default workspace for a connection, the __Delete__ will remove the workspace. For the default connection, the Set As Default button will be inactive and it text content will be Default. Changes in the __Workspaces__ setting are immediately reflected. 
- __Get Workspaces From REST__: if this checkbox is set to true, the workspaces for the connections will be fetched from the Siebel REST API, without manually adding workspaces in the __Workspaces__ setting. In order for this feature to work, This feature needs an integration object imported into Siebel, which can be found in the GitHub repository, under the name [BaseWorkspaceIOB.sif](https://github.com/endoit/siebelScriptsEditor/blob/main/BaseWorkspaceIOB.sif). This integration object makes it possible to get information about workspaces (name, status and who created it) using the Siebel REST API. Then the workspace, into which the integration object was imported should be merged into the MAIN workspace. When using this option, only the workspaces created by the given username and having Checkpointed or Edit-In-Progress statuses will be available. By setting this true, the extensions will tests and responds if the given Siebel connection is eligible for this option
- __Default Connection__: sets the connection to which the extension will default.

You can provide multiple connections, which is useful if you have access to different environments/clients/etc.

When changing any setting from the GUI, the __Save Connection__ button have to be used to save the changes, except for the __Workspaces__ setting. The __Delete Connection__ button will remove the connection after a prompt.

> If there are no valid certificate install for the given Siebel connection, the REST API calls will result in the following error: Error using the Siebel REST API: self signed certificate in certificate chain. The recommended solution is to get and install a valid certificate for the given Siebel endpoint, other possibility is to set the following enviroment variable, __WARNING: THIS IS HIGHLY DISCOURAGED FOR SECURITY REASONS__: 
```
NODE_TLS_REJECT_UNAUTHORIZED = 0
```

## 2.2. User interface

Once a REST Endpoint connection and workspace is configured, the user interface of the extension becomes visible. The UI consists of six different panels, the uppermost is used for selecting the datasource:

![selectds](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/selectds.PNG)

This panel has three buttons in its title bar:
- __New Connection__: opens the New Connection GUI to create a new connection.
- __Edit Connection__: opens the Edit Connection GUI to edit the selected connection, if there are no connections, it will open the New Connection GUI.
- __Open Settings__: opens the Siebel Script Editor extension's settings.

The other five panels display the list of Siebel objects (Business Services, Business Components, Applets, Applications and Web Templates) and for the first four, their respective server scripts.

To get the list of objects, select the connection, the workspace and the desired Siebel object. Start typing the name of the object into the search field, and the objects will be shown in the list.

> Wildcard character `*` can be used in the search bar

![fullui](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/fullui.PNG)


### 2.2.1. Getting server scripts from Siebel

Click on an object and a dialog opens in the bottom right corner with three buttons:

![getscrpopup](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/getscrpopup.PNG)

- __Yes__ gets and downloads all server scripts for the object.
- __Only method names__ gets only the method names. Methods can be downloaded individually by clicking on their names.
- __No__ closes the dialog.

Scripts are downloaded into the first VSCode workspace folder (only one should be open) in the following folder structure:

```
ConnectionName\WorkspaceName\ObjectType\ObjectName\MethodName.js
```

Refer to the [folder structure chapter](#4-folder-structure) for complete folder layout reference.

![getscripts](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/getscripts.PNG)

A checkmark is displayed in front of each object if there is at least one downloaded method. Checkmarks in front of method names indicate which methods are downloaded into the workspace folder:

![checkmark](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/checkmark.PNG)

The scripts are saved as javascript files with `.js` or `.ts` extension, and an `info.json` file is created for each object to store the connection, workspace, siebel object and scripts names. For the individual scripts, the last update from and last push to Siebel timestamp is also stored in `info.json`:

![infojson](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/infojson.PNG)

### 2.2.2. Getting web templates from Siebel

Click on a web template and a dialog opens in the bottom right corner with two buttons:

![getwtpopup](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/getwtpopup.PNG)

- __Yes__ gets and downloads the web template definition.
- __No__ closes the dialog.

Scripts are downloaded into the first VSCode workspace folder (only one should be open) in the following folder structure:

```
ConnectionName\WorkspaceName\webtemp\WebTemplateName.html
```

Refer to the [folder structure chapter](#4-folder-structure) for complete folder layout reference.

![getwts](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/getwts.PNG)

A checkmark is displayed in front of each web template if it is downloaded.

The web template definitions are saved as html files with `.html` extension, and an `info.json` file is created to store the connection name, workspace name and web template names. For the individual web templates, the last update from and last push to Siebel timestamp is also stored in `info.json`:

![infojsonwt](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/infojsonwt.PNG)

### 2.2.3. Refreshing (pulling) and updating (pushing) scripts/web templates

Two command buttons are shown in top right corner of the VS Code editor. The downward pointing arrow downloads (pulls) the script being edited from Siebel, while the upward pointing arrow uploads (pushes) it to Siebel:

![pushpullbutton](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/pushpullbutton.PNG)

Both actions must be confirmed in the dialog displayed in the bottom right corner:

![pull](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/pull.PNG)

![push](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/push.PNG)

The following message is displayed after a successful push:

![pushsucc](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/pushsucc.PNG)

`info.json` is also updated:

![infoup](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/infoup.PNG)

For server scripts, if the script is not found `info.json`, the extension will give the option to create the script as a new method for the Siebel object:

![newmethod](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/newmethod.PNG)

> The name of the file should be the same as the function name, else an error will be thrown by the extension:
![newmethodname](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/newmethodname.PNG)

Possible errors when pushing scripts/web templates to the database:

![perr2](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/perr2.PNG)

![perr3](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/perr3.PNG)

![perr4](https://github.com/endoit/siebelScriptsEditor/blob/main/features/documentation/perr4.PNG)

# 3. Autocompletion and semantic checking

Files index.d.ts and jsconfig.json will be created in the Siebel VSCode workspace folder. The index.d.ts contains type definitions for Siebel specific constants, objects and interfaces, so the Visual Studio Code will have greatly improved autocompletion and semantic checking features. Errors will be raised if problems are detected, e.g. using non-existing methods on a given Siebel object.

For the best experience, ensure the following setting is set to true in the Visual Studio Code preferences:
- JavaScript > Suggest > Complete Function Calls

![autocomplete](https://github.com/endoit/siebelScriptsEditor/blob/main/features/snippetgif.gif)

# 4. Folder structure

Folder structure for the scripts and web templates:
```
Visual Studio Code Workspace folder
├── Connection Name
│   ├── Workspace Name
│   │   ├── service
│   │   │   └── Business Service Name
│   │   │       ├── Service_PreInvokeMethod.js
│   │   │       ├── CustomMethod.js
│   │   │       └── info.json
│   │   ├── buscomp
│   │   │   └── Business Component Name
│   │   │       ├── Buscomp_PreInvokeMethod.js
│   │   │       ├── CustomMethod.js
│   │   │       └── info.json
│   │   ├── applet
│   │   │   └──Applet Name
│   │   │       ├── WebApplet_PreInvokeMethod.js
│   │   │       ├── CustomMethod.js
│   │   │       └── info.json
│   │   ├── application
│   │   │   └───Siebel Application Name
│   │   │       ├── CustomMethod.js
│   │   │       └── info.json
│   │   └── webtemp
│   │       ├── Custom Web Template.html
│   │       └── info.json
│   └── Other Workspace Name
├── Another Connection Name
│    └── Another Workspace Name
│        ...
├── index.d.ts
└── jsconfig.json
```

