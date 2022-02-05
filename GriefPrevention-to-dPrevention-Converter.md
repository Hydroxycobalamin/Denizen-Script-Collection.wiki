GriefPrevention to dPrevention Converter is a script which converts GriefPrevention data to [dPrevention](https://forum.denizenscript.com/resources/dprevention.76/)\[[GitHub](https://github.com/Hydroxycobalamin/dPrevention)\].

You must have [dPrevention](https://forum.denizenscript.com/resources/dprevention.76/), [GriefPrevention](https://www.spigotmc.org/resources/griefprevention.1884/) and [Depenizen](https://ci.citizensnpcs.co/view/All/job/Depenizen/) installed. 

To convert the data to dPrevention you have to run the command `/gptodp`. The conversion will start. Please watch your console for the output. After the conversion finished you can safely remove GriefPrevention and should remove this script.

The Converter does not:

* delete GriefPrevention claims and data. It will only read this data to pass it to Denizen.
* convert subdivided claims. Subdivided claims will be lost, the claim itself will be converted.
* expand Y to the worlds min and max height. It converts claims as they are.
* add managers to the claim. This feature doesn't exist in dPrevention.
* add accessors to the claim. This feature doesn't exist in dPrevention.

The Converter does:

* convert the currency 'claimblocks' to the dPrevention related currency 'blocks' for 'from play' and 'bonus blocks'. **It overrides dPrevention blocks, ie: if a player has 500 dPrevention 'blocks' and in GriefPrevention only 100, the player will end up having 100 blocks only.**
* convert GriefPrevention claims to noted Denizen cuboids and create dPrevention claims.
* adds 'builders' to the claim. They will be granted to bypass the flags: `block-break`, `block-place`, `container-access` and `use`.
* adds 'containers' to the claim. They will be granted to bypass the flags: `container-access`.