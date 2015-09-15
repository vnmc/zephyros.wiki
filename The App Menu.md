The App Menu
============

## Handling Menu Commands in JavaScript

When the user selects a native menu item, the ```onMenuCommand``` event in the JavaScript part of the app will be triggered. The event handler functions receive a string argument, the command ID, which was set in the native menu (see below).

Example:

```javascript
app.onMenuCommand(function(commandId)
{
	switch (commandId)
	{
	case 'about':
		showAboutBox();
		break;
		
	// more cases...
	}
});
```

## Mac OS X

Design the app's menu using Xcode's menu designer.

For use with Zephyros (to attach default actions to a menu item (see "Predefined Command IDs" below) or to be able to handle a menu selection from the JavaScript part of the app), these steps have to be performed for a menu item:

* If the XIB file containig the menu doesn't contain a "Menu Handler" object yet, add an "Object" to the "Objects" section of the XIB file and set its class name to ```ZPYMenuHandler```. The object will get the label "Menu Handler".
* In the inspector in Xcode, in the identity inspector tab, set the menu item's class to ```ZPYMenuItem``` (a Zephyros extension of the default menu item class ```NSMenuItem```).
* Add a new entry to the "User Defined Runtime Attributes" in the same inspector tab. Set the Type to ```String```, the Key Path to ```commandId```, and the Value to an arbitrary command ID string. You'll receive this command ID string in ```onMenuCommand``` event callbacks in the JavaScript part of your app (cf. [The Default JavaScript Native Extensions API](The Default JavaScript Native Extensions API)). If you set the command ID to one of the predefined command IDs listed below, a default action will be carried out instead, and the JavaScript event handler won't be called.
* In the connections inspector connect "selector" in the "Sent Actions" section to the "Menu Handler" object's "performClick:" selector: Drag the circle next to "selector" on the the "Menu Handler", and then click "performClick:".

### Predefined Command IDs

|Command ID|Action|
|---|---|
|```enter_license```|Invokes ```Zephyros::AbstractLicenseManager::ShowEnterLicenseDialog```, which is supposed to display a dialog in which the user can enter her license details (see [Using Licensing](Using Licensing)).|
|```purchase_license```|Invokes ```Zephyros::AbstractLicenseManager::OpenPurchaseLicenseURL```, which is supposed to open the online shop URL where the app can be purchased (see [Using Licensing](Using Licensing)).|

### Internationalization

```ZPYMenuItem``` comes with built-in i18n support. To use i18n support for menus, you can set the custom class in the identity inspector to ```ZPYMenu```.

The i18n support takes the menu item's text and passes it through ```NSLocalizedStringFromTable```. Thus, to translate menu texts

* create a strings file in your app and in Xcode's inspector, in the file inspector tab, click the "Localize" button;
* add all the menu and menu item texts to the strings file and provide the translation (e.g., ```"About Zephyros Sample App" = "Über Zephyros Sample App";```);
* in the main function of your app, use ```Zephyros::SetOSXInfo``` to set the strings table; e.g., if you saved the strings file as "Localizable.strings", set the table like so: 

```c++
#ifdef OS_MACOSX
	Zephyros::SetOSXInfo("Localizable");
#endif
```

## Windows

Build your menu and the translations using Visual Studio's menu builder.

In the ```main``` function of the app, use ```Zephyros::SetMenuIDForCommand``` to map the numeric menu IDs to the command ID strings, e.g.,

```c++
int MAIN(MAIN_ARGS)
{
	// ...
	
#ifdef OS_WIN
	Zephyros::SetMenuIDForCommand(ID_FILE_OPEN, TEXT("file_open"));
	// ... more mappings...
#endif
	
	// ...
}
```

### Predefined Menu IDs

There are the following menu IDs predefined in ```src/res/windows/resource.h```, which you can use for your menus:

|Menu ID|Action|
|---|---|
|ID_FILE_CHECKFORUPDATES|Invokes the WinSparkle function to check if there is a new version of the software available. To set up version checking, please see [Using the In-App Updater](Using the In-App Updater).|
|ID_HELP_ENTERLICENSEKEY|Invokes ```Zephyros::AbstractLicenseManager::ShowEnterLicenseDialog```, which is supposed to display a dialog in which the user can enter her license details (see [Using Licensing](Using Licensing)).|
|ID_HELP_PURCHASELICENSE|Invokes ```Zephyros::AbstractLicenseManager::OpenPurchaseLicenseURL```, which is supposed to open the online shop URL where the app can be purchased (see [Using Licensing](Using Licensing)).|