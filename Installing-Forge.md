## Install Forge
`launcher_profiles.json` is automatically created since v1.1. For v1.0, you need an extra step before continue:
- Create `/var/mobile/Documents/minecraft/launcher_profiles.json`
- Copy and paste contents below to the file.
```
{
  "profiles": {
    "(Default)": {
      "name": "(Default)",
      "lastVersionId": "Unknown"
    }
  },
  "selectedProfile": "(Default)"
}
```

### Preparing and setup
- Install a Terminal (or SSH your device).
- Download Forge installer [here](https://files.minecraftforge.net/). Remember: **Installer** not **Universal**.
- Download this installer helper [Forge-headless.jar](https://github.com/xfl03/ForgeInstallerHeadless/releases/tag/1.0.1).

### Install and launch
- Now, open the terminal
- Type these commands
```
# chmod for the first time
chmod -R +x /usr/lib/jvm/java-16-openjdk/bin

# Launch Forge installer
/usr/lib/jvm/java-16-openjdk/bin/java -cp forge-installer-headless-1.0.1.jar:forge-installer.jar me.xfl03.HeadlessInstaller -progress -installClient /var/mobile/Documents/minecraft
```
Remember replace these with correct installlers path!

If at the end of log you got something like below, it means install successful.
```
INSTALL SUCCESSFUL
```
- Go to `/var/mobile/Documents/minecraft/versions` find the installed Forge, copy the name.
- Back to version editor, paste the name.
- Try several launch (if get crashes).
