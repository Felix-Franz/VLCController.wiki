Every instance of VLC that should be added to the vlccontroller need to be configured as shown here.

1. If VLC Mediaplayer is not installed [download](https://www.videolan.org/vlc/) and install it on your device.
1. Start VLC Mediaplayer
1. Open up _Tools _ menu → _Preferences_
1. Tick _ShowSettings_ → _All_ in the bottom left corner
1. In the left side bar go to _Interface_ → _Main interfaces_
1. Tick telnet<br />![](https://github.com/Felix-Franz/VLCController/blob/5f5802eea5b59c38c4c4c5c64a1d460bc53df003/bin/docs/1.PNG)
1. In the left side bar go to _Interface_ → _Main interfaces_ → Lua
1. Set all _Lua Telnet_ settings<br />![](https://github.com/Felix-Franz/VLCController/blob/5f5802eea5b59c38c4c4c5c64a1d460bc53df003/bin/docs/2.PNG)
	* Host: Network-IP of the device ([what's my ip?](http://ipecho.net/localip.html))
	* Port: You can use the default port
	* Password: Choose one but remember, everyone on your network having this password is able to control VLC!
	* > These settings must also been set to the [configuration of VLCController](./Config:-VLC).
1. optional: Hide file name (displayed at the starting of a video) & control notifications on playback screen
	1. Tick _ShowSettings_ → _Simple_ in the bottom left corner
	1. In the left side bar go to _Subtitles & OSD_ → _Main interfaces_
	1. Disable all _On Screen Display_ Settings
		* Disable _Enable On Screen Display_
		* Disable _Show media title on video start_
1. Hit the _save_ button
1. Restart VLC Mediaplayer
1. > Don't forget to add this device in the [configuration of VLCController](./Config:-VLC)