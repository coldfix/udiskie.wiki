Before you set off to install udiskie the hard way, look if there is a package
for your distribution:

.. code-block:: bash

    sudo pacman -S udiskie                  # Archlinux
    sudo apt-get install python3-udiskie    # Debian (unstable/testing)
    sudo dnf install python3-udiskie        # Fedora 23
    sudo emerge sys-fs/udiskie              # Gentoo (outdated udiskie version)
    sudo slpkg -s sbo udiskie               # Slackware

(slpkg_ installs the udiskie from slackbuilds_)

.. _slpkg: https://github.com/dslackw/slpkg
.. _slackbuilds: http://slackbuilds.org/repository/14.1/system/udiskie/?search=udiskie

You should also install a notification daemon (I personally recommend
``xfce4-notifyd``) or disable notifications in udiskie (``udiskie -N`` or set
``notify: false`` in the config file).


OS specific guides
~~~~~~~~~~~~~~~~~~

There are OS specific guides on how to setup udiskie manually:

- `Ubuntu/Debian installation guide`_
- `Installing from github or a local checkout (archlinux)`_

.. _`Ubuntu/Debian installation guide`: Ubuntu-Debian-installation-guide
.. _`Installing from github or a local checkout (archlinux)`: Installing-from-github-or-local-checkout-(non-root-installation)


Manual installation
~~~~~~~~~~~~~~~~~~~

First grep the following required runtime dependencies:

- setuptools_
- PyGObject_
- UDisks_ (UDisks1 or UDisks2)
- docopt_ (can automatically be installed by pip)

Optional runtime dependencies:

- GTK3 (+introspection) for tray icon and password prompt. GTK2 also works if not using the tray icon.
- libnotify (+introspection)
- the notification daemon of your choice
- PyYAML_ for config file (can automatically be installed by pip)
- python-keyutils_ 0.3 to cache passwords

Optional build time dependencies:

- gettext_ to build translation files (during setup step)
- asciidoc_ to build man page


Access to system resources is mediated using PyGObject_, which is why some
packages need to be built with *+introspection*. Check the contents of the
folder ``/usr/lib/girepository-1.0/`` (or similar). There should be the
following typelibs:

- Gio-2.0
- GLib-2.0
- Gtk-3.0
- Notify-0.7

If you installed the above dependencies, but some of the typelibs are
missing they might be distributed in separate packages.


Once you have installed all dependencies, use pip to download and install
*udiskie* itself::

    # from PyPI:
    pip install udiskie

    # from a local checkout:
    pip install .

.. _wiki: https://github.com/coldfix/udiskie/wiki
.. _setuptools: https://pypi.python.org/pypi/setuptools/
.. _UDisks: http://www.freedesktop.org/wiki/Software/udisks
.. _PyGObject: https://wiki.gnome.org/Projects/PyGObject
.. _PyYAML: https://pypi.python.org/pypi/PyYAML
.. _python-keyutils: https://pypi.python.org/pypi/keyutils/0.3
.. _docopt: http://docopt.org/
.. _gettext: http://www.gnu.org/software/gettext/
.. _asciidoc: http://asciidoc.org/


GTK Icons
~~~~~~~~~

*udiskie* comes with a set of themeable custom Tango-style GTK icons for its
tray icon menu. The setup script tries to install the icons into GTK's default
hicolor theme. Typically this is located in ``/usr/share/icons/hicolor``. If
you have any problems with this or you need a custom path you can manually do
it like so:

.. code-block:: bash

    cp ./icons/scalable /usr/share/icons/hicolor -r
    gtk-update-icon-cache /usr/share/icons/hicolor

When doing a local installation, for example in a virtualenv, you can
manually change the installation prefix for the icon data files like so:

.. code-block:: bash

    python setup.py install --install-data ~/.local
