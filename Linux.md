Random Linux notes.

# Use a modern kernel on Ubuntu:
Go to https://kernel.ubuntu.com/~kernel-ppa/mainline and look for the kernel you want.
Be sure to use the correct arc, such as amd64. Then use `wget` for headers, images and modules.
When updating from 5.12 to 5.17 I had issues with libc6, not using the `generic-headers` file and rebuilding many tools helped.
Then call `sudo dpdk -i *.deb` in the directory of installs.