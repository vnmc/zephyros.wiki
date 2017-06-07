Using Licensing
===============

Zephyros comes with a default licensing mechanism. When enabled, the app starts in demo mode if it hasn't been activated yet, which means that it shows a dialog asking the user to start/continue the demo version or to enter a license key.

Zephyros's licensing mechanism is largely based on [CocoaFob](https://github.com/glebd/cocoafob/).

## Client-Side
### Setup

To enable licensing, create an instance of ```Zephyros::LicenseManager``` in your app's main function, configure it, and pass it to ```Zephyros::SetLicenseManager```:

```c++
int MAIN(MAIN_ARGS)
{
	...
	
	Zephyros::LicenseManager* pLicenseManager = new Zephyros::LicenseManager();
	pLicenseManager->SetAPIURLs(
		TEXT("http://myserver.com/demo"),
		TEXT("http://myserver.com/activation"),
		TEXT("http://myserver.com/deactivation")
	);
	pLicenseManager->SetLicenseInfo(100, TEXT("... public key ..."));
	pLicenseManager->SetNumberOfDemoDays(7);
	
	Zephyros::SetLicenseManager(pLicenseManager);
	
	...
}
```

The call to ```SetAPIURLs``` sets the server-side end-points the license manager will contact when the demo is started (the server will return demo tokens, one for each day the app can be used in demo mode), when the app is activated (i.e., the license information is entered by the user), and when the app is deactivated (i.e., the license information is removed). Invoking this method with the correct end-point URLs is mandatory. The server part is discussed below.

```SetLicenseInfo``` sets the product ID of the app and the public key related to this product ID.


### API

#### Default License Manager
In this section, you can find the full public API of the default license manager implementation. 

##### SetLicenseInfo
```c++
void Zephyros::LicenseManager::SetLicenseInfo(
	int productId,
	const TCHAR* szPublicKey)
```
Sets the current licensing information. 

|Parameter|Description|
|---|---|
|productId|The product ID for the current app version. Can be any integer, but must match the product ID for which the key pair was generated.|
|szPublicKey|The public key for ```productId```.|

##### AddObsoleteLicenseInfo
```c++
void Zephyros::LicenseManager::AddObsoleteLicenseInfo(
	int productId,
	const TCHAR* szPublicKey)
```

In case the current version of the app is preceded by legacy versions with different product IDs, i.e., if a different license key is required for the current version, ```AddObsoleteLicenseInfo``` can be used to set the legacy product IDs and corresponding public keys. If there are multiple obsolete versions, this method can be called for each legacy version of the product.

If the user then enters a legacy license key, she will be notified that the license information is no longer valid for the current version and offers the possiblity to open a URL with upgrading information. Use ```SetUpgradeURL``` to set that URL. If set, the license dialog will display a button that will take the user to that URL when clicked.

|Parameter|Description|
|---|---|
|productId|The product ID for a legacy app version. Can be any integer, but must match the product ID for which the key pair was generated.|
|szPublicKey|The public key for the corresponding obsolete ```productId```.|

##### GetNumberOfDemoDays / SetNumberOfDemoDays
```c++        
int Zephyros::LicenseManager::GetNumberOfDemoDays()

void Zephyros::LicenseManager::SetNumberOfDemoDays(
	int numDemoDays)
```

Retrieves or sets the number of days on which the app can be used in demo mode.

Note that Zephyros's implementation only counts the days on which the software is actually used, i.e., on each new day the user clicks the "Continue Demo" button.

##### SetAPIURLs
```c++
void Zephyros::LicenseManager::SetAPIURLs(
	const TCHAR* demoTokensURL,
	const TCHAR* activationURL,
	const TCHAR* deactivationURL)
```

Sets the server end-point URLs for retrieving demo tokens, for activating the app, and for deactivating the app.

See below for a description of the protocols.
   
