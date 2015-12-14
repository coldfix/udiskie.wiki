Note that there is an official archlinux package that can be installed using pacman:

    sudo pacman -S udiskie

To install udiskie manually on archlinux follow the instructions on the remainder of this page. These instructions may also be useful for package maintainers.


## Dependencies

Install the following dependencies:

    # required
    pacman -S udisks2 python-gobject python-setuptools python-docopt

    # recommended
    pacman -S gtk3 libnotify gettext keyutils python-yaml
    sudo pip install keyutils

    # and a notification daemon (if you haven't already)
    sudo pacman -S xfce4-notifyd


## Remove global installations

Remove any pre-existing udiskie installations:

    sudo pacman -R udiskie
    sudo pip uninstall udiskie


## Install udiskie

Depending on your needs, choose one of the following options:

- Install the [latest stable release](https://pypi.python.org/pypi/udiskie/)

        sudo pip install udiskie

- Install the most recent commit from a github branch

        sudo pip git+git://github.com/coldfix/udiskie@master

- Install from a local checkout

        git clone git://github.com/coldfix/udiskie -b master
        cd udiskie
        sudo python setup.py install