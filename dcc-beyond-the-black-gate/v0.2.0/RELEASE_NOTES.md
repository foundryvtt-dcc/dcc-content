Release v0.2.0

## Before You Update
* This version needs DCC system 0.70.94 or later. Foundry won't activate the module on an older system, so update the system first.
* The adventure compendium is now hidden from players by default. If you already chose to show or hide it in a world, your choice is kept. To show it to players, right-click the compendium, choose Configure Ownership, and set Player to Observer.
* Updating does not change content you already imported. To get the fixes below in an existing world, import the adventure again. Importing again overwrites any changes you made to the imported content, so skip it if you want to keep them.

## What Changed
* The module no longer contains any JavaScript. The DCC system now shows the welcome window and runs the import.

## Fixes
* Seven pregenerated characters show their portraits without needing the Jewels of the Carnifex module.

## Release Notes:
* Update version.txt (#5) — @cyface
* Use the module's own character portraits (#4) — @cyface
* Remove all JavaScript: welcome, import and pack scripts come from the DCC system (#3) — @cyface
* chore: bump GitHub Actions to latest (checkout v6) (#2) — @cyface
