Adding Custom Native Extensions
===============================

Zephyros comes with a rich set of native functions you can call from your JavaScript application, but your app might need custom native functions which are exposed to the JavaScript layer.

Zephyros offers an easy way to extend and customize the exposed native functions.

## Setup

The easiest way is to subclass ```Zephyros::DefaultNativeExtensions``` and overwrite the ```AddNativeExtensions``` virtual function:

```c++
class MyNativeExtensions : public Zephyros::DefaultNativeExtensions
{
	virtual void AddNativeExtensions(Zephyros::NativeJavaScriptFunctionAdder* extensionHandler)
	{
		// add the default native extensions (if you want to)
		DefaultNativeExtensions::AddNativeExtensions(extensionHandler);

		// add your own native functions here
	}
};
```

Then, when configuring Zephyros in the ```main``` function, tell it to use an instance of your native extensions class:

```c++
Zephyros::SetNativeExtensions(new MyNativeExtensions());
```

In order for the class definitions to be defined, you'll need to add the following includes to the ```stdafx.h``` header file of your app:

```c++
#ifdef USE_CEF
#include "lib/cef/include/cef_base.h"
#include "lib/cef/include/base/cef_lock.h"
#include "lib/cef/include/cef_client.h"
#include "lib/cef/include/wrapper/cef_helpers.h"
#endif

#include "native_extensions.h"
```

If you're using CEF, note that you'll need to add the Zephyros directory (or the directory in which you keep CEF) to your include directories so the compiler can find the CEF header files.

## Custom Native Functions

Now, in ```AddNativeExtensions```, use the ```extensionHandler``` object passed it to implement your own functions.

There are the following methods to add different flavors of native functions:

* ```AddNativeJavaScriptFunction(String name, NativeFunction* fnx)``` adds a function (i.e., a function whose last argument is expected to be a callback function to which the result(s) are passed);
* ```AddNativeJavaScriptProcedure(String name, NativeFunction* fnx)``` adds a procedure (i.e., a function which doesn't have a callback function argument);
* ```AddNativeJavaScriptCallback(String name, NativeFunction* fnx)``` only registers a callback. To invoke the registered callback functions, use the ```InvokeCallbacks``` method of the ```ClientExtensionHandler``` object.

A ```NativeFunction``` object basically stores a function pointer and argument declarators (the argument types passed in from JavaScript are checked against this specification). Zephyros provides a macro, ```FUNC```, which facilitates creating a ```NativeFunction```, wrapping your code into a C++11 lambda. Here's a simple example showing this:

Say, we want to create a native function which adds two numbers provided as arguments, i.e., something like

```c++
int myFunction(int firstNumber, int secondNumber)
{
    return firstNumber + secondNumber;
}
```

We want to make ```myFunction``` available to JavaScript so it can be invoked like so:

```javascript
var num1 = 123;
var num2 = 321;
app.myFunction(num1, num2, function(result)
{
    alert(result);
});
```

Here's the C++ code implementing this function natively:

```c++
extensionHandler->AddNativeJavaScriptFunction(
    // function name
    TEXT("myFunction"),
                                   
    FUNC({
        // your native code here
       
        // you can access the arguments to myFunction using the
        // 'built-in' "args" array variable and set return values using
        // "ret" (which are in fact arguments passed to the callback function)
        
        int arg0 = args->GetInt(0);
        int arg1 = args->GetInt(1);
        
        // myFunction computes arg0 + arg1
        ret->SetInt(0, arg0 + arg1);
        
        // everything went OK
        return NO_ERROR;
    },
        
    // declare the argument types and names
    ARG(VTYPE_INT, "firstNumber")
    ARG(VTYPE_INT, "secondNumber")
));
```

The sample app contains an example of how to add a custom native function.