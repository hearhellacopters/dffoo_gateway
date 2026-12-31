# Unsupported Guides

> **Nothing on this page is supported.** These are things testers got working and shared, so they are possible, but please don't expect help or fixes for them. For the normal ways to play, see the [main guide](./README.md).

Table of contents:
- [Running the Server on an Android Phone](#running-the-server-on-an-android-phone)

# Running the Server on an Android Phone

**Difficulty**: Hard

The server is made for a computer. A tester got it running on their phone and shared these steps. If you have a computer you can leave on, use that with [Tailscale](./README.md#playing-away-from-home-tailscale) instead. It is much easier.

Before you start, know that:

- **It takes twice the space.** The server and the game each keep their own copy of the game files. Have about 25 GB free to set it up. It uses about 22 GB once it is done.
- **You need a computer once**, with the server already set up and working on it. This guide copies its files to the phone.
- **Android can close the server at any time** to save memory or battery.
- **Your progress lives inside the Termux app.** Uninstalling Termux or clearing its data deletes it. Make [backups](#5-back-up-your-progress).
- You need a 64-bit Android phone with at least 6 GB of memory. It can't be done on an iPhone or iPad.

## 1. Get the Files Ready on Your Computer

1. Update the server on your computer to the same version as the `linux-arm64` server zip you were given. Use 0.1.6 or later. The two versions must match.
2. Make sure your computer's server has the **Android** game files and the Default patch installed, then stop the server.
3. In the server's folder, put the `assets`, `configs` and `db` folders into one zip named `pc.zip`. With [7-Zip](https://www.7-zip.org/), choose the `zip` format and the `Store` compression level, which is the fastest. If there are downloaded zip files directly inside `assets`, leave them out.
4. On the phone, make a folder named `dffoo` inside `Download`. Copy `pc.zip` and the `linux-arm64` server zip into it. Don't unzip them.

__Note:__ `db` holds your players and your invite key, so the phone won't ask for the key again. From then on, the computer and the phone each keep their own progress. Pick one to play on.

## 2. Install Termux and Debian

1. Install [Termux](https://f-droid.org/packages/com.termux/) from F-Droid. Don't use the one on Google Play.
2. In the phone's `Settings` > `Apps` > `Termux` > `Battery`, choose `Unrestricted`. The names differ a little between phones.
3. Open Termux and run these one at a time. Tap `Allow` when it asks for access to your files, and answer `y` to any question.

```bash
termux-setup-storage
```

```bash
pkg update && pkg upgrade -y
```

```bash
pkg install proot-distro -y
```

```bash
proot-distro install debian
```

```bash
proot-distro login debian
```

The line now starts with `root@localhost`. You are inside Debian.

## 3. Unpack and Start the Server

Still inside Debian, run these one at a time. The second `unzip` takes a few minutes and shows nothing while it works.

```bash
apt update && apt install -y unzip ca-certificates
```

```bash
cd ~ && unzip -q '/sdcard/Download/dffoo/dffoo_server-*-linux-arm64.zip' && mv dffoo_server-*-linux-arm64 dffoo_server
```

```bash
unzip -q -o /sdcard/Download/dffoo/pc.zip -d ~/dffoo_server
```

```bash
cd ~/dffoo_server && ./dffoo_server-linux-arm64
```

When it says it is running, leave Termux open and start the game on the same phone. Set the `Server URL` to `http://127.0.0.1:8000/`, whatever address the server shows. If you play JP and the server starts as GL, change `VER` to `JP` on the admin panel's Settings page and restart the server.

- The admin panel is at `http://127.0.0.1:8081/adminPanel` in the phone's browser.
- To stop the server, press `x` in Termux.
- Once the game works, delete `pc.zip` from the phone to get about 10 GB back.

## 4. Start It With One Word

Stop the server, type `exit` to leave Debian, then run this once:

```bash
echo "termux-wake-lock; proot-distro login debian -- bash -c 'cd ~/dffoo_server && ./dffoo_server-linux-arm64'; termux-wake-unlock" > $PREFIX/bin/dffoo && chmod +x $PREFIX/bin/dffoo
```

From then on, open Termux and type `dffoo`. It also keeps the phone from putting the server to sleep until you stop it.

## 5. Back Up Your Progress

Stop the server, then run this in Termux (not inside Debian):

```bash
proot-distro login debian -- bash -c 'cp -r ~/dffoo_server/db /sdcard/Download/dffoo/db-$(date +%F-%H%M)'
```

This puts a dated copy in `Download/dffoo`. Copy it off the phone now and then.

## 6. Updating

Back up first. Then copy the new `linux-arm64` server zip into `Download/dffoo` and delete the old one. With the server stopped, run this in Termux (not inside Debian):

```bash
proot-distro login debian -- bash -c 'cp /sdcard/Download/dffoo/dffoo_server-*-linux-arm64.zip ~/dffoo_server/update/'
```

Start the server, open the admin panel's **Server** page and choose **Refresh**, **Install**, then **Restart to update**. Update the Default patch on the **Patches** page. Keep Termux open on the screen until each one finishes, as Android can close it partway.

## If Something Goes Wrong

| What you see | What to do |
| --- | --- |
| `Process completed (signal 9)`, or the server stops while you play | Android closed it. Check the battery setting, close other apps and start it again. Some phones have `Disable child process restrictions` in `Developer options`, which helps. |
| The game stops at the same file, or says `Game data has been updated` | An install was cut off. Stop the server, start it again and wait until it says it is running, then restart the game. |
| `Permission denied` or no such file under `/sdcard` | Type `exit` to leave Debian, run `termux-setup-storage` again and tap `Allow`. |
| `No space left on device` | Free up space, then run the same `unzip` line again. |

To remove everything, uninstall Termux and delete `Download/dffoo`. **This deletes your progress on the phone.**
