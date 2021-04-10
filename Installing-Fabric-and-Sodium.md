## Install Fabric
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
- Download Fabric installer [here](https://fabricmc.net/use) then pick `Download Installer, universal .jar`.

### Install and launch
- Now, open the terminal
- Type these commands
```
# chmod for the first time
chmod -R +x /usr/lib/jvm/java-16-openjdk/bin

# There is a bug on Fabric Installer 0.7.1 that gives "Launcher directory not found". This command temporary fix that.
cd /var/mobile/Documents/minecraft

# Launch Fabric installer
/usr/lib/jvm/java-16-openjdk/bin/java -jar [path to fabric-installer.jar] client -dir . -mcversion [minecraft version]
```
Where: 
* [path to fabric-installer.jar]: absolute path to Fabric installer jar file.
* [minecraft version]: just understand it :), example: 1.16.4.

- If you got something like below, it means install successful.
```
Loading Fabric Installer: [Fabric installer version]
Using latest loader version
Installing [Minecraft version] with fabric [Loader version]
Done
Creating profile
$
```
- Go to `/var/mobile/Documents/minecraft/versions` find the installed Fabric, copy the name.
- Back to version editor, paste the name.
- Try several launch (if get crashes).

## Bonus: Installing Sodium Fabric
- [Get Sodium Fabric here](https://github.com/CaffeineMC/sodium-fabric/releases).
- Copy the downloaded Sodium mod to `/var/mobile/Documents/minecraft/mods` folder (create if not exists).
- Now launch Minecraft. **Do not join world yet!**
- Go to Settings -> Video Settings -> Advanced -> Turn off these options<br>
 • Compact vertex format<br>
 • Fog occlusion
- Now you are ready to join world.
- Also, try with Lithium and Phosphor too.