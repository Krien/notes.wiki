I use this page to make notes on various findings on using VMs with QEMU.

# Installing QEMU
It is a good idea to built QEMU manually from the Github repository itself. This makes it easier to decide on what features you want/need, where you want to install QEMU (especially if you want to use multiple versions) and what version to use. Follow https://www.qemu.org/download/ to get a valid default QEMU installation.

## Using a specific version
When you want to use a specific version, you can use `git checkout $version #with version the signature`. Do not call `make install` or `sudo make install` unless you want to install this version as the default.

## Interesting configuration parameters
When you want to use a non-standard installation, you should add some parameters to the `./configure` command used in the QEMU guide.
Some parameters that are interesting:
* --help: shows all possible configurationss :).
* --enable-kvm: ensures that KVM is used ([What is KVM](https://www.redhat.com/en/topics/virtualization/what-is-KVM)). Might not be necessary, but is generally what you want, especially when benchmarking.
* --disable-gtk: disables the GTK GUI. Many VMs will not need a GUI and using this in a remote environment is problematic.
* --target-list <targets>: explicitly sets the targets to built for. Not setting this argument, will built for ALL your targets, probably not something you want. An example target would be `x86_64-softmmu` to only create the x86_64 target. 
* --enable-linux-aio: enables the Linux AIO functionality [AIO](https://github.com/littledan/linux-aio). Please do enable, when testing storage tech.
* --enable-trace-backends=<backends> : sets the backends to use for tracing in QEMU (see [Tracing](https://qemu.readthedocs.io/en/latest/devel/tracing.html) for what backends you might want to use).
* --disable-werror: Disables Werror during compilation. Might be necessary depending on the QEMU version and the compiler/compiler version used. 
