**Install Dependencies**
```
sudo apt-get install python-setuptools udisks python-pip python-gobject python-yaml libgio2.0 gobject-introspection libgtk2.0-0 libnotify4 gettext gir1.2-notify-0.7
```
Then simply
```
sudo pip install udiskie
```
**PolicyKit**
Edit your policy kit authorization
```
sudo pico /etc/polkit-1/localauthority/50-local.d/consolekit.pkla
```
append this:

```
[mount]
Identity=unix-user:plugdev
Action=org.freedesktop.udisks.filesystem-mount
ResultAny=yes
[unlock]
Identity=unix-user:plugdev
Action=org.freedesktop.udisks.luks-unlock
ResultAny=yes
[eject]
Identity=unix-user:plugdev
Action=org.freedesktop.udisks.drive-eject
ResultAny=yes
[detach]
Identity=unix-user:plugdev
Action=org.freedesktop.udisks.drive-detach
ResultAny=yes
```

Enjoy your udiskie.  This goes very well with JWM
[Github Repo](https://github.com/joewing/jwm)

