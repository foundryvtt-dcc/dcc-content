Release v1.6.0

## Release Notes:
* The welcome window, content import and table settings now come from the DCC system. The import list and your saved table settings are the same (Tim L. White)
* The 22 level-zero pregens open on the Generic sheet instead of turning into Clerics (Tim L. White)
* Fix the links between the Haste and Slow spell tables (Tim L. White)
* For module authors: `game.checkForBrokenLinks`, `game.createClassItems` and `game.createAllClassItems` are gone. Use `game.dcc.checkForBrokenLinks` and `game.dcc.createClassLevelItems` in DCC system 0.70.96 (Tim L. White)

**Before you update:** this version needs DCC system 0.70.95 or later. Foundry won't activate the module on an older system, so update the system first.

**If you already imported the content:** you don't need to import it again. Your settings are kept.
