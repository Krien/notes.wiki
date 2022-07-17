# Benchmarking I/O
I use this page to make notes on various findings on benchmarking I/O on Ubuntu.
It might also work on other GNU/Linux distributions such as Fedora, Arch Linux or Gentoo, but this is not tested.
These are commands that worked in my case. When you mess up your system, I claim no responsibility. 
Always think very hard about each sudo command you run, it might completely brick your operation system.
If you do not have access to a live image or are running it without a VM, your day might even be ruined :man_shrugging: .

## Essential tools necessary for proper benchmarking of I/O when the kernel is involved
* perf (https://perf.wiki.kernel.org/index.php/Main_Page)
* FlameGraph (https://github.com/brendangregg/FlameGraph)
* iostat (https://linux.die.net/man/1/iostat)
* ftrace (https://www.kernel.org/doc/html/latest/trace/ftrace.html)
* blktrace (https://linux.die.net/man/8/blktrace)
* bcc (https://github.com/iovisor/bcc)
* bpftrace (https://github.com/iovisor/bpftrace)
* nvme-cli, smart-montools, blkzone or another tool to get raw statistics from NVMe devices
* fio, for testing file I/O, but also for testing IO frameworks (libaio, SPDK, iouring, etc)

# Installing and using the benchmarking tools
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
tar xvf linux-<version>.tar.xz
```
Then move into the linux directory.
Now be VERY careful. Everything you install can brick your system if the versions do not match (and you install the wrong tool).
For example, in general do not install a fsck tool or something.
Now we need to install some dependencies needed for building the tool:
```sh
sudo apt install git fakeroot build-essential xz-utils libssl-dev flex bison
```
It might be that more that more libraries are needed dependent on your system in that case, you should see errors during compilation.
Just install them when you see the warnings.
However, do note that you might not get the full functionality of perf that you might expect. For example you might miss the function:
`perf probe` or will be unable to demangle C++ code...
This should be visible at the beginning of the installation process, where you will see various checkboxes with supported capabilities. If you see a cross next to a capability, such as at "elf" you will need to first install some extra dependencies if you want to use that capability.
Therefore I recommend to also install the following:
```sh
sudo apt install libelf-dev elfutils libiberty-dev binutils-dev
```
Now we should be set. Compilation can be done as follows. WARNING, this will overwrite at least your current perf installation:
```sh
sudo make -C tools/ perf_install prefix=/usr/
```
To ensure that it works try a simple command, say `perf stat sleep 1`.
This should return some statistics. If you also want probe, the command `perf probe` should not say that "probe is not defined", while probe is defined within `man perf`. If probe exists, you are ready to go!
 
## Setting up `FlameGraph` for `perf`
FlameGraph is an ideal tool to get insight into what perf is returning.
It allows you to get a quick overview of all calls made during the time "perf" was running.
Luckily, FlameGraph is very easy to setup. It uses Perl, which should be installed by default on your Ubuntu machine.
In this case do the following:
```sh
git clone https://github.com/brendangregg/FlameGraph.git
```
and we are done. Just remember where you cloned FlameGraph or make an `alias`.
Now we can try to create a simple graph to see that it works. First create a report we can use:
```sh
sudo perf record sleep 10
```
Then create a script that can be used by the FlameGraph (in the same directory or point to the ".data" file with the -i arg).
```sh
sudo perf script > flamegraph.script
```
Generate the svg:
```sh
./FlameGraph/stackcollapse-perf.pl flamegraph.script | ./FlameGraph/flamegraph.pl > hello_world.svg
```
This should spit out a ".svg" file.

But wait, I am in a remote terminal-only environment! How do I open a svg?
Simple, "scp" it out of your VM or scp it out of your remote environment. If this is not allowed for some reason, you can always create a private Github repo or find an UTF-8 renderer or something.

## Setting up nvme-cli
A good approach to get the most modern features is to build nvme-cli yourself.
For this, you can do:
```sh
git clone https://github.com/linux-nvme/nvme-cli.git
cd nvme-cli
# Follow instructions at https://github.com/linux-nvme/nvme-cli
```
Then simply check if it works by listing all NVMe capable devices and see if they are all there
```sh
sudo nvme list
```

## Using nvme-cli to get NVMe iostats
The NVMe standard specifies that NVMe SSDs should support a functionality known as `smart-log`. This contains some basic metrics that can be used to get information from the SSD. A few of those metrics are predefined and are therefore available on most NVMe SSDs, provided they are made in a reliable in trustworthy manner. This can be beneficial for benchmarking, a few helpful ones include:
* host_write_commands: the total number of write commands issued on the host side
* host_read_commands: the total number of read commands issued on the host side
* data_units_written: total number of "data units" written to the device with Data Units Written. When the value remains 0h, Data Units Written is not reported.  
* data_units_read: total number of "data units" read from the device with the SMART Data Units Read Command

The unit "data units" is slightly confusing, as it is a non-conventional unit (outside of the NVMe spec :smile: ). Looking at the most recent NVMe specifics (as of June 2022) it is units of 1000 LBA size blocks, when the LBA size is 512 bytes, excluding meta data updates. This value is always rounded up. Meaning that even if only 512 bytes are written, the system would still indicate 1 data unit written (1000*512). 
In an older version of the NVMe spec, it is stated that LBa sizes different than 512 are converted for the smart-log to 512 units anyway, this is something to look out for... Preferably, this should be tested for each device used.
But always, multiply with 512\*1000 and assume an error of ~ 512\*1000 - lbasize.

An easy way to get the actions issued between an I/O heavy application is to log before the I/O heavy application starts and to measure afterwards. Do ensure that nothing else writes to the device in the meantime as smart-log does not differentiate between the applications, that is an OS thing. Information can be retrieved with for example:
```sh
sudo nvme smart-log -o json "/dev/<nvmedev>" # with <nvmedev> the device name
```
The simply process with a tool like `jq` or `awk` to get the appropriate field.

## Setting up bcc,bpftools,bpftrace
Setting up bpftrace is a daunting task when working with a custom kernel. Bpftrace has a lot of dependencies on which they seem to have no control (in 2022 at least).  If you want all functionalities, you especially have a problem... Since this automatically contains some other tools, we do not have to install the other tools as well.

First make sure that you have all of your Linux headers installed...
On Ubuntu, the headers are generally in `/usr/src/include/linux-<version>/`, but your millage may very.
Installing the headers if they miss can be done with:
```sh
sudo apt-get install linux-headers-$(uname -r)
```
This might not work or even worse, install older headers!??
For my custom kernel setup, where I got the kernel from Canonical, I had to install the headers from there and then do:
```sh
dpkg -i <headernames>.deb
dpkg -i <headernames>-generic.deb
```
However, if your kernel and your version of Ubuntu do not match, you might miss dependencies.
In that case you need to build each of those dependencies or live dangerously and add newer Ubuntu versions to your `/etc/apt/sources`.
For example, on Focal you do not have the most modern `libc6` and you do not have `libssl3`. Fix by adding `Jimmy` to your sources...

Then first we want to have access to BPF tools. First check if they are already installed with `bpftool --version`. If this does not work, it is time to build. This is analogous to how we install `perf` with the kernel source code. Navigate to the kernel source on your machine, but this time do:
```sh
sudo make -C tools/ bpf_install prefix=/usr/
```
This worked in my case. Again Linux warns if you miss dependencies. Check if all dependencies are green (libcap, ...) and not red.

Then install libbpf: https://github.com/libbpf/libbpf.
The install from this repo is confusing and installs to non-conventional paths.
Instead follow part of the installation as done by Docker in `bpftrace`... (https://github.com/iovisor/bpftrace/blob/master/docker/build.sh)
In general this should work:
```sh
git checkout v0.5
cd src # No build directory?
CC=gcc make -j
PREFIX=/usr/local/ LIBDIR=/usr/local/lib make install install_uapi_headers
```

Then install bcc, but FIRST install its dependencies. In general follow https://github.com/iovisor/bcc/blob/master/INSTALL.md for Ubuntu.
Do not apt install and do not follow installations from other distros. Further on, be sure to checkout to a stable version and not the head.
In my case, `v0.24.0` worked.

Only then can we start thinking about bpftrace... Try to follow https://github.com/iovisor/bpftrace/blob/master/INSTALL.md.
When calling CMake there should only be "yes" and no "no" next to all `BPF`, `BTF` and `kernel` functions. If not, installations are set incorrectly. Install them and do `rm CMakeCache.txt` before reinstalling. Contrary to what we did for bcc, we now need the head as "stable" bpftrace breaks with "stable" libbpf and bcc. In my case commit: 766787a67f97fb4e9312ab38b9f4dc89001f0c51.  

Then we can try bpftrace... Try to run https://github.com/iovisor/bpftrace/issues/1832. 

## Setting up fio and fio for SPDK
This one is painful.
1. Clone SPDK RECURSIVELY (follow this guide [Setup SPDK](https://spdk.io/doc/getting_started.html))
2. Be sure to setup all pkgdeps in the spdk repo not just a few
3. Clone fio anywhere
4. move to fio directory
5. call `.configure` in the fio directory (not specified but abosutely necessary!)
6. call `make -j $nprocs` in fio directory
7. call `sudo make install` IF fio needs to be installed
8. move to spdk directory again
9. call `./configure --with-fio=<absolute path to earlier installed fio repo>` inside SPDK dir
10. call `make -j` in SPDK dir
11. when running fio with SPDK plugin only this worked for me...: `sudo LD_LIBRARY_PATH=<SPDK_DIR>/build/lib LD_PRELOAD=<SPDK_DIR>/build/fio/spdk_nvme fio`

In order to use ZNS devices for SPDK do:
1. Get NVMe trid: `trid=`ls -l /sys/block/$dev/device/device | awk '{split($11,dev,"/"); print dev[4]}'` 
2. ONLY bind this trid (really why is the default binding all?): `PCI_ALLOWED=$trid <SPDK_DIR>/scripts/setup.sh`
3. Move trid to dot seperated instead of colon... `triddot=$(echo $trid | sed 's/\:/./g')`  
4. `sudo LD_LIBRARY_PATH=<SPDK_DIR>/build/lib LD_PRELOAD=<SPDK_DIR>/build/fio/spdk_nvme fio filename=trtype=PCIe traddr=$triddot ns=1 fio ioengine=spdk thread=1`
^^ For this remember ns is 1-indexed for unexplained reasons in fio_spdk, not 0-indexed... probably add +1 to your nsid.
^^ Also always use thread=1, SPDK does not work with multiple processes, requiring thread parallelism instead.

# Benchmarking RocksDB
RocksDB can be benchmarked with the help of db_bench. This is a tool made originally made by Google for LevelDB, but now altered for Meta's workload with RocksDB. As it closely matches the needs of Meta, it is a handy tool to use when you want to test a key-value store that is not production-ready yet or will not start with a large workload out of the box. For example if you intend to use RocksDB, there are quite a few different options to pick from, to see what works best db_bench can help significantly. 

## Setup db_bench 
db_bench should come along with the rest of the RocksDB repository. By using CMake it should be possible to only issue one build command and all of db_bench dependencies will be built as well. Do ensure that is run in release mode. An example command would be:
```sh
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j db_bench
```

### Improve histogram to show more information
db_bench has an option known as `--histogram`. This option is great for general analysis, but misses a lot of information. For example, when creating a box plot you also want the P25, which is not available by default. It is also hard to measure tail latency, as P99.99 is not enough. This can (at the moment) be altered as follows:
```
cd rocksdb
vi ./monitoring/histogram.cc
# navigate with a search function to a line containing "99."
# add the percentiles you need. E.g. "P25 %.2f" at the beginning and add Percentile(25) as first argument
make -j db_bench
```

## Interesting workloads
db_bench comes with a lot of different benchmarks. It is possible to do multiple, by using "," in the argument. For example benchmarks="fillseq,fillrandom". Some benchmarks that I find interesting to test the underlying storage:
* fillseq: fills key-value pairs in sequential order. Ideal to test a key-value store in alpha stage and to test random vs non-random I/O.
* fillrandom: fills key-value pairs in random order. Some keys MIGHT occur multiple times, requiring overwrite functionality. 
* overwrite: keeps overwriting a set of the same keys. This is a good stress test. Especially to test garbage collection of the LSM-tree.
* readwhilewriting: tests resource contention. It uses x readers that all try to read, while another process keeps writing. It can be used to test for excessive locking and scaling issues.
* stats: returns the stats of the last run.

## Interesting parameters
db_bench allows testing various configurations. A few that I use:
* num: number of key-value pairs. This is the parameter to set when testing for large I/O (e.g. TBs of data)
* value_size: sets the value_size in bytes for each key-value pair. Can be used to check how well the store performs with different types of data. Can also be interesting to check the relation between e.g. blocksize and kv-pair size.
* key_size: sets the key_size in bytes for a key-value pair. This is interesting for similar reasons as the value_size, but also because keys are used in the metadata of e.g. SSTables. When the key size becomes very large, so does the metadata that comes along with it. This can be used to test if the key-value store support large keys and what quantity.
* compression_type: set it to `none` when you do not want compression.
* write_buffer_size: size of the buffer that is used for the memtable. The bigger it is set, the more will be kept in RAM and the less flushes are needed (albeit larger flushes are done in the end).
* target_file_size_base: the approximate size to use for files. This can be used to for example get SSTables to be approximately the size of an SSD zone.
* histogram: very important. Shows a histogram at the end of each benchmark, that represents latencies. This is a good tool to get tail latencies of the key-value store.  
* use_direct_reads: uses direct I/O for reads. A good parameter to set when you want to test storage.
* use_direct_io_for_flush_and_compaction: uses direct I/O for background operations. A good parameter to set when you want to test storage.
* max_background_jobs: can be used to tweak the maximum amount of background jobs that can be active. These threads can be used by e.g. compaction or flush threads, but might interfere with each other or the client threads.
* max_bytes_for_level_multiplier: The difference in max bytes for each level. Can be used to tweak the step between levels.
* threads: dependent on the benchmark. Generally means the client threads. For example for write benchmarks, it refers to concurrent client writes. 
* use_existing_db: if set will use an already existing db. Some benchmarks require an existing db, others requires a new db. This parameter is good to set if multiple benchmarks will be run in series and they should continue on a dirty state.

## Benchmarking RocksDB with ZenFS
ZenFS is an alternative file system that can only be used within RocksDB. It is essentially a domain-specific filesystem. Further on, it only works with ZNS SSDs. However, as of July 2022 this is the state of the art for RocksDB on such devices. It is therefore tempting to compare against ZenFS when benchmarking on ZNS SSDs.

### Installing ZenFS
Using ZenFS does require some extra installations. It must be used as a plugin for RocksDB, which also requires rebuilding RocksDB yourself. So it is not possible to use RocksDB from a package repository! At https://github.com/westerndigitalcorporation/zenfs, it is explained how you can setup ZenFS. Nevertheless, as is always the case with rebuilding from source, things can go wrong. As far as I am aware WD (the company behind ZenFS) has no direct influence over the updates of RocksDB and the team that works on RocksDB has no direct influence over ZenFS. They are essentially separate projects. Therefore there might be versioning inconsistencies. Whenever working with ZenFS always verify that the both versions are compatible and if you benchmark, make sure that you are using a combination that is "optimal". Preferably pin a commit, use this commit in your benchmarks and report the commit SHA in your experiment details. 

Below I highlight some issues that I came across when using ZenFS. 

The first issue is related to LibZBD. This is a dependency of ZenFS. This library should be compiled and installed manually. 
See https://github.com/westerndigitalcorporation/libzbd. Be sure that ZenFS is compatible with the version of LibZBD.

If you get errors to `undefined reference to google:FlagRegisterer::Flag...`, something probably went wrong with your gflags installation (you should already have a gflags installed as otherwise RocksDB would not compile). A good guide to solve this issue is https://github.com/gflags/gflags/issues/203 the answer by EricOops is a life saver. EricOops recommends building and installing `gflags` and `glog` manually, which are a ZenFS dependency. However, do not forget to first purge the current gflags installations just to be sure.


Another issue has to do with the built system of ZenFS. ZenFS makes use of the plugin functionality of RocksDB. RocksDB supports plugins in both UNIX Makefiles and CMake, but there functionality differs significantly. For example the CMake plugins do not support custom scripts and do not install plugin header files on an install. Further on, if installing using the Makefile, package-config files will be created as well, while they are not when using CMake. ZenFS relies on all of these functionalities. This means that if you altered RocksDB and only use the CMakeList you have a problem. If possible only use the Makefile.

Else, consider if it is possible to benchmark RocksDB with another installation. 
One that use the same version, but without your changes.

If you need the changes, there is a hack to circumvent the issue, but it is not advisable. Generally it might break, but it is a good way to debug your system. Do NOT do this for benchmarking. In that case just use the Makefile.
1. Go to the zenfs directory and call `./generate-version.sh`. This would ordinarily be called from the Makefile, which we will not use.
2. Create a CMakeLists.txt in this directory. We are going to create a CMake plugin for ZenFS. Use something like (depending on the ZenFS version). Try to mimick ZenFS' Makefile:
```cmake
cmake_minimum_required(VERSION 3.4)

set(zenfs_SOURCES "fs/fs_zenfs.cc" "fs/zbd_zenfs.cc" "fs/io_zenfs.cc" PARENT_SCOPE)
set(zenfs_HEADER_DIR "fs" PARENT_SCOPE)
set(zenfs_CMAKE_EXE_LINKER_FLAGS "-u zenfs_filesystem_reg" PARENT_SCOPE)
set(zenfs_LIBS "zbd" PARENT_SCOPE)
```
3. Go to the RocksDB directory. Alter the CMakeList to support plugin headers being copied as well:
Before the `foreach(plugin ${PLUGINS})` add `set(PLUGIN_HEADER_DIR "")` and in the loop add `list(APPEND PLUGIN_HEADER_DIR "plugin/${plugin}/${${plugin}_HEADER_DIR}")`. Then in the `install` section (such as at ` install(TARGETS ${ROCKSDB_STATIC_LIB}` add:
```cmake
  foreach(header_dir ${PLUGIN_HEADER_DIR})
    install(DIRECTORY ${header_dir} COMPONENT devel DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/rocksdb/plugin/zenfs")
  endforeach()
```
4. Create a copy of the project, but without your changes. Built and install it with the Makefile and ZenFS and copy the .pc file to a secure installation.
5. Deinstall that project.
6. Remove the CMakeCache of your own project and rebuild the project with the ZenFS plugin enabled. Now copy the location of the earlier generated .pc file to your PKGCONFIG path and create the ZenFS filesystem as usual. In this scenario, you will use all the configs that you use within CMake, BUT you will create the filesystem with a fallback method.

### ZenFS benchmarking
Then after ZenFS is up and running. We should be able to do benchmarking. First pick an appropriate ZNS SSD and use its name. Pick the name in `/dev/<name>` as ZenFS automatically uses `/dev/`. Then do the following to setup ZenFS:
```sh
# In all lines <dev> is the devicename
echo deadline | sudo tee "/sys/block/$dev/queue/scheduler" # ZenFS requires deadline as a scheduler
rm -rf /tmp/zenfs-aux # ZenFS requires a temporary LOG file, but it is not allowed to already exist!
cd $ZENFS_DIR # ZENFS_DIR should be the utils directory of ZenFS
./zenfs mkfs -zbd=$dev -aux_path=/tmp/zenfs-aux
```
When this succeeds, you should see a message such as:
```ZenFS file system created. Free space: 3968745 MB```
Otherwise, assume that it has failed.

Now benchmarks can be run on ZenFS. For some good examples go to https://github.com/westerndigitalcorporation/zenfs/tree/master/tests. In particular look at `get_good_db_bench_params_for_zenfs.sh`. What is immediately noticeable is that using ZenFS requires different db_bench commands. You should modify the `fs_uri` to point to the ZenFS filesystem with the arg `-fs_uri=zenfs://dev:$dev` with dev the device name. Then it should already work, but it is not optimal. In addition, we should set the target filesize to equal approximately the size of a zone. This size should then be used in the arg: `--target_file_size_base`.  The write buffersize, set with `--write_buffer_size`, should also approximate this size.

### Remove ZenFS filesystem from a device
This is very easy as the ZenFS filesystem is never mounted. It runs in user space. 
So you do not have to do anything. If however, you want the ZNS SSD to go to a clean state, reset all zones with:
```sh
nvme zns reset-zone /dev/$dev -a
```
## Benchmarking RocksDB with F2FS and ZNS SSDs
F2FS supports ZNS SSDs out of the box, provided a recent version of F2FS is used. However, it does require some additional setup and things to keep track of.The first idiosyncracy is that F2FS supports sequential zones for most of its data, except for at least a part of the metadata used. ZNS can support a few zones that can be written to randomly, but does not require to support them. Further on, such zones may not be enough to hold all metadata. Whenever the amount of randomly writable space is not enough, F2FS should warn you by default. For example, 100GB requires at least 4GB of random space and 7TB requires at least 16GB of random space. When the amount of space is not enough, we have to use an additional device as there is no other way. This does hinder benchmarks as F2FS "cheats" in this regard. To keep side-effects to a minimum, try to use a NVMe device with similar performance. 

### Install F2FS
When using F2FS with F2fS-tools in 2022 and using the default kernel, ZNS is not supported by default.
In that case, F2FS needs to be built manually. In this case, we have to be careful. Do NOT use the version on github as it does not seem to be maintained, instead clone from git://git.kernel.org/pub/scm/linux/kernel/git/jaegeuk/f2fs-tools.git. Then it should be as simple as following the instructions from the repo. One thing to be aware of is if you have all dependencies properly installed and set. During the configuration phase (`/configure.sh`) you should see a list of capabilities with "yes" or "no" next to it. If "blkzoned.capacity" is no, you can create a ZNS file system (at least the command completes without errors or warnings), but you can not actually use it... In this case, be sure you have a modern kernel, the headers are installed and the kernel is built with all of the required configs. In my case I had to also update a few libraries, such as BPF.

### Create the filesystem
To create the filesystem on ZNS, Nick Tehrany has an excellent paper on how to use F2FS on ZNS at https://arxiv.org/abs/2206.01547. 
First ensure that the ZNS device is actually empty! As at the moment (June 2022) F2FS makes no attempt to reset the device with for example:
```sh
nvme zns reset-zone /dev/$dev -a replace dev with the ZNS device and do this for every namespace used by the filesystem.
```
After this it is sufficient to say:
```sh
mkfs.f2fs -f -m -c /dev/$devzns /dev/$devnvme # With devzns the seq-only ZNS namespace of a ZNS device and devnvme the randomly write-able namespace of a ZNS device (or an other ordinary device)
```
Then mount the filesystem at the preferred mount point, such as `/mnt/f2fs` with:
```sh
mount -t f2fs /dev/$devnvme /mnt/f2fs # with devnvme the device the randomly writeable area defined in the previous command.
```

### Benchmarking with F2FS
Be sure to use the pointed mounted with F2FS only, by specifying the db and wal directory with setting `--db` and `--wal_dir` to be directories within the mounted filesystem.

# Examples
## First use-case for `Perf` and `FlameGraph`: RocksDB is slowing down after writing 500GB of key-value pairs.
Recently I wanted to test the performance of the filesystem F2FS for key-value stores for large I/O on ZNS SSDs (https://zonedstorage.io/docs/introduction/zns for more on ZNS). In particular I wanted to use Metas key-value store, RocksDB (https://github.com/facebook/rocksdb), with its custom benchmarking tool, "db_bench". 

This was a rather complicated setup as the storage stack was non-conventional. A situation I would like to explain shortly.
F2FS supports using sequential-only ZNS zones, but it requires randomly writeable zones for metadata. Unfortunately, the device that we wanted to test, was a 7TB SSD with only 4GB of randomly writable zones. 4GB is definitely not enough storage at all for all of the metadata that would be required if we want to use the full device. So an extra device was needed to store the metadata. Further on as we needed cutting edge software and the kernel on the cluster was already going a bit rusty, we needed to run the benchmark in a VM. Lastly, the amount of fast NVMe hardware available was limited. Therefore apart from the ZNS device, all other devices were partitioned.

Our solution was to make use of QEMU passthrough for the 7TB ZNS device and in addition to use paravirtualisation for a partitioned Intel Optane NVMe device. This was good and all as we were able to make and mount a F2FS partition and use it in RocksDB. The specific commands to setup F2FS were:
```sh
sudo mkfs.f2fs -f -m -c /dev/nvme0n2 /dev/vda
echo mq-deadline | sudo tee /sys/block/nvme0n2/queue/scheduler
sudo mount -t f2fs /dev/vda /mnt/f2fs
```

To benchmark this configuration, We were using db_bench with a custom benchmark config on top, which we will get to in a minute. For now it is enough to know that it was running fast for a while and that were prepared to find out that our hardware solution would give performance problems... 

Everything changed after 500GB had been written to the SSD, which we now happened with: `sudo df -h /mnt/f2fs`. The job was hanging for days, with only a few GB written every few hours. We decided that there was only one option, debug whatever what was going wrong, while the benchmark kept running on the background. At first, a good assumption might be that since we are using paravirtualisation the connection between VM and host was becoming the bottleneck. This would require us to rethink our hardware solution. Not something you want to do! We started to run:
```sh
iostat 1 1000
```
Something was going on here. There was almost no I/O to speak of, only a few kB here and there. The assumption was immediately that the throughput of F2FS could not the root of our issue and therefore paravirtualisation could not be. The problem, "probably" had to be in db_bench or RocksDB instead. A quick look at `htop` to get an overview of the system resources revealed that we were only using 10 of the 64GB DRAM available and only 1 core was used at 100%. This all seemed very confusing. Investigating the mounted filesystem, we noticed that the ls command was taking > 2 minutes on the db directory! Something was definitely keeping F2FS very busy. But what? At first a hypothesis was that it was an enumeration problem as there were thousands of files in the db directory.
However, as a rule of thumb always benchmark and find out the most expensive calls. As currently the only big process running on the VM was db_bench, it is generally a safe approach to run perf for a while and assume the most expensive calls are for the benchmark. Therefore we ran:
```sh
sudo perf record -a -g -e instructions sleep 60
```
The results showed the following top calls:
```
35.11%  rocksdb:low      libc-2.31.so             [.] __memcmp_avx2_movbe
25.19%  rocksdb:low      librocksdb.so.7.0.0      [.] rocksdb::Compaction::MinInputFileOldestAncesterTime
13.16%  rocksdb:low      librocksdb.so.7.0.0      [.] rocksdb::(anonymous namespace)::BytewiseComparatorImpl::Compare
```
Looking at the source code of RocksDB this seemed to be related to the Compaction process and it did seem to iterate over the files. `MinInputFileOldestAncesterTime` calls `Compare` which uses `memcmp` (which internally uses AVX). This seemed to confirm the enumeration problem. However, things turned out to not be so simple. As it was in fact iterating over cached metadata and comparing the strings of that metadata. There is no way that 35% of a complex I/O bound database is used by simple string comparisons in memory. It is more probable that there are an abnormal amount of compactions done instead.
In this case, the flamegraph comes in handy. It indeed showed that everything originated (with that I mean > 90%!) in a function known as BGThread, which corresponds to a background operation known as a compaction.
This indeed means that there are a lot of compactions happening. Fortunately, RocksDB logs important operations in a separate "LOG" file. Simply catting this file for a few seconds, showed that there were > 3 files created each second.
This seriously bottlenecks the database as instead of writing large files, it writes thousands of small files and the IO throughput can not be satisfied. This was in all likelihood the cause. We can not reach GBs per second if we only write small files. The next simple step was to verify why there were so many tiny compactions. Looking at the benchmark configs, it became obvious. The recommended filesize was set to 1kB, which will of course not work properly if we want to write TBs of data :).

This might seem like a cherry-picked example and oddly-specific, but this is an actual example of a real problem that was solved with the help of performance tools. It shows a simple thinking process that can aid in getting to the root of a performance problem. Learning case: performance tools are your friend, use them.