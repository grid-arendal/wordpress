# WordPress updates

Each plugin checks its own public JSON feed and downloads its own release ZIP. WordPress handles scheduling and installation. A release does not force automatic installation. Websites do not need GitHub credentials.

| Project | Update feed | Release tag |
| --- | --- | --- |
| GRID Accessibility Widget | `widget-updates.json` | `vX.Y.Z` |
| GRID Editorial Tools | `editorial-updates.json` | `editorial-vX.Y.Z` |
| GRID Cookie Consent | `consent-updates.json` | `consent-vX.Y.Z` |

## Publish a new version

1. Update the plugin header, version constant, readme stable tag, and release notes in that project.
2. Merge the new stable version into `main`. For Accessibility Widget and Cookie Consent, GitHub selects versions newer than their published feeds after tests and packaging pass. The release job verifies the ZIP and updates the matching feed. WordPress then discovers the release through its scheduled plugin update check.
3. Editorial Tools can be published through **Actions → Validate WordPress plugins → Run workflow**. A manual release also remains available for the other two plugins.

## Move existing installations to this repository

The transition versions are Accessibility Widget **3.2.1**, Editorial Tools **1.0.2**, and Cookie Consent **1.0.6**. Publish those releases and their feeds here first. Once each feed serves its verified ZIP publicly, publish the identical ZIP through the matching feed in the [original repository](https://github.com/grid-arendal/grid-accessibility-toolbar/releases). The bridge release lets installed copies download from the URL they already trust. Once installed, the new updater uses this repository for future releases.

Keep the original bridge releases and feeds available for sites that update later. The combined 2.x plugin still follows the [separate installation and migration guide](INSTALLATION.md).
