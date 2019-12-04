### Contacts Folder

***
#### `ContactsActivity.kt`

This Activity is to allow the user to enter the person whom they want to send a message to.  

The accompanying layout is `activity_contacts.xml`  
The contents of the Activity are an EditText to allow users to enter the Contact as well as an enter button.  

Clicking the enter button takes the entered text from the EditText and sends it to `SelectedConversationActivity` where one  
starts their conversation with the desired Contact.  

However, if a user were to enter the contact information of a user that has yet to register their own nickname, they will not  be able to send that user a message and will instead receive a toast message telling them the user does not exist.

***

#### `NicknameActivity.java`

Currently a java file, hopefully will be changed to Kotlin in the future  
When a user first installs the app, after the splash page, this is the page the user will see.  

Here the user is prompted to enter a nickname they wish to use, this nickname is how others will be able to communicate  
with the user. Currently does not have a filter for foul language.  

When a user enters their desired nickname, a couple of things happen  
1. The user's nickname will always be displayed in this activity  
2. When a user enters their nickname, it will be checked against the database to see if it already exists as we do not currently allow users to hold the same nickname.  
&nbsp;&nbsp;&nbsp;&nbsp; a. The `onNicknamesLoaded(DocumentSnapshot doc, String requestedNickname)` method checks  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; if the nickname lives in the database and returns the proper message to the user.  
3. If the user is choosing their nickname for the first time, after choosing they will then be redirected to the main page  
`ConversationsActivity`