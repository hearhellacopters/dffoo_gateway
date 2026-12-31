# Dissidia Final Fantasy Opera Omnia

The everything guide to getting your game client running again!

Table of contense:
- [Android Devices](#for-android-devices)
- [Android Emulators](#for-android-emulators)
- [iOS Devices](#for-ios-devices)
  - [Sideload Options](#recommended-sideload-options)
  - [First Launch](#first-launch-on-ios)
  - [If the Game Won't Open](#if-the-game-wont-open-on-ios)
- [Mac Machines](#for-mac-machines)
- [Linux Machines](#for-linux-machines)
- [Playing Away From Home (Tailscale)](#playing-away-from-home-tailscale)
- [Unsupported Guides](#unsupported-guides)

The project status page can be found [here](https://hearhellacopters.github.io/dffoo_gateway/notice/status.html) and credits [here](https://hearhellacopters.github.io/dffoo_gateway/notice/credits.html).

# For Android Devices

**Difficulty**: Easy

For getting the game client running again on Android, simply download the apk version of the game you want from [here](https://github.com/hearhellacopters/dfoc). Install it on your device (you may have to make sure the device *allows apps to be installed from unofficial sources*). When you launch the game, tap the `Gear` icon and select `Server URL` to enter in the address displayed on your offline server. It should be formated as displayed with http://[ip address]:[active port]/ (ending in a slash). After entered, it saves and will persist between launches. You can change it later from the Title screen or the Options menu at the home screen. After, just exit the screen and start the game.

![android](./imgs/android.png "Android URL entry")

**Picture cut off at the bottom?** This happened on very wide phones like the Galaxy Z Flip6. Download the newest apk from [here](https://github.com/hearhellacopters/dfoc) and install it over the one you have, without deleting the game first. If you downloaded update 8 before 16:00 UTC (11 AM US Eastern) on December 24, 2026, you don't have the fix, and the game won't ask you to update for this one. Black bars at the sides are normal on these phones.

# For Android Emulators

**Difficulty**: Easy

Any emulators that ran the offical client should be able to run the modded versions. Just follow the direction for [Android Devices](#for-android-devices) after downloading the apk version of the game you want from [here](https://github.com/hearhellacopters/dfoc) and you should be fine. Again, making sure the device *allows apps to be installed from unofficial sources*.

## Recommended Android Emulators

### [MuMu Player](https://www.mumuplayer.com/)

**Difficulty**: Easy

![mumu](./imgs/mumu.png "MuMu Player")

[MuMu Player](https://www.mumuplayer.com/) as of v5.0 is ad and bloatware free. On Windows, it works with Hyper-V enabled as well as a bunch of improvements over other emulators I have tried. There are versions for Mac and a beta for Linux as of writing this. This is our recommended emulator for Windows.

### [Waydroid](https://waydro.id/)

**Difficulty**: Easy

![waydroid](./imgs/waydroid.png "Waydroid for Linux")

If you have a Linux based system, [Waydroid](https://waydro.id/) is the way to go. Being that both the Android client and Linux are Arm64 based, Waydroid is less of an emultor and more of a transition layer. You'll get not only the best performance outside of a Android device, but also the most integrated. This is our recommended emulator for Linux systems.

### [Windows Subsystem for Android](https://github.com/MustardChef/WSABuilds/releases)

**Difficulty**: Medium / Hard

![WSA](./imgs/wsa.png "Windows Subsystem for Android")

If you're running Windows 11, one of the (formally) best integrated emulator you can get is [Windows Subsystem for Android](https://github.com/MustardChef/WSABuilds/releases). It has the feel of Waydroid for Linux but on Windows. Apps have their own window and apk files are installed directly to your system as if they were Windows apps. 

Unfortunately, Windows has stop support for this system as of 2025 and taken down most methods of installation. But fortunately [MustardChef](https://github.com/MustardChef/WSABuilds) on github has maintained a working build. There are issues and it can break (and has) on any given Windows update. But if a fully integrated system is what you're looking for, this might be worth the headache.

Go to [MustardChef release](https://github.com/MustardChef/WSABuilds/releases) for Windows 11 x64 builds (or ARM64 if you're running Windows installed on a Mac machine). Look for `NoGApps-RemovedAmazon` in the file title for a bare bones, no bloatware set up. Follow the install instructions. Then for the best preformance use these settings:

In `Advanced Settings`: 
- Turn on `Developer mode`. 
- In `Memory and preformance`, set memory allocations to least `6 GB` (recommended `Custom 8192` as 8 GB)
- Set `Graphics preference` to `High preformance`
- Set `Window focus` to `Independent`

In `Experimental features`:
- Turn on `Local network access` 
- Turn on `Share user folders` then set it to where you downloaded the .apk files.

If you have `Share user folders` on, click back to the `System` tab then open `Files`. It should open the Files app to display a `Windows` folder at the bottom. The apk file should be displayed inside. Clicking on it will install the game client. You can verify that it installed by clicking the `Apps` tab in `Windows Subsystem for Android` window and seeing if it's displayed.

As a bonus, if you have `Local network access` active and you're on the same system running the offline server, you can keep the offline server URL to the default `http://127.0.0.1:8000/`. The the client will automatically connect without the need for a machine IP address.

# For iOS Devices

**Difficulty**: Hard

With Opera Omnia for iOS, the method is a little different as Apple has more protections but you do have a few options for sideloading. 

The easiest way is if you have a jailbroken device. You can simply download the ipa version of the game you want from [here](https://github.com/hearhellacopters/dfoc) and install it with whatever installer you use. It works just like Android then. When you launch the game, tap the `Gear` icon and select `Server URL` to enter in the address displayed on your offline server. It should be formated as displayed with http://[ip address]:[active port]/ (ending in a slash). After entered, it saves and will persist between launches. You can change it later from the Title screen or the Options menu at the home screen. After, just exit the screen and start the game.

![ios](./imgs/android.png "iOS settings")

## Recommended Sideload Options

For non-Jailbroken devices. Whichever one you use, do the [First Launch](#first-launch-on-ios) steps after installing or the game won't open (TrollStore doesn't need them).

### [Sideloadly](https://sideloadly.io/)

**Difficulty**: Medium

![sideloadly](./imgs/sideloadly.png "Sideloadly for iOS and Mac")

Check out [Sideloadly](https://sideloadly.io/) for a non-jailbroken method of installation. You can use this program to not only sideload apps to your non-jailbroken iOS device but also your Mac. It requires a server running on your machine that you sideloaded from to have access to refreshing the install of the app or it will expire after 7 days.

Leave the install mode on `Apple ID Sideload` (the default), and don't add any tweaks. After it installs, do the [First Launch](#first-launch-on-ios) steps.

__Note:__ All sideload apps have a 7 day window of operation for free Apple Developer accounts. You will need to re-new the app on the device between those 7 days for it to continue to work. Free developer accounts only allow 3 apps installed at a time (per account __NOT__ device). So make sure you choose what apps you want very carefully as you can't revoke any, you'll have to wait for time to expire before you can add another.

### [AltStore](https://altstore.io/)

**Difficulty**: Medium

![altstore](./imgs/altstore.png "AltStore for iOS")

[AltStore](https://altstore.io/) works just like [Sideloadly](#sideloadly) on non-jailbroken devices but it's an app that installs directly to your device. It allows you to install other apps directly from within the device without using a PC or Mac machine there after. But it uses the same tech as Sideloadly so you will also need a server running on your machine that you sideloaded on as well a free app slot for testing. You can add the repo as a source to download the game clients directly via `https://raw.githubusercontent.com/hearhellacopters/dffoo_gateway/refs/heads/main/AltSource.json`

AltStore needs iOS 17.4 or later. Use the latest version of both AltStore and AltServer, as older ones can fail to sign in to your Apple ID. If you see `The app is in an invalid format`, refresh the source and install again. If you saved the ipa before December 24, 2026, delete it and download it again.

__Note:__ All sideload apps have a 7 day window of operation for free Apple Developer accounts. You will need to re-new the app on the device between those 7 days for it to continue to work. Free developer accounts only allow 3 apps installed at a time (per account __NOT__ device). __And AltStore will take up one.__ So make sure you choose what apps you want very carefully as you can't revoke any, you'll have to wait for time to expire before you can add another. __If you have AltStore and the GL and JP verisons, that's all 3 slots!__

### [SideStore](https://sidestore.io/)

**Difficulty**: Medium

![sidestore](./imgs/sidestore.png "SideStore for iOS")

[SideStore](https://sidestore.io/) is an alternative to [AltStore](#altstore). It works in the same manner but __does NOT need a server running on your machine that you sideloaded on__. It allows you to install other apps directly from within the device without using a PC or Mac machine after sideloading the main app. But it does use a VPN, so if you use a VPN, you will have to switch back while using it. Like AltStore, you can add the repo as a source to download the game clients directly via `https://raw.githubusercontent.com/hearhellacopters/dffoo_gateway/refs/heads/main/AltSource.json`

__Note:__ All sideload apps have a 7 day window of operation for free Apple Developer accounts. You will need to re-new the app on the device between those 7 days for it to continue to work. Free developer accounts only allow 3 apps installed at a time (per account __NOT__ device). __And SideStore will take up one.__ So make sure you choose what apps you want very carefully as you can't revoke any, you'll have to wait for time to expire before you can add another. __If you have SideStore and the GL and JP verisons, that's all 3 slots!__

### [TrollStore](https://ios.cfw.guide/installing-trollstore/)

**Difficulty**: Medium

![trollstore](./imgs/trollstore.png "Trollstore for iOS")

If you have an iOS device with with an OS between iOS 14 and iOS 17 [TrollStore](https://ios.cfw.guide/installing-trollstore/) should be able to work. Unlike [Sideloadly](#sideloadly) and [AltStore] (#altstore), it will allows apps to be perma-signed to the device without the need for refreshing once a week.

## First Launch on iOS

iOS blocks sideloaded apps until you allow them. After installing with Sideloadly, AltStore or SideStore, do this once on the device:

1. **Trust the app.** Make sure the device is online, then go to `Settings` > `General` > `VPN & Device Management`. Tap the Apple ID email you installed with, then tap `Trust`.
2. **Turn on Developer Mode** (iOS 16 and later). Go to `Settings` > `Privacy & Security`, scroll down to `Developer Mode` and turn it on. The device restarts, then asks you to confirm. If `Developer Mode` isn't listed, install the game first and look again.
3. **Open the game.** If it asks to find devices on your local network, tap `Allow`. It needs this to reach a server on your home network.
4. **Enter your server's address.** Tap the `Gear` icon and select `Server URL`, as described in [iOS Devices](#for-ios-devices).

## If the Game Won't Open on iOS

| What you see | What to do |
| --- | --- |
| `Untrusted Developer` | Trust the app (step 1 above). |
| `Developer Mode Required` | Turn on Developer Mode (step 2 above). |
| It worked before, then stopped after about 7 days | The install expired. Install it again with the same Apple ID, without deleting the game first. |
| It opens, then closes right away | Delete the game, download the newest ipa from [here](https://github.com/hearhellacopters/dfoc) and install it again. |
| It opens but can't connect | Check the `Server URL`, that the server is running, and that the game is turned on in `Settings` > `Privacy & Security` > `Local Network`. |

Still stuck? [Report it](https://github.com/hearhellacopters/dffoo_issues/issues) with your device, iOS version, how you installed it and exactly what you see. If the game opens and then closes, add the crash log too: `Settings` > `Privacy & Security` > `Analytics & Improvements` > `Analytics Data`, the newest entry starting with `OperaOmnia`.

# For Mac Machines

**Difficulty**: Medium

Follow the direction for [iOS Devices](#for-ios-devices), then use [Sideloadly](https://sideloadly.io/) to install it directly to your Mac. **NOTE:** While this should work, I haven't tested this. You will also have the same limits as Sideloadly for iOS where you need to refresh the app every 7 days.

# For Linux Machines

**Difficulty**: Easy

Check out [Waydroid](https://waydro.id/) and in the [Android Emulators](#waydroid) section. Linux having the same processor instructions as Android (Arm64) allows for an easy transition layer. Waydroid is the best option for a smooth experience.

# Playing Away From Home (Tailscale)

**Difficulty**: Easy

The game normally needs your device and the computer running the offline server on the same network. [Tailscale](https://tailscale.com/) is a free app that links your own devices privately, so you can play from anywhere. This is optional.

1. Install [Tailscale](https://tailscale.com/download) on the server computer and on your device, and sign in to the same account on both.
2. In Tailscale, find the server computer's address. It starts with `100.`
3. In the game, tap the `Gear` icon, select `Server URL` and enter that address with the port, such as `http://100.101.102.103:8000/` (ending in a slash).

The same address works at home too, as long as Tailscale is on in both places.

- The server may now show the `100.` address when it starts. To choose which one it shows, set `IP_ADDRESS` in the server's settings.
- Phones and tablets can only run one VPN at a time, so turn any other VPN off. [SideStore](#sidestore) uses one too: switch to it to refresh your apps, then switch back.
- If the game stops connecting after some months, sign in to Tailscale again. You can turn off key expiry for the server computer on Tailscale's website.
- To let a friend play on your server, share that one computer with them from Tailscale's website.
- __Do not__ open the server's port on your router or use Tailscale's Funnel. Both put your server on the public internet.

# Unsupported Guides

Some things are possible but not supported, such as running the server on an Android phone. Those guides are on [their own page](./UNSUPPORTED.md). Please don't expect help or fixes for them.
