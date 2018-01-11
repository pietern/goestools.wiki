It would be nice to run a demodulator, packetdump, and even goesdec on a Raspberry Pi. It would be even nicer to have them run in real time. So far, I have verified that packetdump can run in real time on a Raspberry Pi 3. This tool does bit stream synchronization (through correlation with the sync word), Viterbi, and Reed-Solomon correction. It can process a 5 minute GOES-16 bit stream (HRIT has a symbol rate of 927000 symbols per second) in about 4 minute 40 seconds. This doesn't leave a lot of room for error but should be enough. The Pi 3 has a "Quad Core 1.2GHz Broadcom BCM2837 64bit CPU" so that leaves 3 more cores for the other tasks. I think it is not powerful enough to perform signal processing and that this solution would need to use the on-chip [VideoCore processor](https://en.wikipedia.org/wiki/VideoCore) (VC from hereon). I need to verify this though, because programming this processor means writing assembler from scratch, and using the CPU instead is much much much easier.

This page chronicles the configuration steps necessary to develop on the Raspberry Pi.

## Update firmware (optional)

```
sudo rpi-update
```

## Enabling the hardware watchdog

Useful when the board hangs due to a VC programming error.

Instructions from [here](https://www.raspberrypi.org/forums/viewtopic.php?t=147501&p=972709).

Verified to work on kernel 4.9.59 (as of December 18, 2017).

Add the following to `/boot/config.txt`:

```
# Activate hardware watchdog
dtparam=watchdog=on
```

Reboot to make this change take effect.

You can check if the change took effect by grepping your kernel logs:

```
$ dmesg | grep watchdog
bcm2835-wdt 3f100000.watchdog: Broadcom BCM2835 watchdog timer
```

Install `watchdog` tool:

```
sudo apt-get install -y watchdog
```

Edit `/etc/watchdog.conf` to contain:

```
watchdog-device	= /dev/watchdog
watchdog-timeout = 10
```

Enable and start watchdog service:

```
sudo systemctl enable watchdog
sudo systemctl start watchdog
```

Now if you check the status you should see something like this:

```
$ systemctl status watchdog
[...]
Dec 19 05:20:42 raspberrypi watchdog[758]: interface: no interface to check
Dec 19 05:20:42 raspberrypi watchdog[758]: temperature: no sensors to check
Dec 19 05:20:42 raspberrypi systemd[1]: Started watchdog daemon.
Dec 19 05:20:42 raspberrypi watchdog[758]: no test binary files
Dec 19 05:20:42 raspberrypi watchdog[758]: no repair binary files
Dec 19 05:20:42 raspberrypi watchdog[758]: error retry time-out = 60 seconds
Dec 19 05:20:42 raspberrypi watchdog[758]: repair attempts = 1
Dec 19 05:20:42 raspberrypi watchdog[758]: alive=/dev/watchdog heartbeat=[none] to=root no_act=no force=no
Dec 19 05:20:42 raspberrypi watchdog[758]: watchdog now set to 10 seconds
Dec 19 05:20:42 raspberrypi watchdog[758]: hardware watchdog identity: Broadcom BCM2835 Watchdog timer
```

## Disable automatic updates

This can put unexpected load on the system when you don't want it...

```
sudo systemctl stop apt-daily-upgrade.timer
sudo systemctl stop apt-daily.timer
sudo systemctl disable apt-daily-upgrade.timer
sudo systemctl disable apt-daily.timer
```

## Cross compilation

(these are partial notes)

This assumes you're using Raspbian.

Use `apt-get download` to download deb files of the following packages:

* librtlsdr0
* librtlsdr-dev
* libairspy0 (if needed)
* libairspy-dev (if needed)
* libudev1
* libusb-1.0-0
* libusb-1.0-0-dev

Use `dpkg-deb --extract` to extract them in the sysroot of your Raspberry Pi toolchain.

Raspbian is based on Debian and has multiarch support. The libraries that you just installed won't be visible to the toolchain linker, since they're extracted in a subdirectory called `arm-linux-gnueabihf` (both in `/lib` and `/usr/lib`). To "fix" this, move all files from this subdirectory to `/lib` and `/usr/lib`, respectively. Also make sure to update any symlinks they may have installed.

## Blacklist RTL2832 related kernel modules

Add a file `/etc/modprobe.d/blacklist-rtl2832.conf` with contents:

```
blacklist dvb_usb_rtl28xxu
blacklist rtl2832
```