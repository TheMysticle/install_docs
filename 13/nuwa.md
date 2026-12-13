### Pre-installation:

* Firmware is included in the ROM build (based on HyperOS 3, OS3.0.312.0)
* Coming from crDroid 12 (Android 16): a clean flash is recommended
* Download the crDroid recovery (`recovery.img`) from the [nuwa 13.x folder on SourceForge](https://sourceforge.net/projects/crdroid/files/nuwa/13.x/)
* Optional GApps (download page, gapps button)
* KernelSU-Next is built into the kernel; install the [KernelSU-Next manager](https://github.com/KernelSU-Next/KernelSU-Next/releases) app to use it

### First time installation (clean flash):

* Boot your device into fastboot mode
* Flash crDroid recovery:

```
fastboot flash recovery recovery.img
```
* Boot into recovery and format data (this will wipe all data)
* In recovery, tap on *Apply update* and sideload the latest ROM:

```
adb sideload crDroidAndroid-17.0-xxxxxxxx-nuwa-vX.X.zip
```
* When prompted whether to sideload GApps:
  * Choose **Yes** to reboot back into recovery and sideload GApps
  * Choose **No** to skip GApps and directly reboot to system
* If you chose **Yes**, sideload GApps package the same way:

```
adb sideload <gapps-package>.zip
```

### Update installation:

* Boot into crDroid recovery
* Sideload the latest crDroid ROM:

```
adb sideload crDroidAndroid-17.0-xxxxxxxx-nuwa-vX.X.zip
```
* (Optional) Reboot to recovery and sideload GApps if needed:

```
adb sideload <gapps-package>.zip
```
* Reboot to system

### OTA Update (alternative method):

* Go to **Settings -> System -> Updater** and download the latest build
* Tap **Install** and wait for the process to complete
* Reboot to system