##### GetShopURL / SetShopURL
```c++
const TCHAR* Zephyros::LicenseManager::GetShopURL()

void Zephyros::LicenseManager::SetShopURL(
	const TCHAR* shopURL)
```

Gets/sets the URL of the shop where the app is sold. If set, a button is displayed on the license dialog, which, when clicked, takes the user to the online shop.

##### GetUpgradeURL / SetUpgradeURL
```c++
const TCHAR* Zephyros::LicenseManager::GetUpgradeURL()

void Zephyros::LicenseManager::SetUpgradeURL(
	const TCHAR* upgradeURL)
```

Gets/sets the URL at which upgrading information is displayed. If set and if ```AddObsoleteLicenseInfo``` was used to set legacy license information, a button is displayed on the information page shown when the user enters a legacy license key, which, when clicked, takes the user to the page with the upgrade information.

##### SetActivationLinkPrefix
```c++
void Zephyros::LicenseManager::SetActivationLinkPrefix(
	const TCHAR* activationLinkPrefix)
```

Instead of entering all the license data manually, there is a possiblity to simplify the process for the user by offering clickable links that will contain the information for the activation and will activate the product when clicked.

Such a link is of the form ```myapp://license/{name}/{organization}/{license-key}```.

To use this feature, you need to set up your app to [handle custom URL schemes](Opening Custom URL Schemes). The URL scheme (```myapp:``` in the above example) is determined by that setup.

This method sets the ```license``` part in the example. It can be any (URL-encoded) string. The rest of the URL format is fixed.
        
##### SetLicenseInfoFilename
```c++
void Zephyros::LicenseManager::SetLicenseInfoFilename(
	const TCHAR* licenseInfoFilename)
```

This method sets the name of the file in which the licensing information is saved. If not set, it defaults to ```license.dat```. The file is saved in a default OS location.

##### GetReceiptChecker / SetReceiptChecker
```c++
virtual Zephyros::ReceiptChecker* GetReceiptChecker();
void SetReceiptChecker(Zepyhros::ReceiptChecker* pReceiptChecker);
```
 
This method is meaningful on Mac OS X only.

If you distribute your app both via the AppStore and directly, a ```ReceiptChecker``` can be used to make transitions between AppStore and non-AppStore versions possible for the user. E.g., you might release a non-AppStore version earlier than a AppStore update, and the user might want to obtain the new version before it is available in the AppStore. The AppStore version of the app must not use the licensing mechanism, thus, as she purchased an earlier version in the AppStore, she doesn't have any license key and no activation information stored on the system. However, when purchased through the AppStore, a "receipt" is issued. The ```ReceiptChecker``` checks the AppStore-issued receipt and, if valid, activates the app automatically.

For more information how to set this up, please read [Using the Receipt Checker](Using the Receipt Checker).


#### AbstractLicenseManager

The default license manager implementation provides a UI, prescribes how to interact with the server, and implements how the license information entered by the user is saved on the system. If you want a different licensing implementation you can write your own license manager implementation, which must extend ```AbstractLicenseManager```.

Below is a descriptions of the methods.

##### Start
```c++
virtual void Zephyros::AbstractLicenseManager::Start() {}
```

This method is called when the licensing manager is started. Overwrite this method if you want to initialize your license manager implementation and show a dialog to enter the license information if the app hasn't been activated.

If you don't overwrite, this method does nothing.

##### CanStartApp
```c++
virtual bool Zephyros::AbstractLicenseManager::CanStartApp() = 0;
```

You must overwrite this method. It must return ```true``` if the app can be started, i.e., if valid licensing information was found on the system.

##### CheckDemoValidity
```c++
virtual bool Zephyros::AbstractLicenseManager::CheckDemoValidity()
{
	return false;
}
```

This method is called whenever the system clock is changed (e.g., the user changes the date) and every 6 hours. You can implement a check here to test if the demo hasn't expired yet and take the necessary measures if it has (e.g., display a message saying so and quit the app).

