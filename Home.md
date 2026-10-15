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

![icon](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/extensionicon.png)

# 2. Configuration

To open the extension, click on its icon in the left sidebar. If no workspace folder is open in the Visual Studio Code, the extension prompts to open one. To use the extension, at least one Siebel Connection must be configured. Click on the __New Connection__ button in the Connection panel, and a dedicated GUI opens:

![settings](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/newconfig.png)

Where:

- __Connection Name__: a unique name to identify the connection. It is the name displayed in the extension's UI when selecting the connection. Use something that identifies the connection for you easily, such as SANDBOX, USER1_DEV, USER2_DEV, etc. This cannot be changed later.
- __Siebel REST API Base URI__: defines access to the Siebel REST API in the following format: _`https://Server Name:Port/siebel/v1.0`_, where:
  - `Server Name` is the URL of the Siebel server.
  - `Port` is the HTTP port where the Siebel listens for connections.
  - e.g. if the Siebel Server URL is _`https://dev.testserver.local`_, and the port is `443`, then it shall be _`https://dev.testserver.local:443/siebel/v1.0`_.
- __Username__: the Siebel username for basic authentication.
- __Password__: the password for `Username`.

Use the __Test Connection__ button to test if the connection is working, an information message is shown if it is ok, or an error message if something is amiss. Then save with the __Save Connection__ button.

