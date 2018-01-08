# Installation of release 2.x

> Software is currently very buggy on Linux!

## Installation

1. Install Java 8 or later
	1. Windows: Use the Installer from the [offical Java website](http://java.com)
	1. Linux: ```bash sudo apt-get install openjdk-8-jre ```
1. Download the [latest 2.x version of VLCController](../releases)
1. Extract downloaded zip file

## Configuration

1. [Set up your VLC instances](Setting-up-VLC)
1. [Add VLC Instances to VLCController configuration](./Config:-VLC)
1. [Change VLCController Settings](./Config:-Settings)

## First Run

1. Open your VLCController Installation Folder
1. Use one of the start files to start the application
	1. Windows: start.bat
	1. Linux: start.sh
1. After a short time VLCController is started and you can visit the web page locally via [127.0.0.1:8080](http://127.0.0.1:8080) in any browser (if you didn't change the config file). The browser should be opened automatically if you did not change the config.
1. You can also access this webpage from any other device in the same network using the local IP ([what's my IP?](http://ipecho.net/localip.html)). Just go to _Connect the Server_ on the previous opened web page and scan the QR Code or use the displayed address.

## Add to Homescreen

To run this app like a native app you can add this app to you homescreen.

This is possible tue Chrome or Safari.
Just go to the webpage and press _Add to homescreen_ in your browser menu.

It would look like this:

<img width="30%" src="https://user-images.githubusercontent.com/19151014/32509530-d5839116-c3ed-11e7-918c-5af8c768d29a.png"/>
<img width="30%" src="https://user-images.githubusercontent.com/19151014/32509531-d59cf8cc-c3ed-11e7-959b-13752de222a3.png"/>
<img width="30%" src="https://user-images.githubusercontent.com/19151014/32509529-d5564f4e-c3ed-11e7-8ac8-3d553d31d1be.png"/>

## Stop Application

1. Use Ctrl+C in the command window


***

# Installation of release 1.x

## basic usage

1. Install Java 8 or later
	1. Windows: Use the Installer from the [offical Java website](http://java.com)
	1. Linux: ```bash sudo apt-get install openjdk-8-jre ```
1. Download the [latest 1.x Version of VLCController](../releases/1.2.4)
1. Extract it
1. run VLC media player
1. change config of VLC media player as shown in the docs folder of your extracted file with HostIP: 127.0.0.1
1. start the software
1. test the software on the command line
1. start 127.0.0.1:8080 in a browser

## advanced usage

For more information look at the README.txt located in the conf folder.