# Release Checklist

* Ensure that all bugs targeted for the [next
  release](https://github.com/PintaProject/Pinta/milestones) have been fixed.
* Ensure that [add-ins](https://github.com/PintaProject/Pinta-Community-Addins) have been rebuilt against the latest version
* Ensure that translations are up to date. This should already be the case since Weblate submits PRs automatically for translation changes.
* Update the list of contributors (`Pinta/Actions/Help/AboutDialogAction.cs`). Contributors for the release are tracked in `CHANGELOG.md`.
* Ensure that the copyright year in the About Dialog is up to date.
* Write release notes, including a list of bug fixes, new features, and any changes to dependencies that may affect distro packages. The `CHANGELOG.md` file provides a good starting point.
  * Also update the [user guide](https://github.com/PintaProject/user-guide) with any relevant changes.
* Add the release notes to `xdg/pinta.appdata.xml.in` ([example](https://github.com/PintaProject/Pinta/pull/142)).
* Create a release branch (e.g. `release-1.4`) so that development may continue on the master branch.
  * Also [enabled signed installers](https://github.com/PintaProject/Pinta/commit/18fd2773ad82a23aacb96e0e9f8d62c964999136) for the release branch to catch signing issues before a tag is created
* When ready, create a [signed tag](https://github.com/PintaProject/Pinta/tags) for the release, e.g. `git tag -s 2.0`.
* Create builds for each platform:
  * Linux: run `make dist` and `make dist-zip` from a clean checkout
    * Also [sign the release archives](https://github.com/NicoHood/gpgit#33-create-signed-git-tag) using `installer/linux/sign_release.sh`
    * Test building from the release tarball to ensure that all required files were included
  * OSX & Windows: Use the installers from the [CI builds](https://github.com/PintaProject/Pinta/actions).
  * Notify maintainers of the [Flatpak](https://github.com/flathub/com.github.PintaProject.Pinta) and [Snap](https://github.com/MrCarroll/pinta-snap) packages to prepare builds for the new release.
* Add an entry and upload files to the [releases page](https://github.com/PintaProject/Pinta/releases)
* Update the [website](https://github.com/PintaProject/pintaproject.github.io).
* Send an announcement to the [mailing list](https://groups.google.com/g/pinta-project).
* Bump version numbers for the next round of development ([example](https://github.com/PintaProject/Pinta/commit/c67044439591a298eae4e1f276d7916946bf259b)) and add a blank entry in `CHANGELOG.md`.