# Mac update

Aki is testing on mac-v3-signing9 to see if we can update macOS and Xcode without remote desktop, the App Store, or reimaging.

```
# become root
sudo -u root -i

# as root
softwareupdate --install -R -r
# This installs macOS 10.14.6 and restarts
```
