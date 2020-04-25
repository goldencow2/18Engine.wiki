_(This page is a rough work-in-progress just to get something written down)_

Here are some ways to combine options or use options not mentioned in the tutorial to do particular tasks. If there's something not mentioned here, feel free to post it on the issues tab up top.

### Changing how much revenue a private company pays mid-game.
* For private companies that close, simply removing them from the player's hand or the company charter will cause them to stop paying. You may even delete them or stash them in a bag, though in general this is bad practice in any mod with scripts.

* If your private companies needs multiple different pay-out values, copy and paste the private company once for each value it can pay. Give each of these copies its own description according to the format for private companies,  `Private#`. Technically you could stop there and have your players swap the private company certificate out as need be, but you could also use TTS's [States feature](https://kb.tabletopsimulator.com/host-guides/creating-states/) to combine them into a single object. When this combined object changes states, it will also change its description.
  * Don't try this trick with any object where you provided a GUID _(such as a charter)_. Objects combined into one with the States feature will have different GUIDs and the state currently not showing won't be found by the script _(and probably crash it)_.

### Changing how much percentage a certificate represents mid-game.
* Currently you'll need to use the same multiple-objects workaround described for privates above. You'll also need to set `SHARE_DESCRIPTIONS_ARE_PERCENTAGE = true` or the script will assume your company always has 10 shares.
* Give me, like, a week and there will be a button for changing issue-size mid-game which will be much better for your players.

### Minor Companies (companies that have only a single certificate represented by the charter itself)

### Shares with negative values