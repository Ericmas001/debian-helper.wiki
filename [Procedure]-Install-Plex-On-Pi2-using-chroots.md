###References:

* [Cubox-i / Plex Wheezy](https://bitbucket.org/inkubux/cubox-i/wiki/edit/Plex%20Wheezy)
* [SKIPPING CERTIFICATE CHECKS WITH WGET](https://redfern.me/skipping-certificate-checks-with-wget/)
* [What's So Great About Sudoedit?](http://www.wingtiplabs.com/blog/posts/2013/03/13/sudoedit/)

### Required:

 * Snippet: [Setup-sudoedit](https://github.com/Ericmas001/debian-helper/wiki/%5BSnippet%5D-Setup-sudoedit)
 * Procedure: [Automount Ext4 from Usb Stick](https://github.com/Ericmas001/debian-helper/wiki/%5BProcedure%5D-Automount-Ext4-Usb-Stick)

***

# Install Plex Media Server into a chroot

## Setup the chroot environment
```
sudo apt-get install debootstrap
sodu debootstrap --no-check-gpg --arch=armel wheezy /external/hera/chroots/wheezy-armel ftp://ftp.debian.org/debian/
```

## Setup bind mounts to make it easy 

In your main system add the following lines in your /etc/fstab

```
# Chroot bind mounts
/home            /external/hera/chroots/wheezy-armel/home            none bind 0 0
/mnt             /external/hera/chroots/wheezy-armel/mnt             none bind 0 0
/tmp             /external/hera/chroots/wheezy-armel/tmp             none bind 0 0
/proc            /external/hera/chroots/wheezy-armel/proc            proc defaults 0 0
/dev             /external/hera/chroots/wheezy-armel/dev             none bind 0 0
/dev/pts         /external/hera/chroots/wheezy-armel/dev/pts          none bind 0 0
```

## Mount your fiesystem
```
sudo mount -a
```



# Installing plex in your chroot

## Go in your chroot
```
sudo chroot /external/hera/chroots/wheezy-armel/
```
## Add chroot indication in prompt
```
echo wheezyArmel > /etc/debian_chroot
```
Exit and reenter in your chroot and your prompt will look like this: (wheezyArmel)root@cubox-i:
```
exit
sudo chroot /external/hera/chroots/wheezy-armel/
```

## Correct the locales
```
apt-get install locales
locale-gen en_US en_US.UTF-8 hu_HU hu_HU.UTF-8
dpkg-reconfigure locales
```

## Fix some ischroot issues

```
dpkg-divert --divert /usr/bin/ischroot.debianutils --rename /usr/bin/ischroot
ln -s /bin/true /usr/bin/ischroot
```

## Download and extract plex
I did pick as a base the Drobo build which is compatible arm / armel architechture
https://plex.tv/downloads

```
cd /tmp
mkdir plex
cd plex
wget https://downloads.plex.tv/plex-media-server/0.9.11.7.803-87d0708/plex.tgz --no-check
tar -zxvf plex.tgz 
mkdir -p /opt/plex/
mv Application/ /opt/plex
mkdir -p "/opt/plex/Library/Application Support"
```

Create a plex launcher
```
nano /usr/local/bin/plexmediaserver
```
Paste this inside
```
#!/bin/sh
SCRIPTPATH=/opt/plex/Application
export LD_LIBRARY_PATH="${SCRIPTPATH}"
export PLEX_MEDIA_SERVER_HOME="${SCRIPTPATH}"
export PLEX_MEDIA_SERVER_MAX_PLUGIN_PROCS=6
export LC_ALL="en_US.UTF-8"
export LANG="en_US.UTF-8"
export PLEX_MEDIA_SERVER_APPLICATION_SUPPORT_DIR="/opt/plex/Library/Application Support"
ulimit -s 3000
/opt/plex/Application/Plex\ Media\ Server
```

Make it executable

```
chmod +x /usr/local/bin/plexmediaserver
```


Check that plex is running correctly from inside the chroot
```
plexmediaserver &
```

You should have access to your plex server at the following address
```
http://<<Your IP Address>>:32400/web/index.html
```

## Make plex startable from the host system

Go back to your host system (exit the chroot)
```
exit
```

Install dchroot
```
sudo apt-get install dchroot
```

edit (or create) /etc/dchroot.conf 
```
sudoedit /etc/dchroot.conf
```

and add
```
# wheezyArmel chroot
wheezyArmel /external/hera/chroots/wheezy-armel
```

edit /etc/schroot/schroot.conf 
```
sudoedit /etc/schroot/schroot.conf 
```

and add 
```
[wheezy-armel]
description=Contains the PLEX  program
aliases=wheezyArmel
directory=/external/hera/chroots/wheezy-armel
```

Now you should be able to start plex from the main host with the folowing command

```
sudo dchroot -c wheezyArmel -d /usr/local/bin/plexmediaserver --directory /
```

## Make plex start seamlessly

Create a chroot "caller"

```
sudoedit /usr/local/bin/do_chroot
```

paste the following

```
#!/bin/sh
ARGS=""
for i in "$@" ; do
ARGS="$ARGS '$i'"
done

exec dchroot -c wheezyArmel -d -q "`basename $0`" "$ARGS" --directory /
```

Make it executable

```
sudo chmod +x /usr/local/bin/do_chroot
```

Make a link to plexmediaserver.
```
sudo ln -s /usr/local/bin/do_chroot /usr/local/bin/plexmediaserver
```

This looks like black magic, but the do_chroot will read the link name from the prompt and execute the same command in the chroot environment


Now you should be able to seamlessly start plex from the main host
```
plexmediaserver &
```



# Auto start plex with your cubox-i

Create an init.d script

```
sudoedit /etc/init.d/plexmediaserver
```

Paste the following
```
#!/bin/sh
### BEGIN INIT INFO
# Provides:          plexmediaserver
# Required-Start:    $remote_fs $syslog $networking
# Required-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Plex Media Server
# Description:       Plex Media Server for Linux,
#                    More information at http://www.plexapp.com
#                    Many thanks to the great PlexApp team for their wonderfull job !
# Author:            Cedric Quillevere / origin@killy.net
# Rewamped           Christian Svedin / christian.svedin@gmail.com
# Adapted (cubox-i)  Francis Belnger / francis.belanger@gmail.com
# Version:           1.2
### END INIT INFO

# Read configuration variable file if it is present
[ -r /etc/default/plexmediaserver ] && . /etc/default/plexmediaserver

test -f "/usr/local/bin/plexmediaserver" || exit 0

plex_running=`ps ax | grep "/opt/plex/Application/Plex Media Server" | awk '{ print $1 }' | wc -l`


case "$1" in
    start)
        if [ "$plex_running" -gt 1 ]; then
                echo "Plex already running..."
                exit 0
        fi
        echo -n "Starting Plex Media Server: "
        su -l $PLEX_MEDIA_SERVER_USER -c "/usr/local/bin/plexmediaserver &" >/dev/null 2>&1
        sleep 1
        echo "done"
        ;;
    stop)
        if [ "$plex_running" -eq 1 ]; then
                echo "Plex Media Server is not running (no process found)..."
                exit 0
        fi
        echo -n "Killing Plex Media Server: "
        # Trying to kill the Plex Media Server itself but also the Plug-ins
        ps ax | grep "Plex Media Server" | awk '{ print $1 }' | xargs kill -9 >/dev/null 2>&1
        ps ax | grep "Plex DLNA Server" | awk '{ print $1 }' | xargs kill -9 >/dev/null 2>&1
        sleep 1
        echo "done"
        ;;
    restart)
        sh $0 stop
        sh $0 start
        ;;
    status)
        if [ "$plex_running" -gt 1 ]; then
                echo "Plex Media Server process running."
        else
                echo "It seems that Plex Media Server isn't running (no process found)."
        fi
        ;;
    *)
        echo "Usage: $0 {start|stop|restart|status}"
        exit 1
        ;;
esac

exit 0
```

Make it executable

```
sudo chmod +x /etc/init.d/plexmediaserver
```

Update rc to enable your new script
```
sudo update-rc.d plexmediaserver defaults
```

Reboot and voilà Plex should start automatically with your cubox.

#### ** If you have issues loading the plex interface, try to delete the cache folder **
```
sudo rm -rf "/opt/plex/Library/Application Support/*"
```