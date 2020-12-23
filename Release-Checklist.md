# Release Checklist

* Ensure that all bugs targeted for the [next
  release](https://launchpad.net/pinta/+milestones) have been fixed.
* Pull in the updated translations from
  [Launchpad](https://translations.launchpad.net/pinta/trunk/+pots/po).
* Update the list of contributors (Pinta/Dialogs/AboutDialog.cs). Contributors for the release are tracked in `CHANGELOG.md`.
* Ensure that the copyright year in the About Dialog is up to date.
* Write release notes, including a list of bug fixes, new features, and any changes to dependencies that may affect distro packages. The `CHANGELOG.md` file provides a good starting point.
  * Also update the [user guide](https://github.com/PintaProject/user-guide) with any relevant changes.
* Add the release notes to `xdg/pinta.appdata.xml.in` ([example](https://github.com/PintaProject/Pinta/pull/142)).
* Create a release branch (e.g. `release-1.4`) so that development may continue on the master branch.
* Create builds for each platform:
    * Linux: `make dist` and `make dist-zip`. Also [sign the release archives](https://github.com/NicoHood/gpgit#33-create-signed-git-tag).
    * OSX & Windows: Use the installers from the [CI builds](https://github.com/PintaProject/Pinta/actions).
    * Ubuntu: Update the [stable builds PPA](https://github.com/PintaProject/Pinta/wiki/Ubuntu-Packaging-(stable-builds-PPA)).
    * Notify maintainers of the [Flatpak](https://github.com/flathub/com.github.PintaProject.Pinta) and [Snap](https://github.com/MrCarroll/pinta-snap) packages to prepare builds for the new release.
* Add an entry and upload files to the [releases page](https://github.com/PintaProject/Pinta/releases)
* Add the new release to the add-in repository.
* Update the [website](https://github.com/PintaProject/pintaproject.github.io).
* Send an announcement to the [mailing list](https://groups.google.com/g/pinta-project).
* Create a [tag](https://github.com/PintaProject/Pinta/tags) for the release. This should be done automatically when the draft release (https://github.com/PintaProject/Pinta/releases) is published.
* Bump version numbers for the next round of development ([example](https://github.com/PintaProject/Pinta/commit/a1573dd5)) and add a blank entry in `CHANGELOG.md`.