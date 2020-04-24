## What will I need and what will I need to know?
* While you don't need to be a TTS mod maker to use this, familiarity with non-scripting features of TTS helps. Some features that the typical mod maker won't touch _(scripting zones and GUIDs)_ will be explained below.
* Do not attempt to use the in-game editor for writing code. It's awful. Other than that any text editor _(Notepad++, Visual Studio, or even plain old Windows-default Notepad)_ will do. If you plan on doing many of these, I'd invest the 15 minutes in installing [Atom and the official TTS Atom plugin](https://api.tabletopsimulator.com/atom/) which can automatically take code out of your mod and stick it back in without resorting to copy-paste.

# Tutorial -- 1889

## 1. Create your mod.
![](https://i.imgur.com/y5PBOsa.jpg)

Or find a mod you like on the workshop. Here I'll be using [Tomma's 1889 mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1515312978&searchtext=1889). There are no special considerations you need to take when creating your mod -- other than what I'm about to walk you through below. If your mod already has scripting, this process should still work _(all scripts are different though. See HERE for tips on making sure any old scripting is removed)_.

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

The script expects a very particular description to be given to a company's share certificates. For each certificate, right click it and set it's **description** _(not its name!)_ field according to the format `name#`, as shown in the image above.
* 'name' can be anything. Typically you'd use the company's acronym. 
  * **Make sure to write down the name you chose.** You'll have to supply it to the script later. Careful, it's case-sensitive.
  * **Avoid duplicate names.** If two companies use the same name, they will pay money for each others' shares.
  * **Be careful of descriptions on other objects.** The script will assume any object with the right description is a share. If the mod has, for example, added descriptions to the charters or tokens then you'll need to remove them or tread very carefully.
* The # can be either the # of shares the certificate represents _(e.g, 1 or 2)_ or the percentage of shares the certificate represents _(e.g, 10, 20, 5, 40)_. In this example I've gone with percentage. 
  * You can choose differently for each company _(though this will mean more work on your part later)_, but all shares of a single company must follow the same format.
  * There can be any number of spaces before or after the number, e.g, "name   # " works just fine even if the number of spaces is different between certificates.

**TIP:** Instead of tediously setting the description for all ten shares of a company, do it for the presidency and a normal share and then just copy-paste the normal shares.

**WARNING:** Many 18xx mods use cards as shares, which stack together. If you right click a stack, you'll be setting the description of the stack but NOT the shares inside it. Worse, the script will think the stack itself is a single share if it has the right description. Take your shares out of the stack, give them the description, then put them back.

## 4. Set-up your Private Companies
![](https://i.imgur.com/cAJFMDc.jpg)

If your game has private companies, setting them up is very similar to setting up the shares. Each private company needs the description `Private#` . "Private" must be spelled exactly like this, with the upper-case 'P', and # is the amount of revenue the private company pays _(see HERE if your private companies pay out changing amounts during the game)_.

You will also need to spawn an object to hold a button -- the button that will tell the script to give everyone money for their private companies when it is pressed. Here I'll use this checker.

## 5. GUIDs and Scripting Zones
One last thing to familiarize yourself with before opening the code are GUIDs and scripting zones.

### GUIDs

![](https://i.imgur.com/vgb9yKD.jpg)

Each object in your game has a **GUID**, or "globally unique identifier". The script will require you to find and copy the GUIDs of some of your objects and paste them in where prompted _(which values you need and where to paste them will be explained in more detail below)_. 

Luckily, this is incredibly simple. Right click the object, hover down to Scripting, and click on the "GUID" option. This will copy the object's GUID to your clipboard and you can paste it with ctrl+v or whatever paste is in your text editor.

**WARNING:** If you delete an object and spawn a new one, the new one will have a different GUID even if it's identical in all other respects. On the other hand, modifying the object in any other way _(changing it's color, position, image, sticking it into a bag, pulling it out, etc.)_ is safe and will do nothing to its GUID. 

Once you are ready to code, saving your mod will also save all the GUID of all of your objects.

### Scripting Zones

![](https://i.imgur.com/PegDZC0.jpg)

In order to actually pay dividends to the right player or company, the script needs to know where the shares are located. Players have a hand and companies have their charters, but for most games the script needs to know where the bank pool and/or the initial offering are. In this 1889 example, shares in the bank pool pay dividends to the companies so the script needs to know where the bank pool is. If your game doesn't need to pay money to the bank pool or initial offering shares, **this step is optional**.

**Scripting Zones** are a way of telling scripts where objects are. Using the Zone tool, select the Scripting option and draw a box encompassing the desired area _(in this picture, the bank pool)_. 
* If you can't get the shape right, don't worry: You can use the Gizmo tool to change a zone's position and dimensions after the fact. 
* Getting the GUID of a scripting zone can be tricky. 


## 6. Opening the code.
Before you go any further, save your mod. If you've followed the above steps then the only thing you'll need to change now is the code. 

Open up Global.-1.ttslua in the text editor of your choice _(or, better yet, make sure you've got the latest version by copy-pasting from [HERE](https://github.com/goldencow2/18Engine/blob/master/Global.-1.ttslua))_.

Let's examine this from top-to-bottom. 
* The first line teaches you about comments. Any line proceeded by `--` will be **entirely ignored** by the script. Feel free to delete these lines, keep them in, or add your own.
* The second line is advertising. It'd be nice if you left that in.
* The third line begins with `USE_SAVES = false`. We'll go over this at the end, when you're ready to publish, but until then leave it at 'false'.

## 6. Changing the game options.
Every 18xx game has unique quirks. 18Engine provides default values for 