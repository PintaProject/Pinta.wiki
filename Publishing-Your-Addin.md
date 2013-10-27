Once you have written an add-in, you can upload it to Pinta's add-in repository and make it available for other Pinta users to download and install.

### Add-in Build Configuration

In the root folder of your add-in's repository, create a file named `addin-project.xml`. The add-in repository will use the information in this file when building and packaging your add-in. This file must specify the following information:

* Which version of Pinta to build against.
* Which platforms to make the add-in available for. Normally, this should be `All`, but you can use `Linux`, `Mac`, or `Windows` if you have a platform-specific add-in.
* The path to your add-in's dll.
* The path to your add-in's `.sln` file.
* Which build configuration to use when building the solution.

Here is an example configuration from the [Night Vision Effect] (https://github.com/PintaProject/NightVisionEffect):
``` xml
<AddinProject appVersion="1.5">
    <Project platforms="All">
        <AddinFile>NightVisionAddin/bin/Debug/NightVisionAddin.dll</AddinFile>
        <BuildFile>NightVisionAddin.sln</BuildFile>
        <BuildConfiguration>Debug</BuildConfiguration>
    </Project>
</AddinProject>
```

### Creating an Add-in Project

This part is quite simple: Go to [the Pinta Add-in repository](http://server.robpvn.net:8080/) (temporary url) and create an account by signing in with your openID provider (for example Google). Make sure that your add-in's source code is published to a public source control system (like GitHub, Gitorious or BitBucket). Choose "configure sources" and add the repo location.

Go to the project page and wait for the project to build (refreshing the page might be a good idea), then click publish. Voila, your add-in is now available directly from inside every Pinta install out there. (If the build failed, you can check the build log for an indication of the reason why.)