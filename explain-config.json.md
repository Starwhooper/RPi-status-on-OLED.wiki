# The File itself:
## copy of current config file
```
{
	"lcddriver": "waveshare144",
	"backgroundcolor": "BLACK",
	"defaultfontcolor": "WHITE",
	"boxmarginleft": 27,
	"components": [
		"hostname",
		"currentdate",
		"currenttime",
		"ip",
		"ping",
		"board",
		"cpu",
		"ram",
		"gpu",
		"temperatur",
		"sd",
		"lastimage"
	],
	"checkforlatestfile": "/mnt/%HOSTNAME%/_image/*.zip",
	"imagerefresh": 0.8,
	"localpingdestination": "",
	"picturesaveintervall": 3600,
	"pingintervall": 300,
	"remotepingdestination": "8.8.8.8",
	"rotate": 90,
	"saveimagedestination": "/mnt/status_%HOSTNAME%.png",
	"scrollingtextwait": 5,
	"ttffont": "/opt/RPi-status-on-OLED/font/Courier Prime Bold.ttf"
}
```

## structur

_wip_

# parameter

## lcddriver

default: "waveshare144"

Name of the directory for additonal files from other sources that i collected to support more displays. Currently is only the 1.44" HAT from Waveshare supported.

## backgroundcolor

default: "BLACK"

set the Background to black, you can use all 140 html colornames: [W3C HTML Color Names](https://www.w3schools.com/tags/ref_colornames.asp)

##defaultfontcolor

default: "WHITE"

## boxmarginleft

default: 27

width between left border of screen and left border of provided infomration

## components

default: "hostname","currentdate","currenttime","ip","ping","board","cpu","ram","gpu","temperatur","sd","lastimage"

### hostname

Hostname as title

### currentdate

Current system date

### currenttime

Current system time

### ip

provide first network IP Address

### ping

pings local and remote destination

### board

Details about Raspberry Pi Modell and Version

### cpu

bar about cpu workload

### ram

bar about available, used RAM and from GPU reserved RAM

### gpu

size of from GPU reserved RAM

### temperatur

temperatur of CPU core

### sd

bar about SD Card Size, used size and color about status. red means the SD is to small, purple means the SD it to big

### lastimage

checked a folder and provide the newest one. I used it to know the newest system backup image file

## checkforlatestfile

default: "/mnt/%HOSTNAME%/_image/*.zip"

needed for component lastimage

## imagerefresh

default: 0.8

how often should the screen refreshed per second.

## localpingdestination

default: ""

needed for component ping to know who should ping to check LAN. In case its empty, it pings the gateway on ip x.y.z.1

## picturesaveintervall

default: 3600

how often should a copy of screen stored to storage. 3600 means 3600 seconds means 1 hour 

## pingintervall

default: 300,

needed for component ping to know how often it try ping. 300 means 300 seconds means 5 minutes

## remotepingdestination

default: "8.8.8.8"

needed for component ping to know who should ping to check Internet connection. 8.8.8.8 is a dns from google

## rotate

default: 90

rotate screen 90 degrees (0, 180 and 270 is also possible)

## saveimagedestination

default: "/mnt/status_%HOSTNAME%.png"

the location to save the images from picturesaveintervall

## scrollingtextwait

default 5

used from "lastimage" to pause the image name scrolling

## ttffont

default: "/opt/RPi-status-on-OLED/font/Courier Prime Bold.ttf"

used from component hostname to use prettier font. You may use any other TTF file or remove it and get the _ugly_ default font.