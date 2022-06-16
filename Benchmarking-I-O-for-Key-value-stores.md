# Benchmarking I/O
I use this page to make notes on various findings on benchmarking I/O on Ubuntu.
It might also work on other GNU/Linux distros such as Fedora, Arch Linux or Gentoo, but this is not tested.
These are commands that worked in my case. When you mess up your system, I claim no responsibility. 
Always think very hard about each sudo command you run, it might completely brick your operation system.
If you do not have access to a live image or are running it without a VM, your day might even be ruined :man_shrugging: .

## Essential tools necessary for proper benchmarking of I/O when the kernel is involved
* perf (https://perf.wiki.kernel.org/index.php/Main_Page)
* flamegraphs, humans are visual creatures (https://github.com/brendangregg/FlameGraph)
* iostat (https://linux.die.net/man/1/iostat)
* ftrace (https://www.kernel.org/doc/html/latest/trace/ftrace.html)
* blktrace (https://linux.die.net/man/8/blktrace)
* bcc (https://github.com/iovisor/bcc)
* nvme-cli, smart-montools, blkzone or another tool to get raw statistics from NVMe devices

## Setting up `perf` on Ubuntu
Setting up `perf` on a stable version of Ubuntu should be easy.
Generally it is maintained in the "./tools" part of the Linux kernel.
Therefore it is probably available in your package manager. Firs try to install with:
```sh
sudo apt-get update && sudo apt install linux-tools-common
```
In case you are running a different Kernel version than the default, perhaps even not a stable version, things are different.
This is beneficial when you need the newest of the newest, say some new storage tech :eyes:.
To do this, first try to get the current kernel release:
```sh
uname -r
```
This might return something like "5.17-generic".
We are in this case only interested in the version number itself, so only the "5.17" part.
Then try the following installation command:
```sh
sudo apt-get update && sudo apt install linux-tools.<version> # replace <version> with the version retrieved earlier.
```

Unfortunately, it might be that there is still is no perf available. This is unfortunate, but nothing we can not solve.
At this point we do need to seriously reconsider why we are using Ubuntu in the first place...
We are going to build the tools from source. Either clone the entire repository and checkout to your version:
```sh
sudo apt install git
git clone https://github.com/torvalds/linux.git
git checkout v<version> # Replace <version> with your uname -r version.
```
or download the source code of a release (will use less disk space):
```ssh
sudo apt install curl # You can also try wget if you hate curl
curl -L -o linux-<version>.tar.xz \
https://www.kernel.org/pub/linux/kernel/v5.x/linux-<version>.tar.xz #Replace BOTH instances of <version> with uname -r version.
tar xvf linux-*.tar.xz
```
Then move into the linux directory.
Now be VERY careful. Everything you install can brick your system if the versions do not match (and you install the wrong tool).
For example, in general do not install a fcsk tool or something.
Now we need to install some dependencies needed for building the tool:
```sh
sudo apt install git fakeroot build-essential xz-utils libssl-dev flex bison
```
It might be that more that more libraries are needed dependent on your system in that case, you should see errors during compilation.
Just install them when you see it.
However, do note that you might not get the full functionality of perf that you might expect. For example you might miss the function:
`perf probe` or will be unable to demangle C++ code...
Therefore I recommend to also install the following:
```sh
sudo apt install libelf-dev elfutils libiberty-dev binutils-dev
```
Now we should be set. Compilation can be done as follows. WARNING, this will overwrite at least your current perf installation:
```sh
sudo make -C tools/ perf_install prefix=/usr/
```
To ensure that it works try a simple command, say `perf stat sleep 1`.
This should return some statistics. If you also want probe, the command `perf probe` should not say that "probe is not defined".
If it does not, you are ready to go!
 
## Setting up FlameGraph for perf
FlameGraph is an ideal tool to get insight into what perf is returning.
It allows you to get a quick overview of all calls made during the time "perf" was running.
Luckily, FlameGraphs is very easy to setup. It uses Perl, which should be installed by default on your Ubuntu machine.
In this case do the following:
```sh
apt-get install git
git clone https://github.com/brendangregg/FlameGraph.git
```
and we are done. Just remember where you cloned FlameGraph or make an `alias`.
Now we can try to create a simple graph to see that it works. First create a report we can use:
```sh
sudo perf record sleep 10
```
Then create a script that can be used by the FlameGraph (in the same directory or point to the ".data" file with the -i arg).
```sh
sudo perf script > perf.script
```
Generate the svg:
```sh
./FlameGraph/stackcollapse-perf.pl perf.script | ./FlameGraph/flamegraph.pl > hello_world.svg
```
This should spit out a ".svg" file.

But wait, I am in a remote terminal-only environment! How do I open a svg?
Simple, "scp" it out of your VM or scp it out of your remote environment. If this is not allowed for some reason, you can always create a private Github repo or find an UTF-8 renderer or something.
