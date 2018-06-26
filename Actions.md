![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/Logo.png)

Quick Links:

* [Command Action](#command)
* [Notification Action](#notification)
* [Run Native AppleScript](#running-remote-applescripts)
* [Run Custom AppleScript](#custom-applescript)

***


# Command Action

If you don't want to create virtual devices for your Mac Commands you can instead use actions.  They perform the same as a device does but do not poll or set on/off states.

## Command

The device itself has helpful instructions on how to use it:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/action_remote_command.png)

Essentially the components of creating a new command are:

* **Run actions on Indigo server**: Your command can be run on the Indigo server, which is considered local, or it can run on any Mac that has `Remote Login` and `Remote Apple Events` enabled in its sharing preferences
* **Credentials**: Allows you to enter a manual login for this command or select any of your [Saved Connections](https://github.com/Colorado4Wheeler/Mac-Commander/wiki/Saved-Connections)
* **Remote Mac IP Address | User Name | Password**: If you do not check the box to run on the Indigo server then you will need to provide the IP address of the remote machine as well as an **administrative** user account and password
* **Action**: The action you want to perform when you run this action (see below)

### Device On and Off Actions

You can perform any of the following actions for when you request this device be turned on or off:

* **Run Application**: This will run the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Quit Application**: This will quit the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Display a Message**: This will send a notification to the destination computer (see example below)
* **Start Screensaver**: This will start the screensaver on the remote computer
* **iTunes**: This allows you to control iTunes remotely using any of the commands listed in the `iTunes Action` field

***

## Notification

Notifications will send a macOS notification pop up to the destination computer.  You can do this via the Command action or you can use the action whose only purpose is to send notifications, the result is the same.

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/action_notification.png)

And the destination will see:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_notification_message.png)

***


## Running Remote AppleScripts

This action allows you to save your AppleScripts into a folder and then select an AppleScript to run as an Indigo action.

### Script Folder

Simply save your AppleScripts as native *.scpt files to the plugin preference folder found under:

	/Library/Application Support/Perceptive Automation/Indigo 7/Preferences/Plugins/com.eps.indigoplugin.mac-commander

### Running an Action in Indigo

In Indigo create a new action, select Mac Commander -> Run AppleScript and select the script you want to run.  You can also store any returned value in an existing variable, new variable or directly in the plugin.  When storing to a variable it will be converted to a string representation, while storing directly to the plugin will always store the native data type that was returned.

### Running an Action Remotely or Via A Script

You can also run AppleScripts from a Python script and any results retured by the script will be returned to the caller.  For example:

	plugin = indigo.server.getPlugin('com.eps.indigoplugin.mac-commander')
	if plugin.isEnabled:
		props = {'script': 'Play iTunes'}
		result = plugin.executeAction('runScript', deviceId=0, waitUntilDone=True, props=props)
		
### Retrieving a Stored Value From The Plugin

You can connect to the plugin to get a stored value in its native type as long as you pass the 'variable' key in props.  For example:

	plugin = indigo.server.getPlugin('com.eps.indigoplugin.mac-commander')
	if plugin.isEnabled:
		props = {'variable': 'ScriptResult'}
		result = plugin.executeAction('getStoredValue', deviceId=0, waitUntilDone=True, props=props)
		
### Retrieving a List of Stored Variables

From the menu you can select the option to "List All Saved Variable Names" to see what the plugin is storing.		

***


## Custom AppleScript

If you want to run on-the-fly AppleScripts like you can in Indigo then this action allows you to do that.  Simply add your script to the text box, either hand typed (using Control-Enter for new lines) or you can paste your script directly into the field.

For example, if you wanted to run the following script:

	tell application "Safari"
		tell window 1
			set current tab to (make new tab with properties {URL:"http://www.indigodomo.com"})
		end tell
	end tell

You could paste that into the script field and Safari would be opened on the Indigo computer and navigate to Indigo's home page.

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/action_custom_applescript.png)