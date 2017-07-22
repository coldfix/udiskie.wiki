Troubleshooting
===============

I don't have permissions to mount/unmount/unlock a device
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

See Permissions_.

.. _Permissions: https://github.com/coldfix/udiskie/wiki/Permissions


I can't modify files on my NTFS device
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Please install the ``ntfs-3g`` driver.


Mount directories don't get deleted at shutdown
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Problem:** Directories created by auto mount don't get deleted at shutdown, drives will
be mounted to numbered directories next time (#104)

**Solution:** This can't be fixed from udiskie: udiskie is a simple userspace
client for udisks and does not have the permissions to delete the old
directories or define the mount location. This should be fixed in udisks.

**Workaround:** Make ``/media`` a tmpfs directory, so its contents will get
deleted at every reboot. Add the following line to ``/etc/fstab``: ``tmpfs
/media tmpfs nodev,nosuid,size=1M 0 0``


How do I obtain debug information?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

See `Acquiring debug information`_

.. _Acquiring debug information: https://github.com/coldfix/udiskie/wiki/Debugging-a-problem
