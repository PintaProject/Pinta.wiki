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

TODO