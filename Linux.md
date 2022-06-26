Random Linux notes.

# Use a modern kernel on Ubuntu:
Go to https://kernel.ubuntu.com/~kernel-ppa/mainline and look for the kernel you want.
Be sure to use the correct arc, such as amd64. Then use `wget` for headers, images and modules.
Then call `sudo dpdk -i *.deb` in the directory of installs.

When updating from 5.12 to 5.17 I had issues with libc6 and libssl3-dev, this is in the `generic-headers` .deb. This one is annoying and requires a `sudo apt --fix-broken install`, both after install and on reboot in 5.17.