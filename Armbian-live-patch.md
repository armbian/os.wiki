Sometimes we need to fix minor issues like changing the key or fixing other small problem on live OS.

Armbian OS has two variants to run a patch:

### Trigger
- when running `apt update & apt upgrade`
- in the process of booting

### Action

It downloads and executes this script https://github.com/armbian/os/blob/main/live-patch/01-pre-apt-upgrade.sh

In order to update, change files:
https://github.com/armbian/os/tree/main/live-patch

Uploading to CDN is done automatically.