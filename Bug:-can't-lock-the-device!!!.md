### Oplossing:

De camera kan niet gelockt worden.
* Type `sudo killall gvfs-gphoto2-volume-monitor`
* Reconnect de camera

Dit zal je telkens moeten doen als je de bug ervaart.

Fix dat niet getest is.
* Type `sudo chmod -x /usr/lib/gvfs/gvfs-gphoto2-volume-monitor`

Hiermee kan het proces niet gestart worden.