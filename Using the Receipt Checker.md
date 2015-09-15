Using the Receipt Checker
=========================

**TODO: complete documentation**

https://blackpixel.com/writing/2013/07/masreceipt-validation-for-direct-sale-apps.html

http://receigen.etiemble.com/guides-directsale.html

E.g., save the receipt data to ~/Library/Containers/{appstore-bundle-id}/Data/Library/Application Support/{appstore-bundle-id}/MASReceipts/{mac-addr}.

AppStore apps have to be sandboxed, so they can only access a container which is located at ~/Library/Containers/{appstore-bundle-id}/.


##### CopyAppStoreReceipt

```c++
virtual void Zephyros::ReceiptChecker::CopyAppStoreReceipt()
```

Used in the AppStore version of the app. Copies the Mac AppStore receipt to a known location, which can be read by the direct distribution version of the app.

The following code snippet can be used to retrieve the receipt data:

```objective-c
NSBundle* bundle = [NSBundle mainBundle];
NSData* receiptData = [NSData dataWithContentsOfURL: [bundle appStoreReceiptURL]];
// do something with receiptData
```

##### GetReceiptFilename

```c++
String Zephyros::ReceiptChecker::GetReceiptFilename()
```

Returns the name (without the path) of the file in which the receipt data is saved.
In the example above, the receipt filename is a derivation of the MAC address of the computer's main network interface.

##### GetAppStoreBundleName

```c++
virtual String Zephyros::ReceiptChecker::GetAppStoreBundleName()
```

Returns the bundle ID of the AppStore version of the app.

##### CheckReceipt
      
```c++  
virtual bool Zephyros::ReceiptChecker::CheckReceipt()
```

Checks if the receipt saved to the known location is valid and returns ```true``` in that case.