### DataSource Folder  
_Wiki Needs more work_
***

#### `DataSource.java`  

Home to a lot of functions used throughout the application, most of which are self explanatory. Some of the functions are also commented.  
* `getViewingConversation()`  

* `setViewingConversation(id: String)`  

* `addOnConversationUpdated(callback: Runnable)`  

* `removeOnConversationUpdated(callback: Runnable)`  

* `conversationUpdated()`  

* `getConversations()`  

* `getConversationList()`  

* `getDeviceID(prefFile: SharedPreferences): String`  

* `setDeviceID(prefFile: SharedPreferences)`  

* `getDeviceNickName(prefFile: SharedPreferences): String` - Returns the device's nickname  

* `idForName(name: String, callback: (String) -> Unit)` - Returns the Name for a given ID  

* `nameForId(id: String, callback: (String) -> Unit)` - Returns the ID for a given Name  

* `saveTo(prefs: SharedPreferences)` - Saves messages to our `conversation` Hash map as well as a shared preferences file
  
* `loadFrom(prefs: SharedPreferences)` - Loads messages and nicknames from the shared preferences file  

* `deleteConversationsFrom(prefs: SharedPreferences, id: String)` - Deletes full conversation from shared preferences as well as from the `conversations` Hash map  

* `deleteMessageFrom(
            prefs: SharedPreferences,
            id: String,
            message: String,
            timestamp: String
       )` - Deletes individual messages from shared preferences  

* `saveKeys(prefs: SharedPreferences, privKey: String, pubKey: String)`  

* `getPublicKey(prefs: SharedPreferences): String`  

* `getPrivateKey(prefs: SharedPreferences): String `  
