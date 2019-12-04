### Manifests

***
AndroidManifest.xml -

Contains all the Activities the application is currently using
* Additional Activities should be added to the manifest 
* These additional activities should have a parent activity to allow the user to return to the previous Activity,
only if the flow is appropriate!
* Currently the only two Activities that do not return a user to a previous Activity are
1. SplashActivity - Appears when the app first runs on the device
2. ConversationsActivity - The MAIN activity after the splash page

For an Activity to return to a previous one, the following code is used under the `<meta-data` tag:  
`android:name="android.support.PARENT_ACTIVITY"`  
`android:value=".messages.THE_DESIRED_PREVIOUS_ACTIVITY"`  

To declare an Activity as the "Home" the following code is used under the specific `<activity>` tag:  
`<intent-filter>`  
&nbsp;&nbsp;&nbsp;&nbsp;`<action android:name="android.intent.action.MAIN" />`  
&nbsp;&nbsp;&nbsp;&nbsp;`<category android:name="android.intent.category.LAUNCHER" />`  
`</intent-filter>`  