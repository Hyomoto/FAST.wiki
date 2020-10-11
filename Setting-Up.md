## Installation
From the [Releases](https://github.com/Hyomoto/FASTv33/releases) tab for this repo, download the .yymps file for the latest version. There are two release packages: the full package and core. Core contains only FAST Core for users who want only the basic features. Once downloaded, load up your project in the GMS2.3 IDE. Click on "Tools" on the main window toolbar. Select "Import Local Package" from the drop-down menu, then import FAST and add all. FAST is self-configuring, and only requires input for the features you wish to use.

## Updating
Updating FAST is as simple as downloading the latest release, and re-importing it.  Simply overwrite all previous files.  However, GMS2.3 has a bug that may break constructor inheritance. In that event you can delete FAST and reimport it, or use Sauhan's YYP Maker tool to fix the project.

## Removal
Deleting FAST from a project is as simple as deleting the FAST folder in the resource browser. Additionally, all modules are in their own folders so you can also remove specific components you don't want by removing those folders.  Check module dependencies if you aren't sure if you need a module.