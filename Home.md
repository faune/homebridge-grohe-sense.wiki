Welcome to the homebridge-grohe-sense wiki!

# Troubleshooting

Try the following steps if this does not work as expected

## Remove cached accessories

From the Homebridge UI try and remove any cached Grohe Sense accessories:

`(...) -> Homebridge Settings -> Remove single cached accessory`

Remove all Sense related accessories, and restart Homebridge for effects to take place. Dont worry, your sensor data will be re-created upon next reboot.

## Enable debug

Interesting data can be displayed in the debug log, but this must be explicitly enabled:

`(...) -> Homebridge Settings -> Homebridge debug mode`

Restart Homebridge for effects to take place.