Welcome to the SoftwareDesign_MobileDevice wiki!  
# Reading ：  
  
Device Compatibility Overview  
---
[Link](https://developer.android.com/guide/practices/compatibility)  
Compatibility Test Suite  
* Device features  
* Platform version  
* Screen configuration  
  
Intents and Intent Filters  
---
An Intent is a messaging object you can use to request an action from another app component.  
* Starting an activity  
* Starting a service  
* Delivering a broadcast   
### Intent types  
Explicit intent  
Implicit intents  
if you do not declare any intent filters for an activity, then it can be started only with anexplicit intent.  
### Building an intent  
* Component name  
* Action  
 **Action_View **
***Action_Send ** 
* Data  
URI,  Type of data  
* Category  
Category_Browsable  
Category_Launcher  
* Extras  
* Flags  
* Example implicit intent  
```  
// Create the text message with a string
Intent sendIntent = new Intent();
sendIntent.setAction(Intent.ACTION_SEND);
sendIntent.putExtra(Intent.EXTRA_TEXT, textMessage);
sendIntent.setType("text/plain");

// Verify that the intent will resolve to an activity
if (sendIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(sendIntent);
}  
```  
  
* Forcing an app chooser  
```
Intent sendIntent = new Intent(Intent.ACTION_SEND);
...

// Always use string resources for UI text.
// This says something like "Share this photo with"
String title = getResources().getString(R.string.chooser_title);
// Create intent to show the chooser dialog
Intent chooser = Intent.createChooser(sendIntent, title);

// Verify the original intent will resolve to at least one activity
if (sendIntent.resolveActivity(getPackageManager()) != null) {
    startActivity(chooser);
}

```   
  
Main thread vs. Background thread   
