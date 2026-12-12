# Arran's WinGet manifests

Windows Package Manager manifests for applications developed by Arran Ubels, available for general use and personal development environments.

## Get the manifests

Install or update [WinGet (App Installer)](https://learn.microsoft.com/windows/package-manager/winget/) and Git. Clone this repository:

```powershell
git clone https://github.com/arran4/winget-pkgs.git
cd winget-pkgs
```

Browse [available manifests](manifests/). The layout groups manifests by publisher, package and version.

**This is currently a manifest collection, not a registered WinGet source.** An online source service is not yet available. You can use local manifests instead.

## Install from a local manifest

Review the manifest files. In an elevated terminal, enable local manifests:

```powershell
winget settings --enable LocalManifestFiles
```

Then install from the version directory, for example:

```powershell
winget validate --manifest .\manifests\a\arran4\pull-packager\0.0.6
winget install --manifest .\manifests\a\arran4\pull-packager\0.0.6
```

Use an available version directory rather than assuming the example is the latest. The manifest specifies the upstream archive and checksum.

## Update or remove

Run `git pull --ff-only` and use the newer version directory with `winget upgrade --manifest <directory>` where supported. Remove the package with `winget uninstall --id arran4.pull-packager --exact`. You can disable local manifest installation again using `winget settings --disable LocalManifestFiles` in an elevated terminal.

## Package updates and support

See [update releases](https://github.com/arran4/winget-pkgs/releases), [WinGet installation documentation](https://learn.microsoft.com/windows/package-manager/winget/install), and [application repositories](https://arran4.github.io/). Report manifest problems in [issues](https://github.com/arran4/winget-pkgs/issues).

## Maintainers

[Pull Packager](https://arran4.github.io/pull-packager/) stages multi-file manifests and validates manifest sets using WinGet before publishing repository changes; native installer trials are separate. Hosting an online WinGet source is a separate task.

## Package catalogue

[Browse the searchable catalogue](https://arran4.github.io/winget-pkgs/) once deployed. It documents local manifests rather than a registered WinGet source. Maintainers can enable Settings → Pages → Source: GitHub Actions; PR previews are downloadable artifacts, and main publishes the site.
