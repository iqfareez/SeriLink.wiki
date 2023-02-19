# Updating [winget](https://github.com/microsoft/winget-cli) manifest

```ps
wingetcreate update -i --version 0.0.4.0 MuhammadFareezIqmal.SeriLink
```

_Replace `0.0.4.0` with actual version number of the application_

The utility will detect the installer as `x86`, so change the installer architecture to `x64`.

Manifest preview:
```txt
Version manifest preview:
# Created using wingetcreate 1.2.5.0
# yaml-language-server: $schema=https://aka.ms/winget-manifest.version.1.4.0.schema.json

PackageIdentifier: MuhammadFareezIqmal.SeriLink
PackageVersion: 0.0.4.0
DefaultLocale: en-US
ManifestType: version
ManifestVersion: 1.4.0

Installer manifest preview:
# Created using wingetcreate 1.2.5.0
# yaml-language-server: $schema=https://aka.ms/winget-manifest.installer.1.4.0.schema.json

PackageIdentifier: MuhammadFareezIqmal.SeriLink
PackageVersion: 0.0.4.0
Installers:
- Architecture: x64
  InstallerType: inno
  Scope: user
  InstallerUrl: https://github.com/iqfareez/SeriLink/releases/download/0.0.4.0/SeriLinkSetup.exe
  InstallerSha256: 42F47B1EE19F18A05617B460D1CD31957BC6537FE39B60AF7418981B2A4B0B6B
  InstallerSwitches:
    Custom: /CURRENTUSER
ManifestType: installer
ManifestVersion: 1.4.0

Default locale manifest preview:
# Created using wingetcreate 1.2.5.0
# yaml-language-server: $schema=https://aka.ms/winget-manifest.defaultLocale.1.4.0.schema.json

PackageIdentifier: MuhammadFareezIqmal.SeriLink
PackageVersion: 0.0.4.0
PackageLocale: en-US
Publisher: Muhammad Fareez Iqmal
PublisherUrl: https://iqfareez.com/
PublisherSupportUrl: https://github.com/iqfareez/SeriLink/issues
Author: Muhammad Fareez Iqmal
PackageName: SeriLink Serial Monitor
PackageUrl: https://github.com/iqfareez/SeriLink
License: MIT License
LicenseUrl: https://github.com/iqfareez/SeriLink/blob/master/LICENSE
ShortDescription: Lightweight Serial Monitor Application
Description: Serial Monitor application (like an Arduino Serial Monitor) for Windows
Moniker: serilink
ReleaseNotesUrl: https://github.com/iqfareez/SeriLink/releases
ManifestType: defaultLocale
ManifestVersion: 1.4.0
```