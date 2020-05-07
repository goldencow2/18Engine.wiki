## What does 18Engine do for me?
18Engine allows players to easily transfer money or payout dividends in 18xx games. It will not count routes, lay tiles, or automate any other tasks. If that sounds appealing for your mod, 18Engine is _(relatively)_ easy to implement.

## What will I need and what will I need to know?
* Download the latest release (Source code.zip) from the [Releases page](https://github.com/goldencow2/18Engine/releases) or just copy the script itself from [HERE](https://github.com/goldencow2/18Engine/blob/master/Global.-1.ttslua).
* While you don't need to be a TTS mod maker to use this, familiarity with non-scripting features of TTS helps. Some features that the typical mod maker won't touch _(scripting zones and GUIDs)_ will be explained below.
* You don't need to know how to code, but you will be asked to open up the script in a text editor and modify or paste in a few values.
* Do not attempt to use the in-game editor for writing code. It's awful. Other than that, any text editor _(Notepad++, Visual Studio, or even plain old Windows-default Notepad)_ will do. If you plan on doing many of these, I'd invest the 15 minutes in installing [Atom and the official TTS Atom plugin](https://api.tabletopsimulator.com/atom/) which can automatically take scripts out of your mod and stick them back in without resorting to copy-paste.
* Once you're familiar with the system, you should expect a game of 1889's size to take about 15 minutes to edit the script and 15 minutes to work with the mod. The latter can go more quickly if you're not as picky about making everything look nice.

# Tutorial -- 1889

## 1. Create your mod.
![](https://i.imgur.com/y5PBOsa.jpg)

Or find a mod you like on the workshop. Here I'll be using [Tomma's 1889 mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1515312978&searchtext=1889). There are no special considerations you need to take when creating your mod* -- other than what I'm about to walk you through below. If your mod already has scripting, this process should still work _(all scripts are different though. See HERE for tips on making sure any old scripting is removed)_.

**Important:** If you are working from a Steam Workshop mod, you'll need to make a saved game and load that saved game -- TTS does not allow you to edit Workshop mods directly.

\* As of this writing, shares must either be an object that can't stack or, if they can stack, cards _(which, for 99% of mods, they are)_. If your shares are, say, custom tiles or tokens make sure to turn off the Stackable option for them.

## 2. Spawn some objects.
Before we even look at the code, the script will require you to provide some objects that it will use to display money totals and accept player input. Optionally, you can use a display for the bank's money and a log for transactions. Let's look at the setup for players, companies, the bank, and a transaction log.

### Players
![](https://i.imgur.com/HuSGBrk.jpg)

By "player" I am referring to the colored seats a player can pick before the game starts. If your mod has more seats than the game actually supports, it may be less confusing _(but not required)_ to delete the extra seats by using the Zone Tool -> Hands -> Left click on the colored cubes of seats you don't want to delete them _(why left click is delete for zones is beyond me)_.   

Each player will need an input counter and a money label. 
* The input counter is just a generic TTS counter that can be spawned from Objects -> Components -> Tools -> Counter.
* The money label can be literally any object. The script will attempt to write numbers on it, with varying readability depending on the object's shape and scale. For this tutorial, I will be using this blue Placard object you'll find bundled with the script. If you place it in your saved objects folder _(typically Documents/My Games/Tabletop Simulator/Saves/Saved Objects)_ you can spawn it from Objects -> Saved Objects.
  * But remember this object can by anything, so feel free to change the placard's size, shape, color, etc. or even make it different for each player and company.

Spawn one of each for each player seat you want your mod to have. 

Note: During the game, players will need to keep any shares they own in their hands. Make sure the hand zones are properly positioned with the gizmo tool.

### Companies
![](https://i.imgur.com/gEZBtCY.jpg)

Like players, each company will need an input counter and money label as described above. Each company also needs a charter, which again can be literally any object but presumably your mod already has some.

Spawn enough objects for each of your companies. 

**TIP:** The exact position of the objects for players and companies is irrelevant. They can be on the charter, off the charter, above, below, to the side, or whatever.

**TIP:** Once you're done implementing the script, you should consider using the Fixed Joint tool _(Combine -> Fixed Joint)_ to attach the objects together so they move as one _(do NOT use the Attach tool, as it will literally combine the objects and the script expects them to be separate)_. 

### The Bank
![](https://i.imgur.com/VDLP3mS.jpg)
Same thing, a money label that can be any object. I've made it nice and big. 

**This is optional.** If your game doesn't have a bank then you don't need to create one.

### A Transaction Log
![](https://i.imgur.com/dBVBOKW.jpg)

**This is optional.** The script will automatically log transactions in the mod's chat, but it can add a little style to have an in-game log. This can be any object again, but as the script simply sets the object's description only Notecards _(Objects -> Components -> Tools -> Notecard)_ will really do anything. The script will automatically set the name and description so you don't need to do anything in that regard.

## 3. Set-Up your Shares
![](https://i.imgur.com/liNsVbZ.jpg)

**This step is important, and easy to screw up.**

The script expects a very particular description to be given to a company's share certificates. For each certificate, right click it and set it's **description field** _(not its name!)_ according to the format `name#`, as shown in the image above.
* 'name' can be anything. Typically you'd use the company's acronym. 
  * **Make sure to write down the name you chose.** You'll have to supply it to the script later. Careful, it's case-sensitive.
  * **Avoid duplicate names.** If two companies use the same name, they will pay money for each others' shares.
  * The actual name field has no effect on the script, and is free to be whatever you want.
* The # can be either the # of shares the certificate represents _(e.g, 1 or 2)_ or the percentage of shares the certificate represents _(e.g, 10, 20, 5, 40)_. In this example I've gone with percentage. 
* There can be any number of spaces before or after the number, e.g, "name   # " works just fine even if the number of spaces is different between certificates.
  * You can choose differently for each company _(though this will mean more work on your part later)_, but all shares of a single company must follow the same format.

**TIP:** Instead of tediously setting the description for all ten shares of a company, do it for the presidency and a normal share and then just copy-paste the normal shares.

**WARNING:** Many 18xx mods use cards as shares, which stack together. If you right click a stack, you'll be setting the description of the stack but NOT the shares inside it. Worse, the script will think the stack itself is a single share if it has the right description. Take your shares out of the stack, give them the description, then put them back.

## 4. Set-up your Private Companies
![](https://i.imgur.com/cAJFMDc.jpg)

If your game has private companies, setting them up is very similar to setting up the shares. Each private company needs the description `Private#` . "Private" must be spelled exactly like this, with the upper-case 'P', and # is the amount of revenue the private company pays _(see HERE if your private companies pay out changing amounts during the game)_.

You will also need to spawn an object to hold a button -- the button that will tell the script to give everyone money for their private companies when it is pressed. Here, I'll use this checker.

## 5. GUIDs and Scripting Zones
One last thing to familiarize yourself with before opening the code are GUIDs and scripting zones.

### GUIDs

![](https://i.imgur.com/vgb9yKD.jpg)

Each object in your game has a **GUID**, or "globally unique identifier". The script will require you to find and copy the GUIDs of some of your objects and paste them in where prompted _(which values you need and where to paste them will be explained in more detail below)_. 

Luckily, this is incredibly simple. Right click the object, hover down to Scripting, and click on the "GUID" option. This will copy the object's GUID to your clipboard and you can paste it with ctrl+v or whatever paste is in your text editor.

**WARNING:** If you delete an object and spawn a new one, the new one will have a different GUID even if it's identical in all other respects. On the other hand, modifying the object in any other way _(changing it's color, position, image, etc.)_ is safe and will do nothing to its GUID. 

**WARNING:** Don't keep your charters in bags. Objects inside bags/stacks/decks don't actually "exist" in TTS, and the script will fail to find them even if you supply the correct GUID.

Once you are ready to code, save your mod to save all of your objects.

### Scripting Zones

![](https://i.imgur.com/PegDZC0.jpg)

In order to actually pay dividends to the right player or company, the script needs to know where the shares are located. Players have a hand and companies have their charters, but for most games the script needs to know where the bank pool and/or the initial offering are. In this 1889 example, shares in the bank pool pay dividends to the companies so the script needs to know where the bank pool is. 
* If your game doesn't need to pay money to the bank pool or initial offering shares, **this step is optional**.

**Scripting Zones** are a way of telling scripts where objects are. Using the Zone tool, select the Scripting option and draw a box encompassing the desired area _(in this picture, the bank pool)_. 
* If you can't get the shape right, don't worry: You can use the Gizmo tool to change a zone's position and dimensions after the fact. 
* Any object even barely touching the zone will be considered inside of it. Make your zone large enough to account for a messy display of shares, but small enough that it doesn't mix with other zones, the player's hand zones, or the charters. A share that is counted in more than one zone will pay dividends twice.
* Getting the GUID of a scripting zone can be tricky. Select the Zone tool and the Scripting option to make all the zones visible, then right click a scripting zone to copy its GUID _(no menu will pop up; it'll just copy instantly and tell you so)_. 
* **WARNING:** Left-clicking a zone with the Zone tool open will delete it, because TTS is dumb and stupid. If you create a new zone, it will have a different GUID.

## 6. Opening the Code.
Before you go any further, save your mod. If you've followed the above steps then the only thing you'll need to change now is the code. 

Open up Global.-1.ttslua in the text editor of your choice _(or, better yet, make sure you've got the latest version by copy-pasting from [HERE](https://github.com/goldencow2/18Engine/blob/master/Global.-1.ttslua))_.

Let's examine this from top-to-bottom. 
* The first line teaches you about comments. Any line proceeded by `--` will be **entirely ignored** by the script. Feel free to delete these lines, keep them in, or add your own.
* The second line is advertising. It'd be nice if you left that in.
* The third line begins with `USE_SAVES = false`. We'll go over this at the end, when you're ready to publish, but until then leave it at 'false'.

## 7. Changing the Game Options
Every 18xx game has unique quirks, so you'll have to manually enter your game options. There are many options you can set; see a full list HERE _(note: WIP. Scroll down to the default values to see the current options)_. 18Engine will provide a default value for anything you don't explicitly list.

You'll need to enter your options in the gameOptions table:
```
gameOptions = {

}
```
For 1889, our options will look like this:
```
gameOptions = {
    BANK_SIZE = 7000,
    TRANSACTION_LOG_GUID = '062af2',
    MONEY_SYMBOL = '円',
    MONEY_SYMBOL_POSITION = 'end',
    BANK_POOL_SHARES_PAY_COMPANY = true,
    BANK_POOL_ZONE_GUID = '2152a7',
    SHARE_DESCRIPTIONS_ARE_PERCENTAGE = true, 
    USE_PRIVATES = true,
}
```
Before I give a brief overview of what these options are, a word needs to be mentioned about formatting. When adding your options to the table, there are a few simple rules you need to follow for the script to work:
* Keep your options within the curly braces: `{ }`
* Make sure each option ends with a comma: `,` It's good practice to end even the last option with a comma in case you decide to add more later.
* All options should be written as "option name equals value". Always use an equal sign, always provide a value, and always make sure you've spelled the option correctly _(including capitalization)_.
* If an option's value is a simple number, true, or false, then type it directly. All other values must be enclosed in quotation marks, `' '` or `" "`. Most notably this includes GUIDs, even if that GUID is a bunch of numbers.

Other than that, Lua is very forgiving on spacing and indentation. Both of the following are valid, for example.
```
gameOptions = {BANK_SIZE=7000,TRANSACTION_LOG_GUID='062af2',MONEY_SYMBOL='円',MONEY_SYMBOL_POSITION='end', BANK_POOL_SHARES_PAY_COMPANY=true,BANK_POOL_ZONE_GUID='2152a7',SHARE_DESCRIPTIONS_ARE_PERCENTAGE=true,USE_PRIVATES=true,}
```
```
gameOptions = {
    BANK_SIZE = 7000,

    TRANSACTION_LOG_GUID = '062af2',

    MONEY_SYMBOL = '円',
    MONEY_SYMBOL_POSITION = 'end',

    BANK_POOL_SHARES_PAY_COMPANY = true,
    BANK_POOL_ZONE_GUID = '2152a7',

    SHARE_DESCRIPTIONS_ARE_PERCENTAGE = true, 

    USE_PRIVATES = true,
}
```
Here is a brief overview of the options we used. Again, a full list of options, their description, and default values can be found HERE. Advanced examples of combining options to do things unique to certain 18xx games can be found HERE.
* `BANK_SIZE` is how much money is included in the bank. If your game has an unlimited bank, then this line should be omitted.
* `TRANSACTION_LOG_GUID` is the GUID of the notecard we spawned to be our transaction log. If you decide not to use one, this line should be omitted.
* `MONEY_SYMBOL` is a cosmetic option for all of your money displays. If you don't want one, omit the line or set it to a blank quote `''`.
* `MONEY_SYMBOL_POSITION` puts the money symbol at the end of the number of `'end'` is the value, or at the front if anything else is given or the line is omitted. 
* `BANK_POOL_SHARES_PAY_COMPANY` means a company should pay dividends to itself for shares it has in the bank pool. Corresponding options include `IPO_SHARES_PAY_COMPANY` and `CHARTER_SHARES_PAY_COMPANY`. All of these are false by default so we've omitted the ones that don't apply.
* `BANK_POOL_ZONE_GUID` is the GUID of the scripting zone we created earlier. If the previous option is true, then this option must be set as well. Correspondingly, use `IPO_ZONE_GUID` for the initial offering. There is no option for charter shares, as the script will always require you to supply the charter GUIDs in the next step. 
* `SHARE_DESCRIPTIONS_ARE_PERCENTAGE` means the script will expect the number in each certificate's description to be its percentage of the company. If this line is omitted or set to false, the number will represent the total number of shares printed on the certificate and it will assume each company has 10 shares.
* `USE_PRIVATES` should be set to true if your game has private companies. If your game has no private companies, this line can be omitted.

## 8. Game Entities: Other Actors
Below the gameOptions table you'll find a larger table named gameEntities. The gameEntities table has three tables inside of it: OTHER_ACTORS, for setting options related to the bank and privates; COMPANIES, for setting options related to the individual companies; and PLAYERS, for setting options related to the individual players.

Let's set up the first of these tables, the OTHER_ACTORS.
```
gameEntities = {
    OTHER_ACTORS = {
            ['BANK'] = {
                moneyLabelGUID = '5d45b4',
            },
            ['PRIVATES'] = {
                payPrivatesButtonGUID = '8be23e'
            },

    }, --code continues below
```
As of this writing, there are only two options you can set here and depending on the game you might not need to set them. 
* In `moneyLabelGUID` you should paste the GUID of the object you chose as your bank's money display. If you don't have one, this line can be left as `''`. If your BANK_SIZE option is set to anything, even 0, then this value is required.
* In `payPrivatesButtonGUID` you should paste the GUID of the object you chose as your button to pay out the private companies _(in this case, that checker I spawned)_. Like above, this is only necessary if USE_PRIVATES is true.

## 9. Game Entities: Companies
This is what you'll see in the next table:
```
}, COMPANIES = {
            ['Example Company'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
                charterGUID = '',
            },

            ['Example Company2'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
                charterGUID = '',
            },

            --- etc.

    },
```
And here it is with two of the 1889 companies added:
```
}, COMPANIES = {
            ['Tosa Kuroshio'] = {
                inputCounterGUID = 'bd5241',
                moneyLabelGUID = '41571c',
                charterGUID = '70bebc',
            },

            ['Sanuki'] = {
                inputCounterGUID = '192292',
                moneyLabelGUID = '272241',
                charterGUID = '07cac3',
            },
    },
```
Each company follows the same format. Copy and paste the example given for each company in your game _(don't forget the commas!)_. 

Each company has two **mandatory** values that you must supply:
* The name, placed between quotes inside the brackets `['Company Name']`. **This should be the exact name you put in the description of your share certificates.** This is also the name printed to chat and the transaction log when the company does things.
* The `inputCounterGUID`, which is the GUID of the counter object you spawned for that company.

Companies have to values that are technically optional, but most games will need them.
* The `moneyLabelGUID`, which is the GUID of the object you chose to display the company's money. If your company doesn't have a label for some reason, you can leave this blank.
* The `charterGUID`, which is the GUID of the company's charter. If your company doesn't have a charter or if your game doesn't need to know if there are privates/shares on the charter you can leave this blank. In 1889's case, private companies can be sold in so the script needs to know where to look for them.

Make sure to delete the example companies, or the script will yell at you for not providing their mandatory values.

**Workflow Tip:** If monitor space allows, having TTS open on one half of the screen and the editor on the other will greatly speed up this process.

Companies can be given additional options or override the global gameOptions on an individual basis. For example 
```
            ['Sanuki'] = {
                inputCounterGUID = '192292',
                moneyLabelGUID = '272241',
                charterGUID = '07cac3',
                BANK_POOL_SHARES_PAY_COMPANY = false,
                shareDescription = 'San',
            },
```
would mean the Sanuki company wouldn't pay itself dividends for bank pool shares and the script will look for the word 'San' in its shares instead of defaulting to the name, 'Sanuki'.

See HERE for a full explanation and list of options.

## 10. Game Entities: Players
This is essentially the same as the previous step.
```
    }, PLAYERS = {
            ['Red'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
            },

            ['White'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
            },

            --- etc.
```
The `inputCounterGUID` and `moneyLabelGUID` are **mandatory** values just as above.

The name between the brackets `[' ']` must be the default name given to the seat by Tabletop Simulator. The full list of colors is [HERE](https://api.tabletopsimulator.com/player-color/) or can be found by hovering over the color after clicking "Change Color". You only need to add the colors for which you've spawned counters and labels for.

**WARNING:** The script expects a hand zone of the correct color for each entry in the PLAYERS table. If you delete or change the color of a hand zone, make sure you update the script as well.

## 11. Finishing Up and Publishing.
![](https://i.imgur.com/Zc0XHQW.jpg)
If you aren't using the Atom text editor, you'll need to open the Scripting menu in TTS from Modding -> Scripting.
1. Save your mod one last time and then reload it, just to be safe.
2. Copy and paste the entire script from your text editor into the box marked "Global". Replace everything that was already there, if anything.
3. Press "Save & Play". **Make absolutely sure your mod is saved first.** The button saves the script, but does not save the mod itself.
4. Save your mod again.

If all went well, everything should work fine. Test out a few rounds solo if you're concerned. 
* The script yell at you if anything goes wrong. If it says "ERROR: blah blah blah", that's me yelling at you for doing it wrong. If it's anything else, that means you probably missed a comma somewhere. If it's not that, then let me know and send me your save file.

If you need to make changes to the mod, you can save it like normal without having to go through the Scripting menu. If you need to make changes to the script, repeat steps 1-4 above.

Once you are satisfied, you can turn saving on. Go back into the top of the script and set `USE_SAVES = true`, then repeat steps 1-4 above. If you don't set this, any money that the bank, companies, and players have will be reset to default whenever a player presses the undo button or loads a save. For that reason, you should also keep this option turned off during testing or it will start saving things you don't want. If you need to reset a save to its default state, turn the option to false, repeat steps 1-4, turn it back to true, and repeat steps 1-4.


***
If you are using the Atom text editor with the official TTS plugin, you can use ctrl+shift+s. This is identical to doing steps 2 and 3 manually, so still save your mod before and after. You should get a "received files" pop-up in Atom and your mod should reload if the script transferred successfully. If not, reload the mod and try again. **Select the entire script and copy it** if this happens to you, as reloading the mod may also reload the old, unedited script into Atom.
***
Your mod is now ready to play or publish to the Steam Workshop. Before you go, please check out THIS LINK for handling the mod during play.
