![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/Logo.png)

# Command Action

If you don't want to create virtual devices for your Mac Commands you can instead use actions.  They perform the same as a device does but do not poll or set on/off states.

## Command

The device itself has helpful instructions on how to use it:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/action_remote_command.png)

Essentially the components of creating a new command are:

* **Run actions on Indigo server**: Your command can be run on the Indigo server, which is considered local, or it can run on any Mac that has `Remote Login` and `Remote Apple Events` enabled in its sharing preferences
* **Remote Mac IP Address | User Name | Password**: If you do not check the box to run on the Indigo server then you will need to provide the IP address of the remote machine as well as an **administrative** user account and password
* **Action**: The action you want to perform when you run this action (see below)

### Device On and Off Actions

You can perform any of the following actions for when you request this device be turned on or off:

* **Run Application**: This will run the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Quit Application**: This will quit the application you specify in `Proper Application Name` on the destination computer.  Note that the name of the application must be exact, including the case and spacing
* **Display a Message**: This will send a notification to the destination computer (see example below)
* **Start Screensaver**: This will start the screensaver on the remote computer
* **iTunes**: This allows you to control iTunes remotely using any of the commands listed in the `iTunes Action` field

## Notification

Notifications will send a macOS notification pop up to the destination computer.  You can do this via the Command action or you can use the action whose only purpose is to send notifications, the result is the same.

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/action_notification.png)

And the destination will see:

![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/device_notification_message.png)
