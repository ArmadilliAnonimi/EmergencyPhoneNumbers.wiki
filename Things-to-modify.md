Basically the file to edit to add stuff in the app are : 
Tabs/
-    EmergencyTab.java    to edit the java code for the emergency tab
-    LocationTab.java     to edit the java code for the location tab
-    SettingsTab.java     to edit the java code for the settings tab

layout/
-    emergency_tab.xml    to edit the xml code (add buttons and stuff) for the emergency tab
-    location_tab.xml     to edit the xml code (add buttons and stuff) for the location tab
-    settings_tab.xml     to edit the xml code (add buttons and stuff) for the settings tab
-    tool_bar.xml         to edit the xml code (add buttons and stuff) for the toolbar (upper part) tab

values/
- colors.xml   to edit colors (in case you need to add them, declare them there as hex and then call the variable)
- strings.xml  same as colors but for strings.

In MainActivity, I think the only change required is to make the app title or adjust it so prints the result of the json query (either using a textview or toolbar.setTitle)