In cases where udiskie doesn't behave as expected, there are multiple possibilities where the problem may be located:

- problem in udiskie or with its config file
- problem in udisks
- polkit permissions not configured apropriately
- bad interaction with udev rules
- incorrect usage of the dbus protocol
- problem on lower level (kernel or even device)

Therefore, when trying to find a solution for an issue it will often be necessary to have more information than just a plain description of the problem. Here are a few instructions to obtain possibly relevant debug information:

(These are loosely sorted in order of likeliness that they are relevant: there is probably no need to look at `udevadm` when udiskie raises an exception.)

## udiskie

Start udiskie from the command line using the `-v` parameter and watch the output, e.g.:

```
udiskie -v
```

To hook into the python debugger, add the line `import pdb; pdb.set_trace()` in the udiskie source at the relevant location. This is often better and easier than using logging to reason about the program execution.


## udisks

`udisksctl monitor` provides very useful debug information regarding what's happening in the udisks2 daemon - including some information about device properties visible on the dbus interface.

There is also `journalctl -n 20 -f -u udisks2.service` to monitor the udisks journal which may be useful in many cases.

## polkit

Add a polkit rule at `/etc/polkit-1/rules.d/10-udisks.rules` to log which permissions are queried:

```javascript
polkit.addRule(function(action, subject) {
  var prefix = "org.freedesktop.udisks";
  if (action.id.slice(0, prefix.length) == prefix)
    polkit.log(action.id);
});
```

Then monitor the polkit output via `journalctl -n 20 -f -u polkit.service`

## udev

It's often useful to have more information about a specific device, using e.g. `udevadm info /dev/sdb1`.

To show what's happening while adding/removing devices, use `udevadm monitor` or even `udevadm monitor --env`.

## dbus

To monitor how udiskie (or other applications) actually talks to udisks, you can use `gdbus monitor --system --dest org.freedesktop.UDisks2`.