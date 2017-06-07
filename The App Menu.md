The App Menu
============

## Building the App Menu

In Zephyros, the app menu is built in JavaScript using the [createMenu](Default-Native-Extensions-API#createMenu) function, which gets passed the entire menu structure.

The function can be called more than once if you want to replace the entire menu. If you want to delete specific menu items without rebuilding the entire menu, use the [removeMenuItem](Default-Native-Extensions-API#removemenuitem) function.

To enable/disable and check/uncheck specific menu items, the [setMenuItemStatuses](Default-Native-Extensions-API#setmenuitemstatuses) function is used. Its argument is a hash (mapping menu command IDs to status constants), so you can set the statuses of multiple menu items at once.

Example:

```javascript
const KEY_SHIFT = 1;
const KEY_CTRL_CMD = 2;
const KEY_ALT = 4;
const KEY_MAC_CTRL = 8;

const STATUS_ENABLED = 1;
const STATUS_CHECKED = 2;

app.creteMenu([
	{
		// create a "File" menu
		// the underscore before the "F" makes the "F" the underlined
		// character, letting the user press "F" to activate the menu 
		// itemonce the menu is focused
		caption: '_File',
		
		// this menu item doesn't have any commandId because it
		// contains submenu items
		subMenuItems: [
			{
				caption: '_New',
				menuCommandId: 'file-new',
				
				// assign the shortcut Ctrl+N (Cmd-N) to this menu item
				key: 'n',
				keyModifiers: KEY_CTRL_CMD,
			},
			{
				caption: '_Open',
				menuCommandId: 'file-open'
			}
		]
	},
	{
		caption: '_Help',
		subMenuItems: [
			{
				caption: '_About',
				menuCommandId: 'help-about'
			},
			{
				caption: '_Dummy',
				menuCommandId: 'help-dummy'
			}
		]
	}
]);

// depending on status variables, we want to set the menu item statuses:
app.setMenuItemStatuses({
	'file-open': 0, // disable "Open"
	'help-dummy': STATUS_ENABLED | STATUS_CHECKED
});

// some time later, we want to remove the "Dummy" menu item:
app.removeMenuItem('help-dummy');
```

### Predefined Command IDs

There are a few predefined command IDs, which are handled internally by Zephyros (i.e., without requiring implementing an action for them):

|Command ID|Action|
|---|---|
|"terminate"|Terminates the app.|
|"check_update"|Requests the in-app updater to check for updates.|
|"enter_license"|Invokes ```Zephyros::AbstractLicenseManager::ShowEnterLicenseDialog```, which is supposed to display a dialog in which the user can enter her license details (see [Using Licensing](Using-Licensing)).|
|"purchase_license"|Invokes ```Zephyros::AbstractLicenseManager::OpenPurchaseLicenseURL```, which is supposed to open the online shop URL where the app can be purchased (see [Using Licensing](Using-Licensing)).|

### Special Considerations

On Mac, make sure that, among the default menus, you build the *Edit* menu. Otherwise the user won't be given the keyboard shortcuts for copying and pasting data, etc.
A typical *Edit* menu (for Mac) looks like this:

```javascript
var editMenu = {
    caption: '_Edit',
    subMenuItems: [
        {
            caption: '_Undo',
            key: 'z',
            keyModifiers: 2,
            systemCommandId: 'undo:'
        },
        {
            caption: '_Redo',
            key: 'z',
            keyModifiers: 3,
            systemCommandId: 'redo:'
        },
        { caption: '-' },
        {
            caption: '_Cut',
            key: 'x',
            keyModifiers: 2,
            systemCommandId: 'cut:'
        },
        {
            caption: '_Copy',
            key: 'c',
            keyModifiers: 2,
            systemCommandId: 'copy:'
        },
        {
            caption: '_Paste',
            key: 'v',
            keyModifiers: 2,
            systemCommandId: 'paste:'
        },
        { caption: '-' },
        {
            caption: 'Select _All',
            key: 'a',
            keyModifiers: 2,
            systemCommandId: 'selectAll:'
        }
    ]
};
```

Note that all actions are carried out by native OS actions, so you don't need to implement them yourself.

## Handling Menu Commands in JavaScript

When the user selects a native menu item, the [onMenuCommand](Default-Native-Extensions-API#onmenucommand) event in the JavaScript part of the app will be triggered. The event handler functions receive a string argument, the command ID, which was set in the native menu (see below).

Example:

```javascript
app.onMenuCommand(function(commandId)
{
	switch (commandId)
	{
	case 'help-about':
		showAboutBox();
		break;
		
	// more cases...
	}
});
```
