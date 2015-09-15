Zephyros
========

*A Multi-platform HTML5 application wrapper.*


## Synopsis

Zephyros is a native application shell for HTML5 desktop apps.

Zephyros enables you to create your GUI in HTML5/CSS and write your application logic in JavaScript. For operating system functionality which can't be accessed normally by JavaScript, Zephyros provides an easily extensible native layer.

Currently, Mac and Windows are supported.

On Windows, the Chromium browser is used via the [Chromium Embedded Framework](https://code.google.com/p/chromiumembedded/) (CEF); on Mac you have the choice between CEF and the native WebView, which is based on Safari. Note that if you want to publish and sell your app on the Mac AppStore, you should use WebView (using CEF will most likely get the app rejected). 

This project is very similar to Adobe's [brackets-shell](https://github.com/adobe/brackets-shell). The differences are that Zephyros gives the option to use WebView on Mac (for compatibility with the AppStore), and that Zephyros provides (in our opinion) a more easily extensible JavaScript extension ("native") layer.

In addition, Zephyros comes with built-in licensing allowing for a demo and paid version, and the in-app updater [Sparkle](http://sparkle-project.org/) / [WinSparkle](http://winsparkle.org/).

## Structure of a Zephyros App



### Minimal Native App

```c++
#include "stdafx.h"

int MAIN(MAIN_ARGS)
{
	return Zephyros::Run(INIT_APPLICATION_ARGS,
		TEXT("Zephyros Sample App"), // app name
		TEXT("1.0.0"),               // app version
		TEXT("app/index.html")       // web-app URL
	);
}
```