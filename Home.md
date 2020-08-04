Welcome to the myHomeCAN-srv wiki!

## server start

1. make sure can0 is up via 'ifconfig'
2. node index.js

## config/homeconfig.json

Configuration of smart home devices. This json-file is parsed and used for logic and web interface layout.
* The first level is interpreted as floors.
* The second level is interpreted as rooms.
* The rooms finally contain a list of the smart devices. At this level only predefined key strings are allowed.
* An item can be uniquely identified by [floor][room][device_key]

Currently supported types are
* [light](#light)
* [heating](#heating)
* [shutter](#shutter)
* [receptacle](#receptacle)
* [valve](#valve)
* [tank](#tank)

Sample configuration:

```js

{
  "EG":{
    "Kueche":{
      "Esstisch":{
        "type": "light"
      },
      "Fenster Spuele":{
        "type": "shutter"
      }
    }
  }
}

```

### light

Device type 'light'.

Sample:
```js
"Esstisch": {
        "type"      : "light",
        "out_addr"  : "61.1.1",
        "rm_addr"   : ["81.1.1"],
        "man_addr"  : ["81.1.2"]
      }
```

| Key           | Description | Datatype |
| ------------- |-------------|-----|
| type          | device type | string  |
| out_addr      | network address of output. format: <_id_>.<code>.<_subid_>, where <_subid_> is zerobased | string |
| rm_addr       | network address of feedback light. format: <_id_>.<code>.<_subid_>, where <_subid_> is zerobased | array of string  |
| man_addr | network address of manual control button. format: <_id_>.<code>.<_subid_>, where <_subid_> is zerobased | array of string  |

### heating

```js
"Fenster_Auffahrt": {
        "type"          : "heating",
        "actval_addr"   : "01000001.1",
        "ctrl_val_addr" : "01100001.6"
      }
```

### shutter

```js
"Auffahrt": {
        "type"          : "shutter",
        "out_up_addr"   : "61.2",
        "out_down_addr" : "61.3",
        "man_up_addr"   : "81.4",
        "man_down_addr" : "81.5"
      }
```
### receptacle

```js
"Arbeitsflaeche": {
        "type"          : "receptacle",
        "out_addr"      : "62.2",
        "man_addr"      : "82.4"
      }
```

# debug

Set debug log level via environment

`export MYHOMECANDEBUG='server can'`

http://nodesource.com/blog/running-your-node-js-app-with-systemd-part-1/

# 4.1	Einrichtung service
sudo systemctl restart myhomecan
oder 
sudo service myhomecan restart
Datei: /lib/systemd/system/myhomecan.service
```js
[Unit]
Description=myHomeCAN-srv
Documentation=https://github.com/gixxerPS/myHomeCAN-srv
After=network.target

[Service]
Environment=
Type=simple
User=pi
ExecStart=/usr/local/bin/node /home/pi/myHomeCAN-srv/index.js
Restart=on-failure
WorkingDirectory=/home/pi/myHomeCAN-srv

[Install]
WantedBy=multi-user.target
```
