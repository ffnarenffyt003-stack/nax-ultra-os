# NAX ULTRA OS 0.1.0 (foundation, untested)
Debian 13 "trixie" amd64, XFCE, Calamares installer, Wine.

## Build from a phone
1. Create a GitHub repo with a README, then open Code > Codespaces.
2. Upload nax-ultra-os.zip and run:
   `unzip -o nax-ultra-os.zip && rm nax-ultra-os.zip && git add -A && git commit -m v0.1.0 && git push`
3. Actions tab: wait for the build, download the artifact, unzip it.
4. Write the ISO to the 8 GB USB (for example with Rufus). This erases the USB.

## Before installing
- Boot the live session first and check display, sound and network.
- Back up your files. "Erase disk" destroys Windows 8.1 and all data on that disk.

## Not in 0.1.0
ECE Hub, Control Centre, Monitor, Welcome, Recovery, Store, AI integration,
login and boot themes, icons, animations.
