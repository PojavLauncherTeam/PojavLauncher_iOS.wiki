PojavLauncher can easily be built from source using a Mac and the scripts provided on the root of this repository. 

## Prerequesites

Here's what you'll need to build PojavLauncher:

* Xcode 11.7 or later
   * This version runs on **macOS 10.15.2 or later**.
* iOS 13.4 SDK
   * Although you'll be using the iOS 13 SDK, it will still run on iOS 12.
* Java Development Kit (JDK) 8
* Homebrew
* `gradle`, `cmake`, `wget`, `ldid`, `dpkg` and `fakeroot`

## Grabbing dependencies

1. Download Xcode 11.7 from [here](https://developer.apple.com/downloads/more). You don't need a paid Apple Developer account to access this page.

2. Download the iOS 13.4 SDK. 

3. If you don't have it, install Homebrew:  
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

4. If you don't have it, install the JDK:  
`brew install openjdk@8`

5. Install the build prerequesites:  
`brew install cmake wget ldid dpkg fakeroot gradle`

6. Clone the repository, or bring your own fork's URL:  
`git clone https://github.com/PojavLauncherTeam/PojavLauncher_iOS.git`

7. Ensure that the scripts can run:  
`cd PojavLauncher_iOS && chmod +x scripts/*.sh`
## Compiling PojavLauncher

1. First, we'll build the Java application:   
`./scripts/build_javaapp.sh`

2. Now it's time for the Storyboards and interface...  
`./scripts/build_natives_cmake.sh` or `./scripts/build_natives_cmake.sh`.  
**CMake Note:** Microsoft authentication may not work on build produced from this script.  
**Clang Note:** If you plan on using another iOS SDK, you’ll need to edit this script to match where your SDK is located. You can also run `./scripts/actions_setup.sh` to download the 13.4 SDK and automatically change the settings.

3. Next, we bring everything all together and sign the binaries!  
`./scripts/build_package.sh`

You should now have a new .dev file sitting in front of you. Go ahead and install this on your iOS device and you're all good to go!

**Note:** If you're switching from Doregon's Repository to building from source and encounter an error when trying to install, you need to uninstall the `pojavlauncher-dev` or `pojavlauncher-zink` package you installed from his repository and then run the install. 