*udiskie* requires permission for some polkit_ actions which are usually
granted when using a desktop environment. If your login session is not
properly activated you may need to customize your polkit settings. Create the
file ``/etc/polkit-1/rules.d/50-udiskie.rules`` with the following contents:

.. code-block:: javascript

    polkit.addRule(function(action, subject) {
      var YES = polkit.Result.YES;
      // NOTE: there must be a comma at the end of each line except for the last:
      var permission = {
        // required for udisks1:
        "org.freedesktop.udisks.filesystem-mount": YES,
        "org.freedesktop.udisks.luks-unlock": YES,
        "org.freedesktop.udisks.drive-eject": YES,
        "org.freedesktop.udisks.drive-detach": YES,
        // required for udisks2:
        "org.freedesktop.udisks2.filesystem-mount": YES,
        "org.freedesktop.udisks2.encrypted-unlock": YES,
        "org.freedesktop.udisks2.eject-media": YES,
        "org.freedesktop.udisks2.power-off-drive": YES,
        // required for udisks2 if using udiskie from another seat (e.g. systemd):
        "org.freedesktop.udisks2.filesystem-mount-other-seat": YES,
        "org.freedesktop.udisks2.encrypted-unlock-other-seat": YES,
        "org.freedesktop.udisks2.eject-media-other-seat": YES,
        "org.freedesktop.udisks2.power-off-drive-other-seat": YES
      };
      if (subject.isInGroup("storage")) {
        return permission[action.id];
      }
    });

This configuration allows all members of the *storage* group to run
udiskie.

The *XXX-other-seat* class of permissions is required for cases where a device
is accessed from another login session. This includes, for example,

- running udiskie over SSH
- running udiskie as systemd service
- using a udev rule to unlock a device

.. _polkit: http://www.freedesktop.org/wiki/Software/polkit/


PolicyKit
~~~~~~~~~

Some systems still run on polkit's predecessor PolicyKit_, which has a
different config format. For example, to authorize members of the *storage*
group to use udiskie with the UDisks1, create the file
``/etc/polkit-1/localauthority/50-local.d/10-udiskie.pkla`` with the following
content:

.. code-block:: cfg

    [udiskie]
    Identity=unix-group:storage
    Action=org.freedesktop.udisks.filesystem-mount;org.freedesktop.udisks.luks-unlock;org.freedesktop.udisks.drive-eject;org.freedesktop.udisks.drive-detach
    ResultAny=yes

.. _PolicyKit: http://www.freedesktop.org/wiki/Software/PolicyKit/
