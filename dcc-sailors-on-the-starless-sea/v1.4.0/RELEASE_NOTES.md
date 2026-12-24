Release v1.4.0

## Before You Update
* This version needs DCC system 0.70.94 or later. Foundry won't activate the module on an older system, so update the system first.
* The adventure compendium is now hidden from players by default. If you already chose to show or hide it in a world, your choice is kept. To show it to players, right-click the compendium, choose Configure Ownership, and set Player to Observer.
* You don't need to import the adventure again. Importing again overwrites any changes you made to the imported content.

## What Changed
* The module no longer contains any JavaScript. The DCC system now shows the welcome window and runs the import.

## Release Notes:
* Update version.txt (#29) — @cyface
* Remove all JavaScript: welcome, import and pack scripts come from the DCC system (#28) — @cyface
* chore: bump GitHub Actions to latest (checkout v6) (#27) — @cyface
