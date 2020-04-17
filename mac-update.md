# Mac update

In [bug 1628491](https://bugzilla.mozilla.org/show_bug.cgi?id=1628491), we need to look at keeping the mac signers' Xcode up to date. This is an attempt to do so without reimaging.

Aki was testing to see if we can update macOS and Xcode without remote desktop, the App Store, or reimaging.

```
# become root
sudo -u root -i

# from https://stackoverflow.com/a/34617930

# list available updates
softwareupdate --list
# Installs macOS 10.14.6 and restarts, assuming that's the only update in the list
softwareupdate --install -R -r

# wait for reboot: ~15min?

# list available updates
softwareupdate --list
# Installs Safari13.1MojaveAuto-13.1 and Security Update 2020-002-10.14.6
softwareupdate --install -R -r

# wait for reboot: ~6min?

# Download Xcode_11.4.xip and Command_Line_Tools_for_Xcode_11.4.dmg from developer.apple.com
# https://download.developer.apple.com/Developer_Tools/Xcode_11.4/Xcode_11.4.xip , needs login
# https://download.developer.apple.com/Developer_Tools/Command_Line_Tools_for_Xcode_11.4/Command_Line_Tools_for_Xcode_11.4.dmg
# Upload it to the mac
# Install XCode```
cd /Applications
sudo mkdir old
sudo mv Xcode.app old  # backup, cleanup later
sudo xip --expand XIP_PATH

# Currently hitting issues mounting the commandline tools dmg; I probably need to puppetize to have a logged in user
# extracted the pkg on my laptop, and tried to install via `sudo install ...`. This may be a Catalina-only pkg??