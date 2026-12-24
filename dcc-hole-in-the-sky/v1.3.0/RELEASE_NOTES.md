Release v1.3.0

## Before You Update
* This version needs DCC system 0.70.94 or later. Foundry won't activate the module on an older system, so update the system first.
* The adventure compendium is now hidden from players by default. If you already chose to show or hide it in a world, your choice is kept. To show it to players, right-click the compendium, choose Configure Ownership, and set Player to Observer.
* Updating does not change content you already imported. To get the fixes below in an existing world, import the adventure again. Importing again overwrites any changes you made to the imported content, so skip it if you want to keep them.

## What Changed
* The module no longer contains any JavaScript. The DCC system now shows the welcome window and runs the import.

## Fixes
* Ten item links on the Player Start page open the items in the DCC core book module, which they need.
* The Wheel of Destiny macro posts its roll link to chat, works with no token selected, and can be run by players from that link.
* The Wheel of Destiny macro uses Foundry's current dialog type. Its title, table, die and modifiers are settings at the top, so you can copy it for other tables.

## Release Notes:
* Update version.txt (#23) — @cyface
* Move the Wheel of Destiny macro to Foundry's current dialog (#22) — @cyface
* Fix the Player Start links and the Wheel of Destiny macro (#21) — @cyface
* Remove all JavaScript: welcome, import and pack scripts come from the DCC system (#20) — @cyface
* chore: bump GitHub Actions to latest (checkout v6) (#19) — @cyface
