This guide assumes that you have set up a basic add-in as described in [Writing an Add-in] (https://github.com/PintaProject/Pinta/wiki/Getting-Started:-Writing-an-Addin).

This guide will describe how to write an effect or adjustment for Pinta. The difference between the two is somewhat arbitrary, but a general rule is that an adjustment is designed to tweak an image (like colors or constrast) while an effect provides a more dramatic change (such as blurring the image). For the rest of the guide, we'll be using the word effect, but this guide applies for adjustments as well.

As an example, we'll be building an add-in to provide a night vision effect for Pinta. The source code for the add-in is available at https://github.com/PintaProject/NightVisionEffect, and the effect can be installed from Pinta's add-in repository.

### The Basics

Ensure that the add-in description file (`.addin.xml`) has the category set to **Effects**. This will make it easier for users to find your effect in the Add-in Gallery. The add-in description file should now look like:

``` xml
<?xml version="1.0" encoding="UTF-8" ?>
<Addin id="NightVisionEffect" version="1.2" category="Effects">
    <Header>
        <Name>Night Vision Effect</Name>
        <Description>A simple add-in that will recolour your image so that it looks like a night vision picture.</Description>
        <Author>Pinta Project</Author>
        <Url>https://github.com/PintaProject/NightVisionEffect</Url>
    </Header>
    <Dependencies>
        <Addin id="Pinta" version="1.5" />
    </Dependencies>
</Addin>
```

All effects inherit from `Pinta.Core.BaseEffect`. There is only one required method to implement: you must provide the name of your effect.

``` csharp
using System;
using Mono.Addins;
using Pinta.Core;

namespace NightVisionAddin
{
    public class NightVisionEffect : BaseEffect
    {
        public override string Name {
            get { return AddinManager.CurrentLocalizer.GetString ("Night Vision"); }
        }
    }
}
```