![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/Logo.png)

# Command Device

The command device is a virtual device in Indigo that acts like any other device except it's on/off/toggle commands will perform Mac commands on the Indigo computer or a remote computer.

You will notice there are two different devices available, the `Mac Command` and the `Mac Command (Legacy)`.  The legacy device is for backwards compatibility and is the same device used in the version 1.x of this plugin and is less capable.  You should upgrade your legacy devices to the new device.

## Instructions

The device itself has helpful instructions on how to use it:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_remote_command.png)

Essentially the components of creating a new command are:

* **Run actions on Indigo server**: Your command can be run on the Indigo server, which is considered local, or it can run on any Mac that has `Remote Login` and `Remote Apple Events` enabled in its sharing preferences
* **Credentials**: Allows you to enter a manual login for this command or select any of your [Saved Connections](https://github.com/Colorado4Wheeler/Mac-Commander/wiki/Saved-Connections)
* **Remote Mac IP Address | User Name | Password**: If you do not check the box to run on the Indigo server then you will need to provide the IP address of the remote machine as well as an **administrative** user account and password
* **Poll computer to determine On/Off state**: Enabling this will set the plugin to communicate with the destination computer at regular intervals to see if an application is running or not.  If it is running then the device will represent itself as on, otherwise it will represent itself as off (see below)
* **Poll information from iTunes**: Enabling this option will check iTunes at regular intervals to determine the current state, track, artist and song information
* **On Action**: The action you want to perform when you turn this device on (see below)
* **Off Action**: The action you want to perform when you turn to his device off (see below)

### Device On and Off Actions

You can perform any of the following actions for when you request this device be turned on or off:

* **Run Application**: This will run the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Quit Application**: This will quit the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Display a Message**: This will send a notification to the destination computer (see example below)
* **Start Screensaver**: This will start the screensaver on the remote computer
* **iTunes**: This allows you to control iTunes remotely using any of the commands listed in the `iTunes Action` field

### Polling

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_polling.png)

* **Polling Method**: Currently only `Application is Running` is available, which will turn the device On if the specified application is running and Off if it is not
* **Proper Application Name**: Get the state of the application you specify on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Polling Interval**: How many seconds between each polling attempt
* **Polling Method**: You can choose to poll the destination computer at all times, only when the device is turned on or only when the device is turn off

### Notification

Notifications will send a macOS notification pop up to the destination computer:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_notification.png)

And the destination will see:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_notification_message.png)