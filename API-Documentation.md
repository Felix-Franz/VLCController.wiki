On this wiki page all api commands are described.

The commands are used to connect to the api running on the local system, change the `127.0.0.1` to you api IP, if it is on a remote system.

# Table of Contents

1. [Dispatcher Service](#dispatcher-service)
1. [Controller Service](#controller-service)
	1. [play](#play)
	1. [pause](#pause)
	1. [stop](#stop)
	1. [reset](#reset)
	1. [backward](#backward)
	1. [shuffle](#shuffle)
	1. [fullscreen](#fullscreen)
	1. [repeat](#repeat)
	1. [forward](#backward)
	1. [state](#state)
	1. [volume](#volume)
1. [Instances Service](#instances-service)
	1. [reconnect](#reconnect)
	1. [Single Instance Service](#single-instance-service)
		1. [instance play](#instance-play)
		1. [instance pause](#instance-pause)
		1. [instance stop](#instance-stop)
		1. [instance reset](#instance-reset)
		1. [instance backward](#instance-backward)
		1. [instance shuffle](#instance-shuffle)
		1. [instance fullscreen](#instance-fullscreen)
		1. [instance repeat](#instance-repeat)
		1. [instance forward](#instance-backward)
		1. [instance state](#instance-state)
		1. [instance volume](#instance-volume)
1. [Server Service](#server-service)
	1. [Host](#host)

***
***


## Dispatcher 

This is the star point of the api.
You only get header links to other api endpoints here.

__Command__: `GET http://127.0.0.1:8080/api`


***
***


## Controller Service

Lists header links to all controller commands.

__Command__: `GET http://127.0.0.1:8080/api/control`


***


### play

Starts playing on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/play`


***


### pause

Pauses all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/pause`


***


### stop

Stops playing on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/stop`


***


### reset

Restarts current title on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/reset`


***


### backward

Plays previous title on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/backward`


***


### shuffle

Toggles shuffle on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/shuffle`


***


### fullscreen

Toggles full screen on all player instances.

__Command__: `POST http://127.0.0.1:8080/api/control/fullscreen`


***


### repeat

Toggles repeat on all player instances

__Command__: `POST http://127.0.0.1:8080/api/control/repeat`


***


### forward

Plays next tile on all player instances

__Command__: `POST http://127.0.0.1:8080/api/control/forward`


***


### state

Outputs the current state of the master.

__Command__: `GET http://127.0.0.1:8080/api/control/state`


***


### volume

Shows the volume of the master.

__Command__: `POST GET://127.0.0.1:8080/api/control/volume`

Sets the volume of the master.

__Command__: `POST http://127.0.0.1:8080/api/control/volume`


***
***


## Instances Service

Outputs all infos about all player instances as JSON.

__Command__: `GET http://127.0.0.1:8080/api/instances`

__possible output__:
```
[
    {
        "host": "127.0.0.1",
        "name": "local_device",
        "port": 4212,
        "responseTime": 0,
        "state": "paused",
        "title": "https://mp3l.jamendo.com/?trackid=1161920&format=mp31&from=app-3dce8b55",
        "volume": 256
    },
    {
        "host": "0.0.0.0",
        "name": "fail_test",
        "port": 0,
        "responseTime": -1,
        "state": "undefined",
        "title": "no title",
        "volume": -1
    }
]
```


***


### reconnect

Reconnects all player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/reconnect`


***


### Single Instance Service

Outputs all infos about all player instances as JSON.

__Command__: `GET http://127.0.0.1:8080/api/instances/single/<instanceName>`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)

__possible output__ (for `GET http://127.0.0.1:8080/api/instances/single/local_device`):
```
[
    {
        "host": "127.0.0.1",
        "name": "local_device",
        "port": 4212,
        "responseTime": 0,
        "state": "paused",
        "title": "https://mp3l.jamendo.com/?trackid=1161920&format=mp31&from=app-3dce8b55",
        "volume": 256
    }
]
```


***


#### instance play

Starts playing on a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/play`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance pause

Pauses a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/pause`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance stop

Stops playing on a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/stop`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance reset

Restarts current title on a special player instance.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/reset`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance backward

Plays previous title on a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/backward`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance shuffle

Toggles shuffle on a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/shuffle`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance fullscreen

Toggles full screen on a special player instances.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/fullscreen`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance repeat

Toggles repeat on a special player instances

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/repeat`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


#### instance forward

Plays next tile on a special player instances

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/forward`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


### instance state

Outputs the current state of the special player instance.

__Command__: `GET http://127.0.0.1:8080/api/instances/single/<instanceName>/state`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***


### instance volume

Shows the volume of a special player instance.

__Command__: `POST GET://127.0.0.1:8080/api/instances/single/<instanceName>/volume`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)

Sets the volume of a special player instance.

__Command__: `POST http://127.0.0.1:8080/api/instances/single/<instanceName>/volume`

__Parameter__:
* instanceName: Name of the instance as provided in [player.json](Config:-VLC)


***
***


## Server Service

Shows all endpoints with server information.

__Command__: `GET http://127.0.0.1:8080/api/server`


***


### Host

Shows all host adresses of the server.
The qr value is a link to a qr code with a link to this host address.

__Command__: `GET http://127.0.0.1:8080/api/server/host`

__possible output__:
```
[
    {
        "host": "http://1.2.3.4:8080",
        "qr": "http://127.0.0.1:8080/api/server/host/0"
    },
    {
        "host": "http://[abcd:0:0:0:0:abcd:abcd:abcd]:8080",
        "qr": "http://127.0.0.1:8080/api/server/host/1"
    }
]
```

__Command__: `GET http://127.0.0.1:8080/api/server/host/0`

__possible output__: QR code representation of host address 0