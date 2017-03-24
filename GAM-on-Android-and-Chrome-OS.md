1. Install [GNURoot Debian](https://play.google.com/store/apps/details?id=com.gnuroot.debian) from Play Store.
1. On first startup, GNURoot will initialize a whole bunch of stuff,  let it do it’s thing.
1. Run

    `apt upgrade`

    and say Y to update packages.
1. Run

    `apt install curl python execstack xz-utils`

    `execstack -c /usr/lib/i386-linux-gnu/libffi.so.6`

1. Install GAM:

    `curl -s -S -L -O https://git.io/gam-install`

    `bash gam-install -d /usr/local/bin/`

    `echo "alias gam=/usr/local/bin/gam/gam" >> /home/.bashrc`

1. Exit existing GNURoot terminal and start a new one, GAM commands should work!