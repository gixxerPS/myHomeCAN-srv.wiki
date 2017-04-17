Welcome to the myHomeCAN-srv wiki!

a little bit of description of the server concept...
coming soon...

## config/homeconfig.json

Configuration of smart home devices. This json-file is parsed and used for logic and web interface layout.
* The first level is interpreted as floors.
* The second level is interpreted as rooms.
* The rooms finally contain a list of the smart devices. At this level only predefined key strings are allowed.

Currently supported types are
* light
* heating
* shutter
* receptacle

Sample configuration:

```js

{
  "EG":{
    "Kueche":{
      "light":{
        "<device setup here>"
      }
    }
  }
}