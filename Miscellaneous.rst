
:Problem:       Directories created by auto mount don't get deleted at shutdown,
                drives will be mounted to numbered directories next time (#104)
:Remark:        udiskie is a simple userspace client for udisks and does not
                have the permissions to delete the old directories or define
                the mount location. This should be fixed in udisks.
:Workaround:    Make ``/media`` a tmpfs directory, so its contents will get
                deleted at every reboot. Add the following line to
                ``/etc/fstab``: ``tmpfs /media tmpfs nodev,nosuid,size=1M 0 0``

