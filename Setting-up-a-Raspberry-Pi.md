Going from an empty SD card to a Raspberry Pi running goesrecv requires a few steps.

## Raspbian

Download Raspbian [here](https://www.raspberrypi.org/downloads/raspbian/). This page also contains instructions to write it to an SD card (so I'm not repeating those here).

If you want to run this Pi without monitor (headless mode), you need to enable SSH access. You can do this by adding an empty file named `ssh` to the boot partition. This is the first and smaller of the two partitions that make up the Raspbian image. With this file in place, SSH will be started upon booting the Pi, and you can login over the network using the username `pi` and password `raspberry`.

