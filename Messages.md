### Messages Folder

***

#### `ConversationsActivity.kt`  
The applications main page once the user gets set up, like most messaging applications, this is where the user will see their messages and be able to start new conversations.  

On the top bar a menu is located that allows the user to go to the `NicknameActivity` to both view and change their nickname.  

This activity uses `RecyclerView` in order to display the conversations the user currently has stored on their device. The layout used is `activity_home_messages.xml`  

Live data is retrieved in this activity - when a user clicks on one of the conversations they will then open up the `SelectedConversationActivity`  

***

#### `ConversationsRecyclerAdapter.kt`
The accompanying class to `ConversationsActivity` that allows it to use RecyclerView for the layout.  

This adapter, allows us to pass a clicklistener to detect which of the views (conversations) we clicked on. This way we are able to have conversations with the desired contact.  

Not only that, through this adapter we are able to then delete conversations by holding down on a conversation and then clicking 'yes'. The code in question is found in the `inner class MessageViewHolder` which then class our `DataSource` function `deleteConversationsFrom`.  

***

#### `SelectedConversationActivity.kt`
When a user clicks on a specific conversation or when a user wants to start a conversation with a desired contact, this is the Activity that starts. Using the `activity_message_chat.xml`, which includes a text edit, button and to display the messages we use a Recycler View. This activity also uses 2 drawables for the receiving and sender bubbles respectfully, `receving_bubble.xml` `sender_bubble.xml`.  

All messages sent and received in this activity are handled as live data  

**Known bugs**  
1. When a User sends himself a message, it will not be displayed right away, they need to exit the Activity and then come back into it.
2. When a User sends himself a message, the receiving message will be shown as a blue sent bubble
3. If a user exits the application when viewing this activity - i.e presses home - and comes back, live data retrieval stops

**Possible solutions**  
1. For a user sending themselves a message, this could probably have to do with the fact that the RecyclerView only uses on `LayoutInflator` for both types of messages, maybe if we split this into 2 `LayoutInflators` one for the Received and Sent bubbles, it would display properly.  
2. For the live data retrieval, a duplicate listener would most likely need to be added to this Activity.  

***

#### `SelectedConversationRecyclerAdapter.kt`  
The accompanying Recycler Adapter for the previous Activity. Uses the layouts `activity_message_sent.xml` & `activity_messaged_received.xml`  

This Adapter takes care of displaying displaying either the sent of received bubbles, as well as allowing a user to delete individual messages using the DataSource function `deleteMessageFrom`  
