The Default JavaScript Native Extensions API
============================================

## Table of Contents
* [Events](#events)
	* [onAddURLs](#onaddurls)
	* [onMenuCommand](#onmenucommand)
	* [onTouchBarAction](#ontouchbaraction)
	* [onFileChanged](#onfilechanged)
	* [onCustomURL](#oncustomurl)
	* [onAppTerminating](#onappterminating)
* [App Life Cycle](#app-life-cycle)
	* [quit](#quit)
* [Menus, TouchBar](#menus-touchbar)
	* [createMenu](#createmenu)
	* [removeMenuItem](#removemenuitem)
	* [setMenuItemStatuses](#setmenuitemstatuses)
	* [createContextMenu](#createcontextmenu)
	* [showContextMenu](#showcontextmenu)
	* [createTouchBar](#createtouchbar)
* [Windows](#windows)
	* [setWindowSize](#setwindowsize)
	* [setMinimumWindowSize](#setminimumwindowsize)
	* [bringWindowToFront](#bringwindowtofront)
	* [displayNotification](#displaynotification)
	* [requestUserAttention](#requestuserattention)
* [Clipboard, Drag&Drop](#clipboard-drag-drop)
	* [copyToClipboard](#copytoclipboard)
	* [beginDragFile](#begindragfile)
* [Browsers](#browsers)
	* [getBrowsers](#getbrowsers)
	* [getDefaultBrowser](#getdefaultbrowser)
	* [getBrowserForUserAgent](#getbrowserforuseragent)
	* [openURL](#openurl)
	* [openURLWithBrowser](#openurlwithbrowser)
* [File System](#file-system)
	* [getHomeDirectory](#gethomedirectory)
	* [getTemporaryDirectory](#gettemporarydirectory)
	* [showSaveFileDialog](#showsavefiledialog)
	* [showOpenFileDialog](#showopenfiledialog)
	* [showOpenDirectoryDialog](#showopendirectorydialog)
	* [showOpenFileOrDirectoryDialog](#showopenfileordirectorydialog)
	* [showInFileManager](#showinfilemanager)
	* [readFile](#readfile)
	* [writeFile](#writefile)
	* [moveFile](#movefile)
	* [copyFile](#copyfile)
	* [deleteFiles](#deletefiles)
	* [makeDirectory](#makedirectory)
	* [readDirectory](#readdirectory)
	* [existsFile](#existsfile)
	* [isDirectory](#isdirectory)
	* [stat](#stat)
	* [startWatchingFiles](#startwatchingfiles)
	* [stopWatchingFiles](#stopwatchingfiles)
	* [getApplicationResourcesDirectory](#getapplicationresourcesdirectory)
	* [startAccessingPath](#startaccessingpath)
	* [stopAccessingPath](#stopaccessingpath)
* [Images](#images)
	* [convertImage](#convertimage)
	* [getPageImageForURL](#getpageimageforurl)
* [Processes](#processes)
	* [startProcess](#startprocess)
* [URLs](#urls)
	* [getDroppedURLs](#getdroppedulrs)
	* [getCustomURLs](#getcustomurls)
* [Networking](#networking)
	* [getComputerName](#getcomputername)
	* [getNetworkIPs](#getnetworkips)
	* [getMACAddress](#getmacaddress)
	* [getProxyForURL](#getproxyforurl)
	* [ajax](#ajax)
* [Preferences, Updater, Licensing](#preferences-updater-licensing)
	* [loadPreferences](#loadpreferences)
	* [storePreferences](#storepreferences)
	* [getUpdaterSettings](#getupdatersettings)
	* [setUpdaterSettings](#setupdatersettings)
	* [checkForUpdates](#checkforupdates)
	* [getLicenseData](#getlicensedata)
	* [deactivateLicense](#deactivatelicense)
* [Data Structures](#data-structures)
	* [EFileChangeAction](#efilechangeaction)
	* [EOutputStreamType](#eoutputstreamtype)
	* [IAJAXOptions](#iajaxoptions)
	* [IBrowser](#ibrowser)
	* [IFileChange](#ifilechange)
	* [IFileDialogOptions](#ifiledialogoptions)
	* [ILicenseData](#ilicensedata)
	* [IMenuItem](#imenuitem)
	* [IMenuItemFlags](#imenuitemflags)
	* [IOutputStreamData](#ioutputstreamdata)
	* [IPath](#ipath)
	* [IProxyConfig](#iproxyconfig)
	* [IReadFileOptions](#ireadfileoptions)
	* [ISize](#isize)
	* [IStat](#istat)
	* [ITouchBarItem](#itouchbaritem)
	* [IUpdaterSettings](#iupdatersettings)
	* [IUserAgent](#iuseragent)
	* [IWriteFileOptions](#iwritefileoptions)

## Events

#### onAddURLs
```typescript
app.onAddURLs: (callback: (urls: IPath[]) => void) => void;
```

The callback function will be invoked when files or URLs are dropped on the dock icon.

|Parameter|Description|
|---|---|
|callback|Function called with the files or URLs dropped on the dock icon as argument.|

---

#### onMenuCommand
```typescript
app.onMenuCommand: (callback: (commandId: string) => void) => void;
```

The callback function will be invoked when a menu item in the native
application menu is clicked.
		 
|Parameter|Description|
|---|---|
|callback|Function called with the commandId of the menu item that was selected. The commandId corresponds to the one passed in the [IMenuItem](#imenuitem) structure to the [createMenu](#createmenu) function.|

---

#### onTouchBarAction
```typescript
onTouchBarAction: (callback: (id: string) => void) => void;
```

Mac with TouchBar only.

The callback function will be invoked when a TouchBar button was pressed.

|Parameter|Description|
|---|---|
|callback|Function called with the ID of the TouchBar button, which was passed in the [ITouchBarItem](#itouchbaritem) structure to the [createTouchBar](#createtouchbar) function.

---

#### onFileChanged
```typescript
app.onFileChanged: (callback: (fileChanges: IFileChange[]) => void) => void;
```

The callback function will be called when file watching has been
started (using [startWatchingFiles](#startwatchingfiles)) on a directory, and a file in that directory has changed.
		 
|Parameter|Description|
|---|---|
|callback|Function called with an array of [IFileChange](#ifilechange) objects, each of which identifies a file that has changed (was deleted or modified).|

---

#### onCustomURL
```typescript
app.onCustomURL: (callback: (url: string) => void) => void;
```

The callback function will be called when the user clicked a URL
with a custom protocol handled by your Zephyros app.
         
|Parameter|Description|
|---|---|
|callback|Function called a custom protocol URL was clicked with the URL as argument.|

---

#### onAppTerminating
```typescript
app.onAppTerminating: (callback: () => void|boolean) => void;
```

The callback function will be invoked when the app is about to terminate.
		 
|Parameter|Description|
|---|---|
|callback|Function called when the app is about to terminate. It doesn't receive any arguments. If a callback added via "onAppTerminating" returns ```false``` (or some falsy value other than ```undefined```) the termination process of the app is canceled.|


## Functions
### App Life Cycle

```typescript
app.quit: () => void;
```

Terminates the app.

### Menus, TouchBar

#### createMenu
```typescript
app.createMenu: (menuItems: IMenuItem[]) => void;
```

Creates the application menu.
         
|Parameter|Description|
|---|---|
|menuItems|An array of (possibly nested) [IMenuItem](#imenuitem)s defining the application menu.|

---

#### removeMenuItem
```typescript
app.removeMenuItem: (commandId: string) => void;
```

Removes the menu item with command ID "commandId" from the application menu.
         
|Parameter|Description|
|---|---|
|commandId|The command ID of the menu item to remove from the application menu.|

---

#### setMenuItemStatuses
```typescript
app.setMenuItemStatuses: (items: IMenuItemFlags) => void;
```

Call this function to enable/disable or check/uncheck menu items of the application's native menu bar.

|Parameter|Description|
|---|---|
|items|An [IMenuItemFlags](#imenuitemflags) object defining which menu items' states to modify. ```items``` is basically a hash with the menu items' IDs as keys and bitwise OR combination of the constants <ul><li>```ENABLED = 1```</li><li>```CHECKED = 2```</li></ul> as values (i.e., a value of 0 means disabled and unchecked, 1 means enabled and unchecked, 2 is disabled and checked, 3 is enabled and checked).|

---

#### createContextMenu
```typescript
app.createContextMenu: (
	menuItems: IMenuItem[],
	callback: (menuHandle: string) => void
) => void;
```

createContextMenu creates a new context menu and returns an opaque handle in the callback function once it is created. This handle is passed to [showContextMenu](#showcontextmenu) to display the context menu.
		 
|Parameter|Description|
|---|---|
|menuItems|An array of menu items ([IMenuItem](#imenuitem) objects) making up the context menu.|
|callback|Callback called with an opaque menu handle to be passed to a subsequent call to [showContextMenu](#showcontextmenu).|

---

#### createTouchBar
```typescript
app.createTouchBar: (touchBarItems: ITouchBarItem[]) => void;
```

On Mac with TouchBar: sets the current TouchBar.
		 
|Parameter|Description|
|---|---|
|touchBarItems |An array of TouchBar items ([ITouchBarItem](#itouchbaritem) objects) making up the TouchBar.|

### Windows

#### setWindowSize
```typescript
app.setWindowSize: (
	size: ISize,
	callback?: (newSize: ISize) => void
) => void;
```

Sets the size of the app's window.

|Parameter|Description|
|---|---|
|size|The new size of the window.|
|callback|Callback called as soon as the window was resized. Mac OS X uses an animation to resize the window; the callback will be called as soon as the animation is complete. On Windows, the callback is called immediately (resizing doesn't animate). The callback is passed the new, actual size of the window.|

---

#### setMinimumWindowSize
```typescript
app.setMinimumWindowSize: (size: ISize) => void;
```

Sets the minimum window size. The user won't be able to resize the app's window below the specified size.

|Parameter|Description|
|---|---|
|size|The minimum window size.|

---

#### bringWindowToFront
```typescript
app.bringWindowToFront: () => void;
```
Brings the application window to the front.

(Note that Windows prevents windows from stealing the focus. Instead, the icon corresponding to the window will start blinking.)

---

#### displayNotification
```typescript
app.displayNotification: (title: string, details: string) => void;
```

Displays a OS notification with a title and a message.
On Mac, the notification will appear at the top right corner of the
screen, on Windows it will appear at the taskbar notification area.

|Parameter|Description|
|---|---|
|title|The title of the notification.|
|details|The message of the notification.|

---

#### requestUserAttention
```typescript
app.requestUserAttention: () => void;
```

Generates a visual cue to request the user's attention.
On Mac, the icon in the dock will bounce; on Windows the icon in the
task bar will flash.


### Cliboard, Drag&Drop

#### copyToClipboard
```typescript
app.copyToClipboard: (text: string) => void;
```

Copies the text ```text``` to the clipboard.

|Parameter|Description|
|---|---|
|text|The text to copy to the clipboard.|

---

#### beginDragFile
```typescript
beginDragFile: (
	path: IPath,
	x: number,
	y: number,
	callback: (isDragSuccessful: boolean, dragResult: number) => void
) => void;
```

Initiates a file drag with a file located at ```path``` from the
mouse coordinates (x, y).
The file will be copied to the drag destination in the file manager
or uploaded in a browser, etc.
The drag should be initiated from within a "mousedown" event handler.

The callback is invoked once the drag&drop operation has been
competed or canceled.
        
|Parameter|Description|
|---|---|
|path|An [IPath](#ipath) object representing the path to the file being dragged.|
|x|The x coordinate where the drag starts.|
|y|The y coordinate where the drag starts.|
|callback|The callback is invoked once the drag&drop operation has been competed or canceled.<br>In the former case, the first argument to the callback is ```true```, and ```false``` in the latter or if an error occurred.<br>The second argument identifies the nature of the drop 

### Browsers

#### getBrowsers
```typescript
app.getBrowsers: (callback: (browsers: IBrowser[]) => void) => void;
```

Finds all browsers installed on the system and calls ```callback``` with the result.

|Parameter|Description|
|---|---|
|callback|Callback invoked with the result, an array of [IBrowser](#ibrowser) objects.|

---

#### getDefaultBrowser
```typescript
app.getDefaultBrowser: (callback: (browser: IBrowser) => void) => void;
```

Finds the default browser installed on the system.

|Parameter|Description|
|---|---|
|callback|Callback invoked with an [IBrowser](#ibrowser) object as argument representing the default browser.|

---

#### getBrowserForUserAgent
```typescript
app.getBrowserForUserAgent: (
	userAgent: IUserAgent,
	callback: (browser: IBrowser) => void
) => void;
```

Tries to determine the browser (represented by an [IBrowser](#ibrowser) object) corresponding to the user agent ```userAgent```.

|Parameter|Description|
|---|---|
|userAgent|An [IUserAgent](#iuseragent) object with information about the user agent.|
|callback|Callback invoked with the browser found, identified by an [IBrowser](#ibrowser) object, for the user agent ```userAgent``` or ```null``` if no locally installed browser for that user agent could be found.|

---

#### openURL
```typescript
app.openURL: (url: string) => void;
```

Opens the URL ```url``` in the default browser. 

|Parameter|Description|
|---|---|
|url|The URL to open.|

---

#### openURLWithBrowser
```typescript
app.openURL: (url: string, browser: IBrowser) => void;
```

Opens the URL ```url``` in the browser referenced by ```browser```. 

|Parameter|Description|
|---|---|
|url|The URL to open.|
|browser|An [IBrowser](#ibrowser) object (which can be retrieved by calling [getBrowsers](#getbrowsers) or [getDefaultBrowser](#getdefaultbrowser)) representing the browser in which the URL will be opened.|

---

### File System

#### getHomeDirectory
```typescript
app.getHomeDirectory: (callback: (path: IPath) => void) => void;
```

Retrieves the path to the user's home directory.

|Parameter|Description|
|---|---|
|callback|Callback called with the path (an [IPath](#ipath) object) to the user's home directory.|

---

#### getTemporaryDirectory
```typescript
app.getTemporaryDirectory: (callback: (path: IPath) => void) => void;
```

Retrieves the path to the temporary directory on the system.

|Parameter|Description|
|---|---|
|callback|Callback called with the path (an [IPath](#ipath) object) to the temporary directory.|

---

#### showSaveFileDialog
```typescript
app.showSaveFileDialog: (
	options: IFileDialogOptions,
	callback: (path: IPath) => void
) => void;
```

Shows the OS dialog to save a file.

|Parameter|Description|
|---|---|
|options|Configuration options for the dialog.|
|callback|Callback invoked when the user entered a filename to safe. The file is passed as an [IPath](#ipath) object to the callback. ```null``` is passed if the dialog was canceled by the user.|

---

#### showOpenFileDialog
```typescript
app.showOpenFileDialog: (
	options: IFileDialogOptions,
	callback: (path: IPath) => void
) => void;
```

Shows the OS dialog to open an existing file.

|Parameter|Description|
|---|---|
|options|Configuration options for the dialog.|
|callback|Callback invoked when the user selected a file to open. The file is passed as an [IPath](#ipath) object to the callback. If the user canceled the dialog, null is passed to the callback.|

#### showOpenDirectoryDialog
```typescript
app.showOpenDirectoryDialog: (
	options: IFileDialogOptions,
	callback: (path: IPath) => void
) => void;
```

Shows the OS dialog to select a directory.

|Parameter|Description|
|---|---|
|options|Configuration options for the dialog.|
|callback|Callback invoked with the directory selected by the user as an [IPath](#ipath) object. If the dialog was canceled, ```null``` is passed.|

---

#### showOpenFileOrDirectoryDialog
```typescript
app.showOpenFileOrDirectoryDialog: (
	options: IFileDialogOptions,
	callback: (path: IPath) => void
) => void;
```

Shows a dialog allowing to select either a file or a directory.

|Parameter|Description|
|---|---|
|options|Configuration options for the dialog.|
|callback|Callback invoked when a file or a directory was selected by the user. The path to the file or directory is passed as an [IPath](#ipath) object to the callback, or ```null``` if the dialog was canceled.|

---

#### showInFileManager
```typescript
app.showInFileManager: (path: IPath) => void;
```

Reveals the file or directory at ```path``` in the file manager (Finder on Mac OS X or Exporer in Windows).

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) to the directory or file to reveal.|

---

#### readFile
```typescript
app.readFile: (
	path: IPath,
	options: IReadFileOptions,
	callback: (err: Error, contents: string) => void
) => void;
```

Reads the contents of the file at ```path```.

**Note**: if provided in the path, the function starts and stops
accessing a security scoped resource on Mac OS X, so there is no
need to call [startAccessingPath](#startaccessingpath) prior to calling this function.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) identifying the file to read.|
|options|Options (an [IReadFileOptions](#ireadfileoptions) object) specifying how to read the file.|
|callback|Callback invoked with an error object and the contents of the file as a string. If no error occurred, ```err``` is ```null```.|

---

#### writeFile
```typescript
app.writeFile: (
	path: IPath,
	contents: string,
	options: IWriteFileOptions,
	callback: (err: Error) => void
) => void;
```

Writes ```contents``` to a text file located at ```path```.

|Parameter|Description|
|---|---|
|path|The location of the file to write, an [IPath](#ipath) object.|
|contents|The contents to write to the file.|
|options|Options (an [IWriteFileOptions](#iwritefileoptions) object) specifying how to write the file.|
|callback|Callback invoked when the operation has completed and providing an error object in case an error occurred. If no error occurred, ```err``` is ```null```.|

---

#### moveFile
```typescript
app.moveFile: (
	oldPath: IPath,
	newPath: IPath,
	callback: (err: Error) => void
) => void;
```

Moves the file at ```oldPath``` to ```newPath```.

|Parameter|Description|
|---|---|
|oldPath|The path, an [IPath](#ipath) object, of the file to move.|
|newPath|The destination path of the file.|
|callback|Callback invoked when the operation has completed and providing an error object in case an error occurred. If no error occurred, ```err``` is ```null```.|

---

#### copyFile
```typescript
app.copyFile: (
	source: IPath,
	destination: IPath,
	callback: (err: Error) => void
) => void;
```

Copies the file at ```source``` to ```destination```.

|Parameter|Description|
|---|---|
|source|The path, an [IPath](#ipath) object, of the file to copy.|
|destination|The destination path of the file.|
|callback|Callback invoked when the operation has completed and providing an error object in case an error occurred. If no error occurred, ```err``` is ```null```.|

---

#### deleteFiles
```typescript
app.deleteFiles: (
	path: IPath,
	relativeFilenames: string,
	callback?: (err: Error) => void
) => void;
```

Deletes all the files described by ```path```. The file part of ```path``` can contain wildcards (\*, ?).

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) of the files to delete. The last path component can contain wildcard characters (\*, ?) to identify multiple files.|
|relativeFilenames|Optionally, you can specify the file name(s), which are treated relatively to ```path```. Can contain wildcard characters (\*, ?).|
|callback|Callback invoked when the operation has completed and providing an error object in case an error occurred.|
---

#### makeDirectory
```typescript
app.makeDirectory: (
	path: IPath,
	callback: (err: Error) => void
) => void;
```

Creates a directory. The directory is created recursively, i.e., all
the directories along the path are created if they don't exist yet.

|Parameter|Description|
|---|---|
|path|The absolute path (an [IPath](#ipath) object) to the directory to create.|
|callback|Callback called when the directory was created or an error occurred during creation.|

---

#### readDirectory
```typescript
app.readDirectory: (
	path: IPath,
	callback: (err: Error, files: IPath[]) => void
) => void;
```

Lists all the files in the directory ```path```.
```path``` can contain wildcards to match specific files only.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) to the directory; can contain wildcards (\*, ?).|
|callback|The callback invoked with an error object and the array of [IPath](#ipath) objects matching the query.|

---

#### existsFile
```typescript
app.existsFile: (
	path: IPath,
	callback: (exists: boolean) => void
) => void;
```

Determines if the file at path exists.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) of the file to test.|
|callback|Callback invoked with a boolean flag indicating if the file exists.|

---

#### isDirectory
```typescript
app.isDirectory: (
	path: IPath,
	callback: (isDir: boolean) => void
) => void;
```

Checks if the path at ```path``` is a directory.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) to check.|
|callback|Callback invoked with the result, a boolean specifying if the node at ```path``` is a directory (if it exists at all).|

---

#### stat
```typescript
app.stat: (
	path: IPath,
	callback: (info: IStat) => void
) => void;
```

Retrieves information about the file or directory at ```path```.

|Parameter|Description|
|---|---|
|path|The path of the file or directory (an [IPath](#ipath) object) about which to retrieve information.|
|callback|The callback invoked with an [IStat](#istat) object holding information (if ```path``` is a file or directory, file size, creation and modification time).|

---

#### startWatchingFiles
```typescript
app.startWatchingFiles: (path: IPath, extensions: string[]) => void;
```

Starts watching the files in the directory at ```path``` and its sub-
directories for file changes (creations, removals, modifications).

After calling this function, any file changes will be reported to
the event listeners added to the [onFileChanged](#onfilechanged) event.
To stop watching, call [stopWatchingFiles](#stopwatchingfiles).

The changes can be filtered by file extension. If the ```extensions```
array is not empty, only the files having one of the file extensions
in the ```extensions``` array are reported. The extensions in the
array have to start with a dot ".".

Only one directory can be watched at a time.
If this function is called while file watching is already active,
the previous directory will no longer be watched.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) to the directory to be watched for file changes.|
|extensions|An array of file extensions starting with a dot ".". Only changes to files matching the extensions in this array will be reported. If the array is empty, all files are watched.|

---

#### stopWatchingFiles
```typescript
app.stopWatchingFiles: () => void;
```

Stops file watching which was previously started by calling [startWatchingFiles](#startwatchingfiles).

---

#### getApplicationResourcesDirectory
```typescript
app.getApplicationResourcesDirectory: (callback: (path: IPath) => void) => void;
```

Retrieves the path to the directory containing the app's resources.
On Mac, this is the "Resources" directory within the app bundle.
On Windows, this is the directory "res" at the location of the app's
executable.

|Parameter|Description|
|---|---|
|callback|Callback called with the app's resources path (an [IPath](#ipath) object).|

---

#### startAccessingPath
```typescript
app.startAccessingPath: (
	path: IPath,
	callback: (success: boolean) => void
) => void;
```

Call this function to start accessing a file resource (a "security
scoped resource") – used for accessing files in sandboxed mode on
Mac OS X. When done with the actual file operation, make sure to
call [stopAccessingPath](#stopaccessingpath).

**Note**: [readFile](#readfile) and [writeFile](#writefile) do this already, so there is no need to call this function prior to calling these functions.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) of the file or directory to access.|
|callback|Callback invoked when it is safe to access the file specified in ```path``` or if an error occurred granting access rights.|

---

#### stopAccessingPath
```typescript
app.stopAccessingPath: (path: IPath) => void;
```

Call this function to stop accessing a file resource (a "security
scoped resource"), i.e., after you're done with a file operation.

|Parameter|Description|
|---|---|
|path|The path (an [IPath](#ipath) object) of the file or directory that was accessed.|

### Images

#### convertImage
**Only available on macOS.**

```typescript
app.convertImage: (
	base64ImageData: string,
	callback: (base64PNG: string) => void
) => void;
```

Converts any base64-encoded image data to a base64-encoded PNG to
convert any image format known to Mac to a PNG (displayable in the
web content of the app).

|Parameter|Description|
|---|---|
|base64ImageData|The image as a base64-encoded string to convert to the PNG format.|
|callback|Callback called with the data URI of the converted image.|

---

#### getPageImageForURL
```typescript
app.getPageImageForURL: (
	url: string, 
	width: number,
	callback: (imageData: string) => void
) => void;
```

Retrieves an image (screenshot) for the webpage at the URL ```url``` and returns the image as a base64-encoded PNG.

|Parameter|Description|
|---|---|
|url|The URL which to load and to take a screenshot of.|
|width|The width of the image. The height will be adjusted automatically to create an image with a 4:3 aspect ratio.|
|callback|Callback called with a data URI of the web page's image.|

### Processes

#### startProcess
```typescript
app.startProcess: (
	executablePath: string, 
	args: string[], 
	cwd: string, 
	callback: (err: Error, exitCode: number, output: IOutputStreamData[]) => void
) => void;
```

Starts the process with path ```executablePath``` and arguments ```args```
in the directory ```cwd```.
The callback is invoked as soon as the process has terminated.

Performs globbing on executablePath, so e.g.,
"~/.gem/ruby/*\bin/sass" will resolve to something like
"/Users/myusername/.gem/ruby/2.0.0/bin/sass".

|Parameter|Description|
|---|---|
|executablePath|The path to the executable.|
|args|The command line arguments to the executable.|
|cwd|The current working directory for the executable.|
|callback|Callback called when the process launched has terminated. The callback is passed an error object (```null``` if there was no error), the exit code of the process, and an array of [IOutputStreamData](#ioutputstreamdata) objects containing the contents of stdout and stderr. If there was an error, both ```exitCode``` and ```output``` are ```null```.|

### URLs

#### getDroppedURLs
```typescript
app.getDroppedURLs: (callback: (paths: IPath[]) => void) => void;
```

Call this function after a drop event has occurred on the document.body
to get the paths to the dropped files and URLs.

|Parameter|Description|
|---|---|
|callback|Callback invoked with an array of [IPath](#ipath) objects containing the paths and URLs which were dropped onto the app.|

---

#### getCustomURLs
```typescript
app.getCustomURLs: () => void;
```

Call this function to get the custom URLs that were passed when the
app was started (if any). If any URLs were passed, the event
handlers registered with [onCustomURL](#oncustomurl) will be invoked.

For more information, see [Opening Custom URL Schemes](https://github.com/vnmc/zephyros/wiki/Opening-Custom-URL-Schemes).

### Networking

#### getComputerName
```typescript
app.getComputerName: (callback: (computerName: string) => void) => void;
```

Retrieves the name of the computer on which the app is run.

|Parameter|Description|
|---|---|
|callback|Callback called with the computer name as argument.|

---

### Networking

#### getNetworkIPs
```typescript
app.getNetworkIPs: (callback: (ips: string[]) => void) => void;
```

Retrieves the IPv4 addresses of all network adapters of the computer.

|Parameter|Description|
|---|---|
|callback|Callback called with an array of IPv4 addresses.|

---

#### getMACAddress
```typescript
app.getMACAddress: (callback: (macAddress: string) => void) => void;
```

Retrieves the MAC address of the main network interface on the computer.

|Parameter|Description|
|---|---|
|callback|Callback invoked with the MAC address of the computer's main network adapter.|

---

#### getProxyForURL
```typescript
app.getProxyForURL: (
	url: string,
	callback: (proxyConfig: IProxyConfig) => void
) => void;
```

Queries the system for a proxy URL to be used when accessing the URL ```url```.

|Parameter|Description|
|---|---|
|url|The URL for which to obtain the system's proxy configuration.|
|callback|The system's proxy configuration, an [IProxyConfig](#iproxyconfig) object.|

---

#### ajax
```typescript
app.ajax: (options: IAJAXOptions) => void;
```

jQuery-compatible ajax method that can be used for cross-domain
requests (only available in the macOS WebView version of
Zephyros since no XHR requests are supported from within the web view; XHR requests are supported in the CEF versions of Zephyros).

|Parameter|Description|
|---|---|
|options|An [IAJAXOptions](#iajaxoptions) object, cf. http://api.jquery.com/jquery.ajax/|

### Preferences, Updater, Licensing

#### loadPreferences
```typescript
app.loadPreferences: (
	key: string,
	callback: (preferences: any) => void
) => void;
```

Loads application preferences (any JSON data, which have previously been stored using [storePreferences](#storepreferences)).

* On Mac, the preferences are saved in the file ~/Library/Preferences/{app-bundle-id}.plist.
* On Windows, the preferences are written to the registry under the key HKCU\{reg-key}, where {reg-key} is the key you set using ```Zephyros::SetWindowsInfo``` in the native app.

|Parameter|Description|
|---|---|
|key|A key under which to store the preferences. The key enables you to store different sets of preferences.|
|callback|Callback invoked with the data once they have been loaded.|

---

#### storePreferences
```typescript
app.storePreferences: (key: string, preferences: any) => void;
```

Stores application preferences.

* On Mac, the preferences are saved in the file ~/Library/Preferences/{app-bundle-id}.plist.
* On Windows, the preferences are written to the registry under the key HKCU\{reg-key}, where {reg-key} is the key you set using ```Zephyros::SetWindowsInfo``` in the native app.

|Parameter|Description|
|---|---|
|key|A key under which to store the preferences. The key enables you to store different sets of preferences.|
|preferences|The preferences to store. Can be an arbitrary JSON object.|

---

#### getUpdaterSettings
```typescript
app.getUpdaterSettings: (callback: (settings: IUpdaterSettings) => void) => void;
```

Loads the settings for the in-app updater.

|Parameter|Description|
|---|---|
|callback|Callback function called with an [IUpdaterSettings](#iupdatersettings) object.|

---

#### setUpdaterSettings
```typescript
app.setUpdaterSettings: (settings: IUpdaterSettings) => void;
```

Saves the settings for the in-app updater.

|Parameter|Description|
|---|---|
|settings|The [IUpdaterSettings](#iupdatersettings) object containing the updater settings.|

---

#### checkForUpdates
```typescript
app. checkForUpdates: () => void;
```

Makes the in-app updater look for updates.

---

#### getLicenseData
```typescript
app.getLicenseData: (callback: (data: ILicenseData) => void) => void;
```

Retrieves an [ILicenseData](#ilicensedata) object with information about the license used for the activation of the app.
If the app was configured not to use licensing, ```null``` is returned.
If the app wasn't activated yet by the user, all the fields of
```data``` passed to the callback will be empty strings.

**Note**: This function is not available in the AppStore version of Zephyros.

|Parameter|Description|
|---|---|
|callback|Callback invoked with the license data (an [ILicenseData](#ilicensedata) object) or ```null``` if no licensing is used in the app.|

---

#### deactivateLicense
```typescript
app.deactivateLicense: () => void;
```

Revokes the app activation by removing the licensing information on the computer running the app.

**Note**: This function is not available in the AppStore version of Zephyros.


## Data Structures

### Enums

#### EFileChangeAction
```typescript
enum EFileChangeAction
{
    FILE_MODIFIED = 0,
    FILE_DELETED = 1
}
```

---

#### EOutputStreamType
```typescript
enum EOutputStreamType
{
    STDOUT = 0,
    STDERR = 2
}
```

---

### Interfaces

#### IAJAXOptions
```typescript
interface IAJAXOptions
{
    type: string;
    url: string;
    dataType: string;
    success: (data: any, contentType: string) => void;
    error: (data: any) => void;
}
```

|Property|Description|
|---|---|
|type||
|url|The URL to which the request is made.|
|dataType||
|success|Function invoked when the request terminated successfully.|
|error|Function invoked when there was an error during the request.|

---

#### IBrowser
```typescript
interface IBrowser
{
    name: string;
    version: string;
    id: string;
    image: string;
    isDefaultBrowser: boolean;
    statusCode: number;
}
```

|Property|Description|
|---|---|
|name|The display name of the browser.|
|version|The browser's version string.|
|id|An internal ID to identify the browser.|
|image|Base64-encoded PNG of the browser icon.|
|isDefaultBrowser|Flag indicating if this is the default browser.|
|statusCode|Normally, the statusCode is 0. On Windows, if the path to the executable couldn't be found in the registry, statusCode is set to the constant 3001.|

---


#### IFileChange
```typescript
interface IFileChange
{
    path: string;
    action: EFileChangeAction;
}
```

|Property|Description|
|---|---|
|path|The path to the file that was changed.|
|action|The file modification type, an [EFileChangeAction](#efilechangeaction) value.|

---

#### IFileDialogOptions
```typescript
interface IFileDialogOptions
{
    title?: string;
    initialFile?: string;
    initialDirectory?: string;
    filters?: {
        description?: string;
        extensions?: string;
    }[];
    folderSelectionText?: string;
}
```

|Property|Description|
|---|---|
|title|The dialog title. If omitted, the OS's default value will be used.|
|initialFile|The initial file name. Omit to use the default value.|
|initialDirectory|The initial directory displayed in the dialog. If omitted, the last recently used directory will be displayed.|
|filters|A list of file filters shown in the file dialog.<ul><li>The ```description``` property is a string describing the file type(s) (e.g., "Images").</li><li>The ```extensions``` property is a string of semicolon-separated file extensions (e.g., "\*.png;\*.jpg;\*.jpeg;\*.gif;\*.bmp").</li></ul>|
|folderSelectionText|The text used to display as file name when a file-or-folder dialog is shown. This text will signify that a folder was chosen. Defaults to "Folder Selection.".|

---

#### ILicenseData
```typescript
interface ILicenseData
{
    licenseKey: string;
    fullName: string;
    company: string;
}
```

|Property|Description|
|---|---|
|licenseKey|The license key.|
|fullName|The full (first and last) name.|
|company|The company name.|

---

#### IMenuItem
```typescript
interface IMenuItem
{
    caption: string;
    key?: string;
    keyModifiers?: number;
    image?: string;
    menuCommandId?: string;
    systemCommandId?: string|number;
    subMenuItems?: IMenuItem[];
}
```

|Property|Description|
|---|---|
|caption|The caption of the menu item.|
|key|A single character or a function key ("F1", "F2", ...) or one of "left", "right", "up", "down", "page up", "page down", "home", "end", "insert", "delete", "backspace", "enter".<br>The values are not case sensitive.|
|keyModifiers|Key modifier; bitwise combination of <ul><li>1: Shift</li><li>2: Ctrl (Windows) / Cmd (Mac)</li><li>4: Alt</li><li>8: Ctrl (Mac)</li></ul>|
|image|Base64-encoded PNG of the image.|
|menuCommandId|The command ID, which will be passed to the [onMenuCommand](#onmenucommand) event when the menu item is selected.|
|systemCommandId|An OS-specific command ID, which will (automatically) trigger an OS-specific action.<br>**Possible values on macOS:**<ul><li>*Application Menu:*<ul><li>"hide:" (Hide "App")</li><li>"hideOtherApplications:" (Hide Others)</li><li>"unhideAllApplications:" (Show All)</li><li>"terminate:" (Quit "App")</li></ul></li><li>*File Menu:*<ul><li>"newDocument:" (New)</li><li>"openDocument:" (Open...)</li><li>"performClose:" (Close)</li><li>"saveDocument:" (Save...)</li><li>"saveDocumentAs:" (Save As...)</li><li>"revertDocumentToSaved:" (Revert To Saved)</li><li>"runPageLayout:" (Page Setup)</li><li>"print:" (Print...)</li></ul></li><li>*Edit Menu:*<ul><li>"undo:" (Undo)</li><li>"redo:" (Redo)</li><li>"cut:" (Cut)</li><li>"copy:" (Copy)</li><li>"paste:" (Paste)</li><li>"pasteAsPlainText:" (Past and Match Style)</li><li>"delete:" (Delete)</li><li>"selectAll:" (Select All)</li></ul></li><li>*Edit > Find Menu:*<ul><li>"performFindPanelAction:" (Find...)</li><li>"performTextFinderAction:" (Find and Replace...)</li><li>"performFindPanelAction:" (Find Next)</li><li>"performFindPanelAction:" (Find Previous)</li><li>"performFindPanelAction:" (Use Selection for Find)</li><li>"centerSelectionInVisibleArea:" (Jump to Selection)</li></ul></li><li>*Edit > Spelling and Grammar Menu:*<ul><li>"showGuessPanel:" (Show Spelling and Grammar)</li><li>"checkSpelling:" (Check Document Now)</li><li>"toggleContinuousSpellChecking:" (Check Spelling While Typing)</li><li>"toggleGrammarChecking:" (Check Grammar with Spelling)</li><li>"toggleAutomaticSpellingCorrection:" (Correct Spelling Automatically)</li></ul></li><li>*Edit > Substitutions Menu:*<ul><li>"orderFrontSubstitutionsPanel:" (Show Substitutions)</li><li>"toggleSmartInsertDelete:" (Smart Copy/Paste)</li><li>"toggleAutomaticQuoteSubstitution:" (Smart Quotes)</li><li>"toggleAutomaticDashSubstitution:" (Smart Dashes)</li><li>"toggleAutomaticLinkDetection:" (Smart Links)</li><li>"toggleAutomaticDataDetection:" (Data Detectors)</li><li>"toggleAutomaticTextReplacement:" (Text Replacement)</li></ul></li><li>*Edit > Transformations Menu:*<ul><li>"uppercaseWord:" (Make Upper Case)</li><li>"lowercaseWord:" (Make Lower Case)</li><li>"capitalizeWord:" (Capitalize)</li></ul></li><li>*Edit > Speech Menu:*<ul><li>"startSpeaking:" (Start Speaking)</li><li>"stopSpeaking:" (Stop Speaking)</li></ul></li><li>*View Menu:*<ul><li>"toggleFullScreen:" (Enter Full Screen)</li></ul></li><li>*Window Menu:*<ul><li>"performMiniaturize:" (Minimize)</li><li>"performZoom:" (Zoom)</li><li>"arrangeInFront:" (Bring All to Front)</li></ul></ul>|
|subMenuItems|An array of [IMenuItem](#imenuitem) objects specifying the submenu items of this menu item. If omitted, the menu item won't have any submenu items.|

---

#### IMenuItemFlags
```typescript
interface IMenuItemFlags
{
    [menuCommandId: string]: number;
}
```

A hash with menu command IDs as keys (as defined when using [createMenu](#createMenu) to create the application menu) and a bitwise combination of the following constants as values:

* 1: the corresponding menu item is enabled,
* 2: the corresponding menu item is checked.

---

#### IOutputStreamData
```typescript
interface IOutputStreamData
{
    fd: EOutputStreamType;
    text: string;
}
```

|Property|Description|
|---|---|
|fd|The output stream type (stdout, stderr).|
|text|The text written to the output stream.|

---

#### IPath
```typescript
interface IPath
{
    path: string;
    isDirectory?: boolean;
    url: string;
    hasSecurityAccessData: boolean;
}
```

|Property|Description|
|---|---|
|path|The absolute path.|
|isDirectory|Flag indicating if the path represents a directory (```true```) or a file (```false```)|
|url|On macOS: the file URL with bookmark.|
|hasSecurityAccessData|Flag indicating if the ```url``` contains security access data.|

---

#### IProxyConfig
```typescript
interface IProxyConfig
{
    type: string;
    host?: string;
    port?: number;
    username?: string;
    password?: string;
}
```

|Property|Description|
|---|---|
|type|The proxy type, one of <ul><li>"none"</li><li>"http"</li><li>"https"</li><li>"socks"</li></ul>|
|host|The proxy host.|
|port|The proxy port.|
|username|If the proxy requires authentication: the user name.|
|password|If the proxy requires authentication: the password.|

---

#### IReadFileOptions
```typescript
interface IReadFileOptions
{
    encoding?: string;
}
```

|Property|Description|
|---|---|
|encoding|The encoding, can be one of<ul><li>"utf-8"</li><li>"text/plain;utf-8"</li><li>"image/png;base64"</li></ul>If not provided, the file is read as plain text UTF-8 file. If "image/png;base64" is used as encoding, the file is interpreted as image file, converted to PNG, and returned as base-64 encoded data URL.|

---

#### ISize
```typescript
interface ISize
{
    width?: number;
    height?: number;
}
```

|Property|Description|
|---|---|
|width|The width.|
|height|The height.|

---

#### IStat
```typescript
interface IStat
{
    isFile: boolean;
    isDirectory: boolean;
    fileSize: number;
    creationDate: Date;
    modificationDate: Date;
}
```

|Property|Description|
|---|---|
|isFile|Flag indicating that the resource is a file.|
|isDirectory|Flag indicating that the resource is a directory.|
|fileSize|The size of the file.|
|creationDate|The creation date of the file. Note that the creation date isn't available on Linux.|
|modificationDate|The date when the file was last modified.|

---

#### ITouchBarItem
```typescript
interface ITouchBarItem
{
    id?: string;
    caption?: string;
    image?: string;
    color?: string;
    backgroundColor?: string;
    items?: ITouchBarItem[];
}
```

|Property|Description|
|---|---|
|id|A user-defined ID identifying the TouchBar item.|
|caption|The caption of the TouchBar button.|
|image|Base64-encoded PNG of the image.|
|color|The text color of the button in HEX format.|
|backgroundColor|The background color of the button in HEX format.|
|items|If this TouchBar item is supposed to be a (scrollable) group, the TouchBar items contained in this group.|

---

#### IUpdaterSettings
```typescript
interface IUpdaterSettings
{
    autoCheck?: boolean;
    frequency?: number;
    autoDownload?: boolean;
}
```

|Property|Description|
|---|---|
|autoCheck|Flag indicating that the updater checks for updates automatically.|
|frequency|Check frequency in seconds.|
|autoDownload|Download the new version automatically.<br>If this option isn't present, don't display it in the GUI.|

---

#### IUserAgent
```typescript
interface IUserAgent
{
    name: string;
    version: string;
    id: string;
    raw: string;
}
```

|Property|Description|
|---|---|
|name|The name of the user agent.|
|version|The version of the user agent.|
|id|An internal ID identifying the user agent.|
|raw|The raw user agent string.|

---

#### IWriteFileOptions
```typescript
interface IWriteFileOptions
{
    encoding?: string;
}
```

|Property|Description|
|---|---|
|encoding|The encoding of the contents; can be one of <ul><li>"utf-8" (default)</li><li>"base64"</li></ul> The contents will be decoded (if needed) before it is written to file.|
