# Firefox for Haiku OS

I'm working to port the Firefox web browser to [Haiku OS](https://www.haiku-os.org/).

See [Haiku forum post](https://discuss.haiku-os.org/t/progress-on-porting-firefox/13493) for project progress.

## Current status

It compiles, but doesn't work. It immediately crashes. Waiting for underlying Wayland compatibility layer will support EGL.

## How to build

1. Checkout source code
```
~src> git clone --filter=blob:none -b haiku102 https://github.com/kenz-gelsoft/gecko-dev.git
```
  * Haiku sometimes fail to clone such a large history. Specifying `--filter=blob:none` helps.
2. Run `./mach bootstrap`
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
* Select 2. Artifact mode is not supported on Haiku.
```
Collecting glean-sdk==44.1.1
(snip)
Could not install glean-sdk, so telemetry will not be collected. Continuing.
```
* Failed to build glean-sdk, please ignore.
* Glean is telemetry library Mozilla uses, we don't use it (at least now).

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
* this is also for telemetry. So you can ignore this for now.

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
* bootstrap script install (part of) required packages using Haiku's pkgman.
   * Please file a Issue or ping me if your build fails with absense of some Haiku pacakges. I'll add them to required package list.

```
Your version of Mercurial (6.0.1) is sufficiently modern.
Your version of Rust (1.69.0) is new enough.

Mozilla recommends using git-cinnabar to work with mozilla-central (or
mozilla-unified).

Would you like to run a few configuration steps to ensure Git is
optimally configured? (Yn): 
```
* Select `N`. Maybe this set up your git environment for upstreaming patches to Mozilla. But I've not tested yet.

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
* Select `N`. Maybe this set up Mercurial or git-cinnabar to upstream patches to Mozilla. I've not tested yet this too.

```

Your system should be ready to build Firefox for Desktop!

~/src/gecko-dev> 
```
* Done! If you lucky enough. You can start building Firefox on your working copy.