If you don't overwrite, this method always returns ```false```.
   
##### GetLicenseInformation
```c++
virtual Zephyros::JavaScript::Object Zephyros::AbstractLicenseManager::GetLicenseInformation() = 0;
```

The [native JavaScript extensions](Default Native Extensions API) provide functionality to retrieve the licensing information (to whom the product was licensed) and to deactivate the app. This method returns the information passed to the JavaScript function ```getLicenseData```.

This method must be overwritten.
   
##### ActivateFromURL
```c++
virtual int Zephyros::AbstractLicenseManager::ActivateFromURL(String url)
{
	return ACTIVATION_FAILED;
}
```

This method is called when a URL was clicked that is set up to be a licensing link (cf. ```IsLicensingLink```). This method should activate the app using the information contained in the URL.

The method returns
* ```ACTIVATION_SUCCEEDED``` if the activation was successful,
* ```ACTIVATION_FAILED``` if the activation failed, and
* ```ACTIVATION_OBSOLETELICENSE``` if the URL contains obsolete license data.

If you don't overwrite, this method returns ```ACTIVATION_FAILED```.


##### Deactivate
```c++
virtual bool Zephyros::AbstractLicenseManager::Deactivate()
{
	return false;
}
```

This method should deactivate the app, i.e., remove the licensing information stored on the system.

The method returns ```true``` iff the deactivation succeeded.

If you don't overwrite, this method returns ```false```.

##### IsLicensingLink
```c++        
virtual bool Zephyros::AbstractLicenseManager::IsLicensingLink(
	const TCHAR* url)
{
	return false;
}
```

Instead of entering all the license data manually, there is a possiblity to simplify the process for the user by offering clickable links that will contain the information for the activation and will activate the product when clicked.

Such a link is of the form ```myapp://license/{name}/{organization}/{license-key}```.

To use this feature, you need to set up your app to [handle custom URL schemes](Opening Custom URL Schemes). The URL scheme (```myapp:``` in the above example) is determined by that setup.

This method determines if ```url``` passed as a parameter is a URL that is to be used for licensing (e.g., if its first path part matches "license").

If you don't overwrite, this method always returns ```false```, i.e., no URL will be recognized as licensing URL.

##### ShowEnterLicenseDialog
```c++
virtual void Zephyros::AbstractLicenseManager::ShowEnterLicenseDialog() {}
```

This method is only called from a app menu handler. It is called when the user clicks the menu item which is set up to show the activation dialog. For more information, see [The App Menu](The App Menu).

If you don't overwrite, this method does nothing.

##### OpenPurchaseLicenseURL
```c++
virtual void Zephyros::AbstractLicenseManager::OpenPurchaseLicenseURL() {}
```

This method is only called from a app menu handler. It is called when the user clicks the menu item which is set up to open the shop URL. For more information, see [The App Menu](The App Menu).

If you don't overwrite, this method does nothing.

##### GetReceiptChecker        
```c++
virtual ReceiptChecker* Zephyros::AbstractLicenseManager::GetReceiptChecker()
{
	return NULL;
}
```

This method is meaningful on Mac OS X only.

If you distribute your app both via the AppStore and directly, a ```ReceiptChecker``` can be used to make transitions between AppStore and non-AppStore versions possible for the user. E.g., you might release a non-AppStore version earlier than a AppStore update, and the user might want to obtain the new version before it is available in the AppStore. The AppStore version of the app must not use the licensing mechanism, thus, as she purchased an earlier version in the AppStore, she doesn't have any license key and no activation information stored on the system. However, when purchased through the AppStore, a "receipt" is issued. The ```ReceiptChecker``` checks the AppStore-issued receipt and, if valid, activates the app automatically.

For more information how to set this up, please read [Using the Receipt Checker](Using the Receipt Checker).

If you don't overwrite, the method returns ```NULL```, i.e., no receipt checker will be used.

## Server-Side API
