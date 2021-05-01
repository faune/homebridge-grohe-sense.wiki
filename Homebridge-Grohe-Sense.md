Welcome to the homebridge-grohe-sense wiki!

# Troubleshooting

Try the following steps if the plugin does not work as expected

## Remove cached accessories

Plugin characteristics used have changed a bit over the course of this plugin, and the only way to fix problems related to this is to remove the cached accessories from Homebridge. If you don't do this, a cached accessory will display characteristics that are no longer in use by the plugin.

Fixing this is relatively straight forward: From the Homebridge UI try and remove any cached Grohe Sense accessories:

`(...) -> Homebridge Settings -> Remove single cached accessory`

Remove all Sense related accessories, and restart Homebridge for effects to take place. Dont worry, your sensor data will be re-created upon next reboot but you may need to re-assigned the Sense devices to their respective rooms in the Home app.

## Enable debug and SHTF mode

Interesting data can be displayed in the debug log, but this must be explicitly enabled:

`(...) -> Plugin Settings -> Advanced -> Enable SHTF mode`

`(...) -> Homebridge Settings -> Homebridge debug mode`

SHTF mode capture even more data in raw format from the Ondus API, so this is very appreciated for debugging purpose. Restart Homebridge for effects to take place. If you would want to open an Issue, a dump of the relevant log section with the error helps pinpoint the problem.