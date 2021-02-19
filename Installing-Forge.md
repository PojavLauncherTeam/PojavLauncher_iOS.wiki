## Install OptiFine
`launcher_profiles.json` is automatically created since v1.0.1. For v1.0, you need an extra step before continue:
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
- Download Forge installer [here](https://files.minecraftforge.net/). Remember: **Installer** not **Universal**.
- Download this installer helper [Forge-headless.jar](https://github.com/PojavLauncherTeam/PojavLauncher/raw/aabc278f0571e2b116a665833decada35451ac48/app_pojavlauncher/src/main/assets/components/OptiInst.jar).

### Install and launch
- Now, open the terminal
- Type these commands
```
# chmod for the first time
chmod -R +x /usr/lib/jvm/java-16-openjdk/bin

# Launch OptiFine installer
/usr/lib/jvm/java-16-openjdk/bin/java -cp forge-installer-headless.jar:forge-installer.jar me.xfl03.HeadlessInstaller -installClient /var/mobile/Documents/minecraft
```
If at the end of log you got something like below, it means install successful.
```
INSTALL SUCCESSFUL
```
- Go to `/var/mobile/Documents/minecraft/versions` find the installed Forge, copy the name.
- Back to version editor, paste the name.
- Try several launch (if get crashes).
