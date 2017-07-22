One frequently asked question is whether udiskie exposes a python API that can
be used inside python scripts.

Because of the way that udiskie is implemented, there is currently no
convenienty python API. This is mostly due to the fact that udiskie is based
on a homebrewn async layer. (I would prefer too to have a python API that is
useful for outsiders and may reconsider)

However, udiskie is just a thin client for *UDisks* which provides a
well-documented `UDisks2 DBus API`_. There is also a `UDisks2 PyGI binding`_ which
provides a higher-level API and allows to avoid a low-level access using a
generic DBus library.

.. _UDisks2 DBus API: http://udisks.freedesktop.org/docs/latest/
.. _UDisks2 PyGI binding: http://lazka.github.io/pgi-docs/index.html#UDisks-2.0

The following example shows how to synchronously mount and unmount a device in
python using PyGI to access the DBus API:

.. code-block:: python

    from gi.repository import Gio

    proxy = Gio.DBusProxy.new_for_bus_sync(
        Gio.BusType.SYSTEM,
        Gio.DBusProxyFlags.NONE,
        info=None,
        name='org.freedesktop.UDisks2',
        object_path='/org/freedesktop/UDisks2/block_devices/sdb1',
        interface_name='org.freedesktop.UDisks2.Filesystem',
        cancellable=None,
    )

    proxy.Mount('(a{sv})', {})
    proxy.Unmount('(a{sv})', {})

For more information, see the `PyGI Gio documentation`_. For more examples
take a look at the udiskie source itself. In particular, consider the modules
`udiskie.dbus`_, `udiskie.async_`_, `udiskie.udisks2`_.

.. _PyGI Gio documentation: http://lazka.github.io/pgi-docs/index.html#Gio-2.0
.. _udiskie.dbus:           https://github.com/coldfix/udiskie/blob/master/udiskie/dbus.py
.. _udiskie.async_:         https://github.com/coldfix/udiskie/blob/master/udiskie/async_.py
.. _udiskie.udisks2:        https://github.com/coldfix/udiskie/blob/master/udiskie/udisks2.py
