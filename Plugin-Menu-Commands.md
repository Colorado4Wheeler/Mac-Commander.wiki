![](https://github.com/Colorado4Wheeler/WikiDocs/blob/master/Mac-Commander/Logo.png)

Quick Links:

* [Find Embedded AppleScript in Indigo](#find-embedded-applescript)

***


# Find Embedded AppleScript

The Indigo developers have said many times since version 7 that AppleScript would be removed from an upcoming (likely 7.x) version and that users should start getting their AppleScripts migrated to Python.  This may not happen until 2019 as far as we know but this utility will search through your Indigo database and find all Schedules, Action Groups and Triggers that have an embedded AppleScript and report them so you can start the process of updating your system to stop referencing Indigo in your AppleScripts.

When you run this menu option it will make a copy of your database and parse it and you will see an output in your Events window similar to this:

	EPS - Mac Commander             ### PLEASE WAIT WHILE YOUR DATABASE IS EXAMINED FOR EMBEDDED APPLESCRIPT, THIS MAY TAKE A MOMENT ###

	EPS - Mac Commander             
	The following items have an embedded AppleScript:

	Action Group: CALIBRATE Back Drapes
	Action Group: CALIBRATE Side Drapes
	Action Group: ONE SECOND - Side
	Action Group: ONE SECOND - Back
	Action Group: CALIBRATE Bedroom Drapes
	Action Group: ONE SECOND - Master Bedroom
	Action Group: New Appt
	Action Group: ical test
	Action Group: Todays Appointments
	Action Group: Tomorrows Appointments
	Action Group: Office - Toggle Torchiere
	Action Group: Office - Toggle Desk
	Action Group: Basement - Toggle Theater
	Action Group: Basement - Toggle Sitting Area
	Action Group: Stop Plex
	Action Group: Start Plex
	Action Group: Basement Toggle
	Action Group: Basement Check
	Action Group: Greatroom Check
	Action Group: Greatroom Toggle
	Action Group: Start Plex Main
	Action Group: Stop Plex Main
	Action Group: Master Bedroom sync to KPL's
	Action Group: Purge Plex File Cache
	Action Group: Stop Plex Main Client
	Action Group: Start Plex Main Client
	Action Group: Kodi - Start
	Action Group: Kodi - Stop
	Action Group: couchPotato - Start
	Action Group: couchPotato - Stop
	Action Group: Side Drapes - Close copy
	Action Group: Side Drapes - Half copy
	Action Group: Side Drapes - Open copy
	Action Group: Side Drapes - Toggle copy
	Action Group: Back Drapes - Close copy
	Action Group: Back Drapes - Half copy
	Action Group: Back Drapes - Open copy
	Action Group: Back Drapes - Toggle copy
	Action Group: Bedrom Drapes - Half copy
	Action Group: Bedroom Drapes - Close copy
	Action Group: Bedroom Drapes - Open copy
	Schedule: Daily - Connect Airfoil Speakers
	Trigger: Greatroom KPL sync to Other KPL's
	Trigger: Greatroom Sectional sync to KPL's
	Trigger: Greatroom Wolf Lamp sync to KPL's
	Trigger: Master Bedroom Bed Button 2 On (ALL OFF)
	Trigger: Master Bedroom Bed Button 1 On (ALL ON)
	Trigger: Bedroom Deck sync to KPL's
	Trigger: Sectional Button 3 On (Table Lamp Brighten)
	Trigger: Sectional Button 4 On (Table Lamp Dim)
	Trigger: Sectional Button 8 On (Company)
	Trigger: Side Drape State sync to KPL's (disabled)
	Trigger: Sectional Button 7 Off (Movie Time)
	Trigger: Bedroom Drape State sync to KPL's
	Trigger: Bedroom Vanity Sync to KPL's
	Trigger: Bedroom Entryway Sync to KPL's
	Trigger: Bedroom (Armoir) sync to KPL's
	Trigger: Away Button Turned On
	Trigger: Back Drapes sync to KPL's
	Trigger: Bedroom Motion - Napping - Kat Gone
	Trigger: Side Drape State sync to KPL's