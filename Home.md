Zephyros
========

*A Multi-platform HTML5 application wrapper.*


## Synopsis

Zephyros is a library/framework which provides a native application shell for HTML5 desktop apps.

Zephyros enables you to create your GUI in HTML5/CSS and write your application logic in JavaScript. For operating system functionality which can't be accessed normally by JavaScript, Zephyros provides an easily extensible native layer.

Currently, Mac and Windows are supported. The Linux version still lacks implementation of some native features, but if you don't need them, you're good to go. (Please note, however, that the Linux version uses GTK3 and the default branch no longer builds on Linux because CEF introduced an incompatibility; for Linux, please use the ```develop-cef2623``` branch.)

On Windows and Linux, the Chromium browser is used via the [Chromium Embedded Framework](https://code.google.com/p/chromiumembedded/) (CEF); on Mac you have the choice between CEF and the native WebView, which is based on Safari. Note that if you want to publish and sell your app on the Mac AppStore, you should use WebView (using CEF will most likely get the app rejected). 

This project is similar to Adobe's [brackets-shell](https://github.com/adobe/brackets-shell) or Github's [Electron](https://electron.atom.io/). The differences are that Zephyros gives the option to use WebView on Mac (for compatibility with the AppStore), and that Zephyros provides (in our opinion) a more easily extensible JavaScript extension ("native") layer.

Another difference is that Zephyros is packaged as a library (a static library on Windows and a framework on Mac, against which you link your own app), so whenever Zephyros is updated you only need to update the library, not your source code.
(In release 1 of Zephyros, this was different; Zephyros was the base on which you could build your app (just like brackets-shell). If you're looking for that, you can still find it in the "Release-1" branch.)

In addition, Zephyros comes with built-in licensing allowing you to build demo and paid versions of your app, and the in-app updater [Sparkle](http://sparkle-project.org/) / [WinSparkle](http://winsparkle.org/).

## Getting Started

To create your own Zephyros app, first build Zephyros.
Once that's done, the easiest is to copy the sample app (contained in ```sample/application```) and create your own app based on it.

### Building Zephyros

**1. Download the CEF Binary**

If you plan to use CEF (required on Windows and Linux), you'll first have to download the CEF binaries from [cefbuilds](http://opensource.spotify.com/cefbuilds/index.html). Follow the instructions in lib/cef/DLL/readme.txt.

**2. Configure and Generate Project Files (CMake)**

To build Zephyros, you need [CMake](https://cmake.org/). Open the CMake GUI. As source code directory, specify Zephyros's root directory (call it ```{ZEPHYROS_ROOT}```), and for the build directory, e.g., use ```{ZEPYHROS_ROOT}/build```.

Click "Configure". Choose the IDE you want to use and wait until the configuration process has completed. Then click "Generate". This will generate the project files in the ```build``` directory (e.g., an Xcode project or a Visual Studio solution file), which you can open in the selected IDE.

**3. Build and Run**

In Xcode, change the active Scheme to App_CEF (or App_AppStore or App_WebView - next to the "Play" and "Stop" buttons), then build and run (click the "Play" button or hit Cmd-R).

In Visual Studio, locate "App" in the Solution Explorer, right click it and select "Set as StartUp Project." Build and run the project (hit Ctrl+F5).

If everything went according to plan, the Zephyros sample app should open.

### Setting Up Your Own App

Create a new directory for your app and copy the contents of the sample app (```sample/application```) over. The directory structure is about as follows:

```
app/
 +-- index.html
res/
 +-- linux
 |    +-- content.h
 |    +-- content.s
 +-- mac
 |    +-- *.plist
 +-- windows
 |    +-- content.h
 |    +-- content.rc
src/
 +-- app.cpp
CMakeLists.txt
```

* The ```app/``` folder contains your GUI webapp and can be structured according to your own needs and desires. It should, however, contain an ```index.html``` file, the webapp's main file.
* The ```res/``` folder contains OS-specific resources (e.g., ```.plist``` files for Mac, which you should update with your app-specific keys and values). The ```content.*``` files in the ```linux``` and ```windows``` subfolders are generated and contain your webapp in a format that can be included in the app binary.
* The ```src/``` folder contains the native code specific to your app. In this folder, ```app.cpp``` is the most important file, which you will modify to your needs (e.g., implement new native extensions or specify the updater URL or configure the license manager). The ```MAIN``` function must contain an invocation of ```Zephyros::Run```, which starts the Zephyros application. Hence, a minimal ```app.cpp``` would look like this:

**app.cpp:**

```c++
#include "stdafx.h"

int MAIN(MAIN_ARGS)
{
#ifdef OS_WIN
	#include "../res/content.h"
#endif

	return Zephyros::Run(INIT_APPLICATION_ARGS,
		TEXT("Zephyros Sample App"), // app name
		TEXT("1.0.0"),               // app version
		TEXT("app/index.html")       // web-app URL
	);
}
```

* The ```CMakeLists.txt``` defines how the app is built. Normally, you shouldn't need to modify this file too much, except for the app name, which you should set:

```cmake
# set the project name
set(APP_NAME App)
```

If you add more C++ files (e.g., to encapsulate additional native extensions), or if you renamed your ```app.cpp```, update the "Source Files" section to reflect these changes.