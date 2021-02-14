Let's use the installer. Download this installer helper [OptiInst.jar](https://github.com/PojavLauncherTeam/PojavLauncher/raw/aabc278f0571e2b116a665833decada35451ac48/app_pojavlauncher/src/main/assets/components/OptiInst.jar). Puth both Installer and Helper in same place, then in terminal type
```
cd /path/to/downloaded/Optifine/installer
/usr/lib/jvm/java-16-openjdk/bin/java -jar OptiInst.jar Optifine<version>.jar /var/mobile/Documents/minecraft > optifine.log
```
(since output log will be big so I added a redirect to file) Then check that file. If at the end of log, contains
```
INSTALL SUCCESSFUL
```
Then you are ready to play optifine.