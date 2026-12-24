Release v1.6.0

## Before You Update
* This version needs DCC system 0.70.94 or later. Foundry won't activate the module on an older system, so update the system first.
* The adventure compendium is now hidden from players by default. If you already chose to show or hide it in a world, your choice is kept. To show it to players, right-click the compendium, choose Configure Ownership, and set Player to Observer.
* Updating does not change content you already imported. To get the fixes below in an existing world, import the adventure again. Importing again overwrites any changes you made to the imported content, so skip it if you want to keep them.

## What Changed
* The module no longer contains any JavaScript. The DCC system now shows the welcome window and runs the import.

## Fixes
* The scale mail and spear links on the Guardian Statue open the right items.
* The statue macros now hold their own code. **Copies you made on your hotbar or in the Macros directory will stop working.** Delete them and drag the new ones in from the Macros compendium.

## Release Notes:
* Update version.txt (#13) — @cyface
* Fix two links on the Guardian Statue (#12) — @cyface
* Remove all JavaScript, with self-contained statue macros (#11) — @cyface
* chore: bump GitHub Actions to latest (checkout v6) (#10) — @cyface
