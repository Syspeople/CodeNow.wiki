# CodeNow
The Visual Code Extension for developing on the ServiceNow platform.

This extension aims to provide ServiceNow developers a first class development experience with no configuration required.

- [CodeNow](#CodeNow)
- [Which elements is added?](#Which-elements-is-added)
- [Features](#Features)
- [Get Started](#Get-Started)
- [Additional Extensions](#Additional-Extensions)
  - [Supported Records](#Supported-Records)
  - [Intellisense](#Intellisense)
    - [ServiceNow ServerSide API's](#ServiceNow-ServerSide-APIs)
    - [ServiceNow ClientSide API's](#ServiceNow-ClientSide-APIs)
    - [Angular API's / ServicePortal](#Angular-APIs--ServicePortal)
    - [Additional](#Additional)
  - [Manually Specify Types](#Manually-Specify-Types)
    - [Angular DI classes](#Angular-DI-classes)
    - [Custom Objects created in code.](#Custom-Objects-created-in-code)
    - [Custom object mappings](#Custom-object-mappings)
- [Commands](#Commands)
  - [Connect to ServiceNow](#Connect-to-ServiceNow)
  - [Change Update Set](#Change-Update-Set)
  - [Create Record](#Create-Record)
  - [Create Update Set](#Create-Update-Set)
  - [Create Update Set and set as Current](#Create-Update-Set-and-set-as-Current)
  - [Add Record to Workspace](#Add-Record-to-Workspace)
  - [Open Record in platform](#Open-Record-in-platform)
  - [Open list in platform](#Open-list-in-platform)
  - [Save](#Save)
  - [Update](#Update)
  - [Clear Instance](#Clear-Instance)
  - [Refresh Records](#Refresh-Records)
- [Options](#Options)
  - [uploadOnSave](#uploadOnSave)
  - [addOnOpen](#addOnOpen)
  - [timeout](#timeout)
- [Snippets](#Snippets)
- [Contributors](#Contributors)


# Which elements is added?
We intend support all "code only" functionality in ServiceNow, these elements have first priority.

Low code elements might get added, but _none_ is planned. 

No code elements will not get added to the extension in a way that will allow you to configure them directly from VsCode.

# Features
* Work with multiple ServicNow records.
* Create new ServiceNow Records.
* Automatically saves to your instance.
* Automatically updates from your instance.
* Intellisense for ServiceNow and Angular API's.
* Change update Set.
* Create Update Set.
* Set Parent on created update set.

# Get Started
_Most commands a accessible through the command palette._

1. Connect to an instance using the command: Connect to ServiceNow.

2. Add or Create a record.

3. Start coding. When your changes are saved they are automatically pushed to the instance.

# Additional Extensions
Extensions that go very well with this extension

* [IntelliSense for CSS class names in HTML](https://marketplace.visualstudio.com/items?itemName=Zignd.html-css-class-completion) - for proper css intellisense i HTML.

## Supported Records
Records types currently supported. 

* Angular Providers.
* Fix Scripts.
* Mail Scripts.
* Processors (scripted).
* Script Actions.
* Script Includes.
* Scripted Rest API.
* Service Portal Headers and Footers.
* Service Portal Themes.
* Service Portal Widgets.
* StyleSheets.
* UI Action
* UI Scripts.
* UI Page.
* Validation Scripts.


## Intellisense
Currently there is intellisense for the following API's.

NB: Some API's are not fully documented (Publicly anyways). if you miss a method or attribute please create an issue.

### ServiceNow ServerSide API's
* GlideRecord
* GlideAggregate
* GlideSystem (gs)
* GlideSPScriptable ($sp)
* GlideUser
* GlideAjax
* GlideDateTime
* GlideElement
* GlideElementDescriptor
* GlideSession
* GlideSysAttachment
* GlideEmailOutbound
* TemplatePrinter
* GlideScriptedProcessor (g_processor)
* HttpServletResponse (g_response)
* HttpServletRequest (g_request)
* sn_ws
  * GlideHttpHeader
  * RestMessageV2
  * RestResponseV2
  * RESTAPIRequest
  * RESTAPIRequestBody
  * RESTAPIResponse
  * RESTAPIResponseStream
* sn_ws_err
  * ServiceError
  * BadRequestError
  * NotFoundError
  * NotAcceptableError
  * ConflictError
  * UnsuppotedMediaTypeError
  
### ServiceNow ClientSide API's
* GlideAjax

### Angular API's / ServicePortal
* $http
* $scope
* $q
* $location
* spModal
* spUtil
* controller (angular controller class)

### Additional
To avoid collision between Class names and global variables classes in the declaration is always named using CamelCase.

eg.: 
* $q is $Q
* $http is $Http


## Manually Specify Types
Occassionally it is required to manually specify a type in order for Vs Code to properly identify class and provide intellisense.

### Angular DI classes
use jsdoc notation to specify a type to make it available in scope.
```javascript
/**
 * @param {$Scope} $scope 
 * @param {$Http} $http 
 */
function ($scope, $http)
{
    var c = this;
}
```

### Custom Objects created in code.
Use JsDoc notation to autocomplete on custom object mappings declared and used in code. 
```javascript
/**
 * @type {SpModalOptions}
 */
var opt = {
    widget: "widget-form", widgetInput: {}
};

spModal.open(opt).then(function (res)
{
    console.log("modal end");
});
```


### Custom object mappings
You can use JsDoc to provide intellisense for custom objects mappings created by yourself or others. see param:arrVariables

```javascript
/**
	 * 
	 * @param {Array<{value:string,display_value:string}>} arrVariables 
	 * @param {String} stringVarName 
	 */
	function getReqVarValue(arrVariables, stringVarName)
	{
		for (var index in arrVariables)
		{
			var variable = arrVariables[index];
			if (variable.name === stringVarName)
			{
				return {
					value: variable.value,
					displayValue: variable.display_value
				}
			}
		}
	}

```

# Commands

## Connect to ServiceNow
URL: instanceurl, excluding _.service-now.com_.

Username: username of the user using the extension.

Password: password for the user.

if the workspace is already associated with a ServiceNow instance only the password is required.

**NB: only Basic auth is supported**


## Change Update Set
Choose an active UpdateSet and set it as your working update set. Only in progress and global scoped update sets are currently available.

**IMPORTANT** Update set changes do not apply to active sessions. Be sure to validate your update set in your browser if working in the web UI and in VsCode at the same time.

The extension will automatically use the previuosly selected update set. if it has been closed, default is selected. 

## Create Record
Creates a new record and adds it to the workspace. 
You will be prompted for information such as type and name. 

**AVOID** spaces in names not all record types support it. 

## Create Update Set
Lets you create a new update set. 

It can be chosen if a parent update set should be added.

## Create Update Set and set as Current
Lets you create a new update set and sets it as the current update set.

It can be chosen if a parent update set should be added.

## Add Record to Workspace
Imports a script include into the workspace for edit.

Read only and restricted script includes is not available.

## Open Record in platform
Right click a record to open it in the platform. 

## Open list in platform
Right click a record to open the associated list.

## Save
Right click a record to force save the version currently in VsCode.

**This will force the local to be saved on instance**

## Update
Right click a record to force download the latest version into VsCode.

**This will overwrite the local file**

## Clear Instance
Clear workspace data. eg. cached records, urls, username.

Make sure to reconnect to ServiceNow and refresh records or reload vscode.

## Refresh Records
Reloads caches records from you instance.

If you are missing a script in the list when trying to load one use this command to retreive all from instance.

# Options
## uploadOnSave
Enable or disable automatic upload on save. If a newer version exists on the instance the save is aborted.

default: true

## addOnOpen
Enable or disable automatic import on document open. Only applied if newer version exists on instance.

default: true

## timeout
Sets the http client timeout in milliseconds. Useful if stuck on a slow connection. 

default: 3000

# Snippets
 [Here](/snippets.md) is a list of avaiable snippets.


# Contributors
 [ambsoerensen](https://github.com/ambsoerensen)

 [CGraabaek](https://github.com/CGraabaek)

 #### How to contribute
 [Here](/contribution.md) is a contribution guide, outlining the steps to be taken to contribute to this project.
 
