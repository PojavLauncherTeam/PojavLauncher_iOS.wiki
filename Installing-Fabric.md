## Install Fabric
This method can only be done since v1.0.1. For v1.0, you need an extra step:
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
- Download Fabric installer [here](https://fabricmc.net/use) then pick `Download Installer, universal .jar`.

### Install and launch
- Now, open the terminal
- Type these commands
```
# chmod for the first time
chmod -R +x /usr/lib/jvm/java-16-openjdk/bin

# Launch Fabric installer
/usr/lib/jvm/java-16-openjdk/bin/java -jar /path/to/fabric-installer.jar client -dir . -mcversion [minecraft version]
```
Where: 
* /path/to/fabric-installer.jar: absolute path to Fabric installer jar file.
* [minecraft version]: understand it, example: 1.16.4.

- If you got something like below, it means install successful.
```
S/jrelog  (20248): Loading Fabric Installer: [Fabric installer version]
S/jrelog  (20248): Using latest loader version
S/jrelog  (20248): Installing [Minecraft version] with fabric [Loader version]
S/jrelog  (20248): Done
S/jrelog  (20248): Creating profile
Java Exit code: 0
```
- Back to version selector, swipe all the way down to the bottom, and Fabric will be there.
- Select and try launch.
