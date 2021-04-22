## Prerequisites

No, you don't need a computer to install PojavLauncher. Here's what you do need:

* A jailbroken iOS device running 12.0 or later

## Getting PojavLauncher

### If using a jailbreak with Procursus
So you're using **Chimera, Odyssey/Odysseyra1n, or Taurine**, or another jailbreak that comes with the Procursus APT repository, this is for you.

1. Search for "PojavLauncher" in your package manager. 
2. Hit the Install button. 

Your package manager will automatically install the dependencies required to run PojavLauncher.

### If using a jailbreak without Procursus
So you're using **unc0ver, checkra1n**, or another jailbreak that comes with Bingner/Elucubratus, this is for you.

1. Add Doregon's repository with https://doregon.github.io/cydia.
2. Search for "PojavLauncher" in your package manager. 
3. Choose your copy according to your preference:
   * **pojavlauncher** is the stable version, gathered from commit [f9198b4](https://github.com/PojavLauncherTeam/PojavLauncher_iOS/commit/f9198b4a91ce695ffa6c809d7330ff558a144a6d).
   * **pojavlauncher-dev** is the bleeding edge version, gathered from the latest successful commit to this repository, on the `main` branch.
   * **pojavlauncher-zink** is the pre-pre-pre-alpha of our new graphics rendering engine to fix 1.17, gathered from the latest successful commit to this repository, on the `backend_zink` branch. This one is not recommended, but there for testing purposes.
3. Hit the Install button.

Your package manager will automatically install the dependencies required to run PojavLauncher.

### If you want to go manual

1. First, let's download [`openjdk-16-jre.deb`](https://github.com/PojavLauncherTeam/PojavLauncher_iOS/releases/tag/v16-openjdk).

2. Using a file manager like Filza ora terminal, install the JDK.

3. To get the release version, 
    - Go to the Releases tab
    - Find the release you want
    - Download the .deb file
    - Open the .deb in Filza or install via a terminal!

3. To get the latest commit,
    - Download the latest build artifact from [here](https://nightly.link/PojavLauncherTeam/PojavLauncher_iOS/workflows/ios/main/PojavLauncher%20deb.zip)
    - Unzip to reveal the .deb file
    - Open the .deb in Filza or install via a terminal!

## Setting up the JDK
The JDK was packaged without the executable flag, and thus PojavLauncher won't be able to produce good results for you to play. Simply log into a terminal as root and run the following command: 

`chmod -R +x /usr/lib/jvm/java-16-openjdk/bin/*`

Optionally, you can choose to symlink the JDK into `/usr/bin` to not have to type a long command if you wish to manually install mod loaders or check Java:

`ln -s /usr/lib/jvm/java-16-openjdk/bin/java /usr/bin/java`

Now that PojavLauncher has been installed on your iOS device, you can get to [playing](Selecting-different-versions).