- __Script File Extension__: the file extension for the downloaded server scripts, .js (default), .ts or .escript (used by the [Siebel eScript (ST) extension](https://github.com/TitanSystems-DE/TitanSystems.Siebel.VSCode.LanguageExtension)). If you use explicit types in your eScript scripts, .ts is recommended, else errors are shown for using types in a .js file. 
- __Maximum Page Size__: number of records to fetch from the Siebel REST API. Cannot be greater than the value of the MaximumPageSize parameter of the component EAI Object Manager (default is 100, in Siebel and in the extension as well), otherwise Siebel will respond with an error.
- __Get Workspaces From The Siebel REST API__: if this checkbox is set to true, the workspaces for the connection are fetched from the Siebel REST API, without manually adding workspaces with the __New Workspace__ button on the Datasource panel. Only workspaces belonging to the given username and having status either Created, Checkpointed or Edit-In-Progress are available. The extension tests if the connection is eligible, and unchecks the setting if not. There are two possiblities to use this option:

  __Recommended__ (fast and compatible with all Siebel versions):
  -  Download the Base Workspace integration object from the GitHub repository: [BaseWorkspaceIOB.sif](https://github.com/endoit/siebelScriptsEditor/blob/main/BaseWorkspaceIOB.sif), which enables to get information about workspaces (name, status and who created it) through REST.
  - Import the integration object into a workspace in Siebel.
  - Merge it into the workspace used by the EAI Object Manager (typically MAIN).

  __Alternative__ (available from Siebel IP 23.5, but slower):
  - From IP 23.5 onward, you can use dynamic integration objects (no need to import the Base Workspace integration object), but this method may take a few seconds to retrieve workspace data
  - Set the EnableDynamicIOInREST parameter of the EAI Object Manager to true.
    ```
    change param EnableDynamicIOInREST=true for comp EAIObjmgr_enu
    ```
  - In the Inbound REST API Access view, add a new record:
    - Name: Workspace
    - Integration Object: leave it empty (the Base Workspace integration object can be added later for better performance)
    - Grant Access: Y
- __Default Connection__: sets the connection to which the extension defaults.

You can edit any connection by selecting it from the Connection dropdown, then clicking on the __Edit Connection__ button. Multiple connections can be provided, which is useful if you have access to different users/environments/clients/etc. After changing any setting from the GUI, the __Save Connection__ button has to be pressed to save the changes. The __Delete Connection__ button removes the connection after  confirmation.

> If there is no valid certificate installed for a Siebel connection, the REST API calls result in the following error: Error using the Siebel REST API: self signed certificate in certificate chain. The recommended solution is to get and install a valid certificate for the given Siebel endpoint, other possibility is to set the NODE_TLS_REJECT_UNAUTHORIZED environment variable to 0, __WARNING: THIS IS HIGHLY DISCOURAGED FOR SECURITY REASONS__.

# 3. User interface

The UI consists of two different panels, the uppermost is used for selecting the connection and workspace from where the data is shown/fetched, the type of the Siebel object to search for and a search bar:

![selectconnection](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/selectconnection.png)

This panel has four buttons in its title bar:

- __New Workspace__: prompts for a workspace name and creates a new workspace for the selected connection in the extension. The workspace name is validated to ensure it exists in Siebel. The MAIN workspace is available for all connections by default.
- __Refresh__: synchronizes the workspaces with Siebel when the __Get Workspaces From The Siebel REST API__ setting is enabled, which is useful when new workspaces have been created, their status have changed or a connection error has occured.
- __New Connection__: opens the New Connection GUI to create a new connection.
- __Edit Connection__: opens the Edit Connection GUI to edit the selected connection, if there are no connections, it opens the New Connection GUI as well.

The other panel displays a tree view of the root Siebel objects that contain server scripts or web templates: Business Service, Business Component, Applet, Application and Web Template. To retrieve Siebel server scripts or web templates, select a connection, a workspace, and an object type. Then, start typing the name of the desired object in the search field. Wildcard character `*` can be used and is automatically appended to the end of the search string. Matching results are displayed under the corresponding root object:

![Get server scripts](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/getdata.gif "Get server scripts")

Description of the tree item icons and buttons:

__Root objects__

Shows the objects present on disk (by default) or the results of a search when expanded.

![rootbuttons](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/rootbuttons.png)

Icons:

- __White books__: the downloaded items are shown.
- __Green plug__: the online data showing the result of a search is shown.

Buttons:

- __New Business Service__: shown only in editable workspaces, creates a new business service, the extension prompts to search for a project name in Siebel, then after choosing one, the business service name can be entered, which is then created with a `Service_PreInvokeMethod` script. Other objects have to be created in Siebel (Web)Tools.
- __Search In The Downloaded Files__: opens the Visual Studio Code search view, and sets the search folder to the given Siebel root object.
- __Show Files On Disk__: shows and refreshes the items on disk.

__Objects with scripts__

Shows the child items and compares them with Siebel for the given object when expanded.

![objectbuttons](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/objectbuttons.png)

Icons:

- __Green checkmark__: all child items are synchronized with Siebel (or the object has not been expanded).
- __Red plus/minus__: there is at least one child item which differs from or has not been pushed to Siebel.
- __Yellow cloud__: no child item has been downloaded.

Buttons:

- __Pull All__: downloads all server scripts for the object which are not present on disk.
- __New Script__: shown only in editable workspaces, creates a new script, either a custom or one of the predefined scripts for the given object.

__Scripts and web templates__

Clicking on an item will open it, if the item is not present on disk, then it is pulled from Siebel first.

![itembuttons](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/itembuttons.png)

Icons:

- __Green checkmark__: the item is synchronized with Siebel.
- __Red plus/minus__: the item differs from Siebel or was changed.
- __Blue computer__: the item only exists on disk, not in Siebel.
- __Yellow cloud__: the item has not been downloaded yet.

Buttons:

- __Revert__: after confirmation, the script/web template is pulled from Siebel and overwritten on the disk.
- __Compare__: compares the script/web template with the one stored in Siebel in the same workspace, changes can be reverted line-by-line.

__Business Objects__

The Business Object root shows business objects and their business components. You can download components and their fields for autocompletion: click the __Get Business Object Components__ button next to a business object to fetch the component names (fields are not included). To download the fields of a component, click the component name.

![busobjecttreeview](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/busobjectreeview.png)

# 4. Script and web template actions

The following action buttons are shown in top right corner of the VS Code editor when eligible files are open:

![filebuttons](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/filebuttons.png)

- __Push to Siebel__: visible only for scripts in editable workspaces, after confirmation, pushes the currently active file to Siebel to update it. If the file name differs from the contained function name, an error message is shown by the extension, only `(declarations)` is exempt from this check. Pushing is only allowed into development workspaces created by the username specified in the connection; it is not permitted into the MAIN or integration workspaces (Siebel would throw an error).
- __Push all scripts of the current parent object to Siebel__: visible only for scripts in editable workspaces, after confirmation, pushes all scripts of the current parent object to Siebel. If any file name (except `(declarations)`) does not match the name of the function it contains, an error is displayed and no script is pushed.
- __New Script__: creates a new script for the current parent object, same as the __New Script__ button on the tree view.
- __Search in the downloaded scripts of the parent object__: visible only for scripts, searches the downloaded scripts of the current parent object for the selected text or word in the Search view.
- __Compare with Siebel__: compares the downloaded object with its versions in other Siebel workspaces. It shows a workspace selection at the top of the screen, either all Siebel workspaces if __Get Workspaces From The Siebel REST API__ is enabled, or only the ones present in the connection. After choosing a workspace to compare the current file against, a difference editor is opened, with the object from the choosen Siebel workspace on the left side, and the current file on the right, changes can be reverted in the downloaded one line-by-line.
- __Get business objects, components and fields__: parses business object and business component names from the text and shows a quick pick list. Selected business object components and component fields are downloaded for autocompletion.

![Edit, compare and create new server scripts](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/refs/heads/main/features/editcomparecreate.gif "Edit, compare and create new server scripts")

# 5. Autocompletion and semantic checking

Files index.d.ts and jsconfig.json are created in the Siebel VS Code workspace folder if not present already. The index.d.ts contains type definitions and documentation for Siebel specific constants, objects and interfaces, so the Visual Studio Code has greatly improved autocompletion and semantic checking features. Errors are raised if problems are detected, e.g. using non-existing methods on a given Siebel object.

![snippet](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/snippetgif.gif)

For the best experience, ensure the `JS/TS > Suggest: Complete Function Calls` is set to true in the Visual Studio Code settings.

Use JSDoc to get type inference for function parameters:

```javascript
/** 
 * @param {BusComp} bcBusComp 
 * @param {PropertySet} psIn 
 * @param {string} sField
*/
function GetData(bcBusComp, psIn, sField) {
  var sSearch = psIn.GetProperty("SearchSpec");
  bcBusComp.ClearToQuery();
  bcBusComp.SetSearchSpec(sField, sSearch);
  bcBusComp.ExecuteQuery(ForwardOnly);
}
```
The extension can get business objects, business object business components and business component fields for autocompletion (see the __Business Objects__ item in the tree view and the __Get business objects, components and fields__ button above). These are stored per connection, not per workspace, as TypeScript types, and the autocompletion will show them:

![fieldautocomplete](https://raw.githubusercontent.com/endoit/siebelScriptsEditor/main/features/fieldautocomplete.png)