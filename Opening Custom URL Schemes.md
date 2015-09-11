Opening Custom URL Schemes
==========================

Zephyros provides functionality to handle URLs with a custom scheme, i.e., being a handler for a click on a URL like ```myapp://foo/bar```. If this is set up, whenever the user clicks on such a link in a browser, a dialog appears to confirm opening an external application, and if she permits that, a specific action will be performed in the Zephyros app.

One use case is to simplify entering the licensing details for the user. Instead of entering all the license details, she can simply click on a link ```myapp://license/Jane+Doe/ACME+Corp/12345-67890``` (where "Jane Doe" would be the full name, "ACME Corp" the organization, and "12345-67890" the license key).


## Setup

### Mac

In XCode in the project settings, go to the "Info" tab and add a new URL type with an URL scheme of your choosing (e.g., ```myapp``` if you want the app to handle ```myapp://...``` URLs).

### Windows

Create the followin structure in the registry (e.g., have your installer create it):

```
HKEY_CLASSES_ROOT
+-- myapp
    *-- (Default)="MyApp URL Protocol"
    *-- URL Protocol=""
    +-- Default Icon
        *-- (Default)="{path-to-exe},1"
    +-- shell
        +-- open
            +-- command
                *-- (Default)=""{path-to-exe}" openurl "%1""

```
Subfolders are indicated by a ```+```, values by a ```*```, and ```{path-to-exe}``` is the absolute path to the app's executable.

## Using URLs

### Licensing

Zephyros already comes with everything you need to support licensing links as described above. You need to set up your project so that custom URL schemes are supported (see above), then you have to choose a verb for the licensing action (e.g., ```license```, in which case the link would look like ```myapp://license/{full-name}/{organization}/{license-key}```), and then configure the license manager to use this verb:

```c++
Zephyros::LicenseManager* pLicenseManager = new Zephyros::LicenseManager();
// ... do the usual license manager configuration
pLicenseManager->SetActivationLinkPrefix(TCHAR("license"));
Zephyros::SetLicenseManager(pLicenseManager);
```

### Custom Actions

To react to a click on a URL with a custom scheme from within your JavaScript app, register a handler to ```app.onCustomURL(callback)```. The callback will receive the full URL as the only argument (i.e., if the user clicks on ```myapp://foo/bar/1/2/3``` the URL passed to the callback will be ```"myapp://foo/bar/1/2/3"```).

To ensure that the handler gets called when the app was started by clicking a URL with custom scheme, call ```app.getCustomURLs()``` once all custom URL handlers have been set up.

```javascript
app.onCustomURL(function(url))
{
	// do something with "url"
	alert('The URL ' + url + ' was clicked!');
});

// more initialization code...

// call this once no more custom URL handlers are added
app.getCustomURLs();
```
