# Firefox for Haiku OS

I'm working to port the Firefox web browser to the [Haiku OS](https://www.haiku-os.org/).

See [my Haiku forum post](https://discuss.haiku-os.org/t/progress-on-porting-firefox/13493) for the project progress.

## Current status

It compiles, but doesn't work. It immediately crashes. Waiting for [underlying Wayland compatibility layer will support EGL](https://github.com/X547/wayland-server/issues/6).

## Build prerequisite

* **Memory:** (maybe) 8GB RAM required (failed with 4GB), 16GB RAM known to work (I tested).
* **Disk Space:** At least 30GB of free disk space.
* Python3, pip(3) installed.

## How to build

Basically, it is the Haiku version of [Building Firefox On Linux](https://firefox-source-docs.mozilla.org/setup/linux_build.html). There are some difference or tricky part.

1. Checkout source code
    ```
    ~src> git clone --filter=blob:none -b haiku102 https://github.com/kenz-gelsoft/gecko-dev.git
    ```
    * Haiku sometimes fail to clone repo with such a large history. Specifying `--filter=blob:none` helps.
    * It takes about one hour,  consumes about 5GB of disk space.
2. Run `./mach bootstrap` (First time only)<br>This is Firefox's bootstraping script to set up your build enviroment. It takes 5-10min. See [this page for mach detail](https://firefox-source-docs.mozilla.org/mach/index.html).
    ```
    ~> cd src/gecko-dev/
    ~/src/gecko-dev> ./mach bootstrap

    Note on Artifact Mode:

    Artifact builds download prebuilt C++ components rather than building
    them locally. Artifact builds are faster!

    Artifact builds are recommended for people working on Firefox or
    Firefox for Android frontends, or the GeckoView Java API. They are unsuitable
    for those working on C++ code. For more information see:
    https://firefox-source-docs.mozilla.org/contributing/build/artifact_builds.html.

    Please choose the version of Firefox you want to build (see note above):
      1. Firefox for Desktop Artifact Mode [default]
      2. Firefox for Desktop
      3. GeckoView/Firefox for Android Artifact Mode
      4. GeckoView/Firefox for Android
      5. SpiderMonkey JavaScript engine
    Your choice: 2
    ```
    * Choose 2. Artifact mode is not supported on Haiku.
    * Additionally, will be asked if you consent build-time data collection by Mozilla. You can decline this safely.
    ```
    Collecting glean-sdk==44.1.1
    (snip)
    Could not install glean-sdk, so telemetry will not be collected. Continuing.
    ```
    * Failed to build the glean-sdk, please ignore.
    * Glean is the telemetry library Mozilla uses, we don't use it (at least now).
    ```
    Collecting psutil<=5.8.0,>=5.4.2
      Using cached psutil-5.8.0.tar.gz (470 kB)
    (snip)
        platform haiku1 is not supported
        ----------------------------------------
    WARNING: Discarding https://files.pythonhosted.org/packages/54/24/aa854703715fa161110daa001afce75d21d1840e9ab5eb28708d6a5058b0/psutil-5.4.2.tar.gz#sha256=00a1f9ff8d1e035fba7bfdd6977fa8ea7937afdb4477339e5df3dba78194fe11 (from https://pypi.org/simple/psutil/). Command errored out with exit status 1: python setup.py egg_info Check the logs for full command output.
    ERROR: Could not find a version that satisfies the requirement psutil<=5.8.0,>=5.4.2 (from versions: 0.1.1, 0.1.2, 0.1.3, 0.2.0, 0.2.1, 0.3.0, 0.4.0, 0.4.1, 0.5.0, 0.5.1, 0.6.0, 0.6.1, 0.7.0, 0.7.1, 1.0.0, 1.0.1, 1.1.0, 1.1.1, 1.1.2, 1.1.3, 1.2.0, 1.2.1, 2.0.0, 2.1.0, 2.1.1, 2.1.2, 2.1.3, 2.2.0, 2.2.1, 3.0.0, 3.0.1, 3.1.0, 3.1.1, 3.2.0, 3.2.1, 3.2.2, 3.3.0, 3.4.1, 3.4.2, 4.0.0, 4.1.0, 4.2.0, 4.3.0, 4.3.1, 4.4.0, 4.4.1, 4.4.2, 5.0.0, 5.0.1, 5.1.0, 5.1.1, 5.1.2, 5.1.3, 5.2.0, 5.2.1, 5.2.2, 5.3.0, 5.3.1, 5.4.0, 5.4.1, 5.4.2, 5.4.3, 5.4.4, 5.4.5, 5.4.6, 5.4.7, 5.4.8, 5.5.0, 5.5.1, 5.6.0, 5.6.1, 5.6.2, 5.6.3, 5.6.4, 5.6.5, 5.6.6, 5.6.7, 5.7.0, 5.7.1, 5.7.2, 5.7.3, 5.8.0, 5.9.0, 5.9.1, 5.9.2, 5.9.3, 5.9.4, 5.9.5)
    ERROR: No matching distribution found for psutil<=5.8.0,>=5.4.2
    Could not install psutil, so telemetry will be missing some data. Continuing.
    ```
    * bootstrap script try to find a version to compile, but all of these versions doesn't support Haiku, it fails.
    * This is also for telemetry. So you can ignore this for now.
    ```
    Requirement already satisfied: zstandard<=0.17.0,>=0.11.1 in /boot/home/.mozbuild/srcdirs/gecko-dev-843dd7383fa7/_virtualenvs/mach/non-packaged/lib/python3.9/site-packages (0.17.0)
    (snip)
    ```
    * bootstrap script installs required python packages using pip.
    ```
    Executing as root: pkgman install make pkgconf rust_bin
    100% repochecksum-1 [65 bytes]
    Validating checksum for Haiku...done.
    100% repochecksum-1 [64 bytes]
    Validating checksum for HaikuPorts...done.
    make-4.1-5 from repository system is already installed.
    pkgconf-1.5.3-1 from repository system is already installed.
    rust_bin-1.69.0-1 from repository system is already installed.
    Nothing to do.
    Executing as root: pkgman install dbus_glib_devel gtk3_devel llvm12 nasm nodejs16
    100% repochecksum-1 [65 bytes]
    Validating checksum for Haiku...done.
    100% repochecksum-1 [64 bytes]
    Validating checksum for HaikuPorts...done.
    llvm12-12.0.1-7 from repository system is already installed.
    nasm-2.14.02-2 from repository system is already installed.
    dbus_glib_devel-0.110-2 from repository system is already installed.
    gtk3_devel-3.24.36-1 from repository system is already installed.
    nodejs16-16.11.1-1 from repository system is already installed.
    Nothing to do.
    ```
    * bootstrap script installs (part of) required packages using Haiku's pkgman.
        * Please file a issue or ping me if your build fails with absense of some Haiku pacakges. I'll add them to required package list.
    ```
    Your version of Mercurial (6.0.1) is sufficiently modern.
    Your version of Rust (1.69.0) is new enough.

    Mozilla recommends using git-cinnabar to work with mozilla-central (or
    mozilla-unified).

    Would you like to run a few configuration steps to ensure Git is
    optimally configured? (Yn): 
    ```
    * Choose `N`. Maybe this will set up your git environment for upstreaming patches to Mozilla. But I've not yet tested.
    ```
    Executing as root: pkgman install npm
    100% repochecksum-1 [65 bytes]
    Validating checksum for Haiku...done.
    100% repochecksum-1 [64 bytes]
    Validating checksum for HaikuPorts...done.
    npm-8.10.0-1 from repository system is already installed.
    Nothing to do.
    Executing as root: pkgman install cbindgen
    100% repochecksum-1 [65 bytes]
    Validating checksum for Haiku...done.
    100% repochecksum-1 [64 bytes]
    Validating checksum for HaikuPorts...done.
    cbindgen-0.20.0-1 from repository system is already installed.
    Nothing to do.
    Will you be submitting commits to Mozilla? (Yn): 
    ```
    * Choose `N`. Maybe this will set up Mercurial or git-cinnabar to upstream patches to Mozilla. I've not yet tested this too.
    ```

    Your system should be ready to build Firefox for Desktop!

    ~/src/gecko-dev> 
    ```
    * Done! If you are lucky enough, you can start building Firefox on your working copy now.
3. Build `cbindgen` from git
    ```
    > git clone https://github.com/mozilla/cbindgen.git
    > cd cbindgen
    > cargo build --release
    > export PATH=path/to/cbindgen/target/release:$PATH
    ```
    * newer than `cbindgen v0.24.3` is required to generate C binding for rust crates successfully.
    * non-release build or `cargo install --profile release` failed for some reason.
    * `cargo build --release` and use the built binary worked for me.
4. Write [`mozconfig` script](https://firefox-source-docs.mozilla.org/build/buildsystem/mozconfigs.html)
    * Or just `ln -s haiku_buildconfig_dbg mozconfig` in this branch.
5. Run `./mach build`
    * This should build Firefox successfully if enough dependencies were already installed.
    * It may take long time, 3 hours or so, depending on your PC power.
    * Finally it spends 20-30GB of disk space when the build completes.

## How to run

```
export MOZ_ANDROID_LIBDIR=your/checkout/dir/obj-ff-dbg/dist/bin/
export WAYLAND_DISPLAY=:0
./mach run
```
* Set `MOZ_ANDROID_LIBDIR` environment variable to the directory built firefox binary. Normally this is obj-*/dist/bin in the source directory.
* `ANDROID` sounds weird, due to re-using android code path to pass the build. We'll fix this.

This should crash at following callstack now.

```
Debug information for team /boot/home/src/firefox-102.9.0/obj-ff-dbg/dist/bin/firefox (1231):
CPU(s): 8x Intel Core™ i7-3770
Memory: 15.89 GiB total, 679.07 MiB used
Haiku revision: hrev56578+81 May  2 2023 06:22: (x86_64)

Active Threads:
	thread 1239: firefox 
	thread 1240: team 1231 debug task 
	thread 1231: MainThread (main)
		state: Call (disp->Extensions.MESA_query_driver)

		Frame		IP			Function Name
		-----------------------------------------------
		00000000	0xbe89595097	_kern_debugger + 0x7 
			Disassembly:
				_kern_debugger:
				0x000000be89595090:   48c7c0e5000000  mov $0xe5, %rax
				0x000000be89595097:             0f05  syscall  <--

		0x7f6f8a78e8e0	0xbe8959d4e1	__assert_fail + 0x61 
		0x7f6f8a78e900	0x1c6382af45b	/boot/system/lib/libEGL.so.1.0.0 + 0x645b 
		0x7f6f8a78f1f0	0x10668b13cea	childgltest + 0x2da 
		0x7f6f8a78f220	0x10668b145a4	fire_glxtest_process() + 0xb4 
		0x7f6f8a78f380	0x10668b03808	XREMain::XRE_mainInit(bool*) + 0x628 
		0x7f6f8a78f400	0x10668b0f8a8	XREMain::XRE_main(int, char**, mozilla::BootstrapConfig const&) + 0x588 
		0x7f6f8a78f540	0x10668b10071	XRE_main(int, char**, mozilla::BootstrapConfig const&) + 0x101 
		0x7f6f8a78f550	0x10668b1aefc	mozilla::BootstrapImpl::XRE_main(int, char**, mozilla::BootstrapConfig const&) + 0xc 
		0x7f6f8a78f9c0	0x1d92225da82	main(int, char**, char**) + 0x1d2 
			Variables:
			result: 0

		0x7f6f8a78f9e0	0x1d92225d7fa	_start + 0x3a 
		0x7f6f8a78fa20	0x10689396ae3	runtime_loader + 0x103 
		00000000	0x7ffffecfc258	commpage_thread_exit + 0 
```