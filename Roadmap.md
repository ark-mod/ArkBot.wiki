Last updated: September 16, 2018

It is my goal to release at least once a month to keep pace with ARK development. We do need others to help tinker with the code / libraries and so forth. Please feel free to contribute. If you want to contribute, please do so to the beta branch. Join our discord and we'll be glad to help coordinate the activities on this.

1.84 Will be primarily a bugfix release
* Fix issues currently in logs folder - Unhandled exceptions. 
* SteamID not working with !linksteam in discord
* Logs limited to last 100 (really not helpful) ... increase to ~2k or something.
* defaultConfig.json to be updated to new format

Future releases are still being planned at this time. Wishlist items are many including:

* Better access control handlers - perhaps a DB driven based system?
* Crop plot slot counts are hardcoded so can't work for vanilla and all S+ crop plots correctly
* Formatting in tribe log pull that comes from game has color codes attached that do not work when displayed in web panel. i.e. "<RichColor Color="0.85, 0.15, 0.25, 1">SirShaw uploaded a Quetzal: [OG] Big Bird - Lvl 283" should be a color or parsed out of log pull all together
* add tek generators to "Electrical Generators" tab.
* add element/shards and quantity to fuel in generator tab
* rename "Gasoline %" to "Fuel %" and "Gasoline Quanity" to "Fuel Amount" in arkbot web panel
* Add support for primalitem_gasoline_jstacks_c
* more control over what different user levels can see. (i.e. disable coordinate location for wild creatures for basic users)
* CPU Limiter so it doesn't suck the processors dry while ARK is running
* Better startup control / First Launch onboarding of users
* An actual installer
* Update to Framework 4.7 / Update a few of the built in modules
* Via Discord / Patreon - Membership & ARc Points distribution. Automatic membership management via Patreon.