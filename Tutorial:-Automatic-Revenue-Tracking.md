The automatic revenue tracker is a useful tool you can add to your mods to aid the players. Not only will revenue markers be automatically updated when a company pays out dividends, it is also possible for the players to move a revenue marker and the corresponding company will automatically input the appropriate number.

Adding this feature requires only a few well-placed scripting zones, some properly labeled revenue markers, and a handful of values entered into the script.

## 1. Set-up the Scripting Zones
We'll be using 1824 as our example; it has a shelf in the revenue tracker to make room for the logo.  

![](https://i.imgur.com/J8RSZoC.jpg)

We need to cover the entire revenue tracker with one or more scripting zones. In order to deal with the shelf, we'll use two: One to cover the top two rows of the tracker and one to cover the longer, bottom row.   

Draw a scripting zone with the scripting zone tool.  

![](https://i.imgur.com/Pdav1gG.jpg)

Use the gizmo tool to adjust the zone. Make sure its rotation is set to {0,0,0} to line it up straight _(now would also be a good time to ensure that your revenue tracker is also rotated straight)_ Position the zone to line up precisely with the corner of the revenue tracker -- the more accurate you are the better your results will be.  

![](https://i.imgur.com/VGtzyUV.jpg)

Adjusting the size of the scripting zone is easier if you use the volume scale tool found under the gizmo menu. Stretch the zone to include the rest of the desired area.  

![](https://i.imgur.com/vSAf6Zm.jpg)

**Caution:** When you select an object with the gizmo tool, a green box will surround it. This green box might be slightly off from the actual position of the zone and shouldn't be used to help you line up the zone.  

If your revenue tracker is completely rectangular, then you're done. With 1824 we'll need a second zone to cover the last row so we just repeat the process.  

![](https://i.imgur.com/MLVnpPN.jpg)
![](https://i.imgur.com/xoSzgtZ.jpg)

A few notes before we move on:  
* The height and y-position of the zones are irrelevant. In fact, the scripting zone isn't really used at all. It's just the easiest way to draw a rectangle on the board that the script can recognize.
* It's okay if the zones overlap a little.
* Currently this feature requires your revenue tracker is rotated along the default angle. Rotate your camera so that left and right is along the x-axis and top to bottom is along the z axis, like this crude diagram:  
_(This is the default angle you see when you make a new mod, but it doesn't hurt to check)_  
![](https://i.imgur.com/dcPaTH2.jpg)

Your revenue tracker should be legible, left-to-right, at this angle.

## Revenue Markers  
Each company that you want tracked will need a token with the description `Name Revenue` or `NameRevenue`. The name should match the name given to the company in its table in the script. `Revenue` is just the word "Revenue". "REVENUE" or "revenue" will work as well.

![](https://i.imgur.com/spv0yqa.jpg)

If you'd like, you can give this description to all of the company's tokens. Otherwise you'll need to make it clear to the players which token should be used to track revenue. In this example I've placed one token from each company down here to make it obvious.  

**Optionally** and **in addition to** the label, you can provide the marker's GUID to the script with `revenueTrackerGUID` like so:  

![](https://i.imgur.com/blpkga7.jpg)

_(This can only take one value, so it is only suitable if there's a single, obvious revenue marker per company)_  

If this is not set, the script will assume the first token for each company with the proper description dropped onto the revenue tracker is the token that company will use to track revenue. If a company pays out and no token has been dropped for it yet, the script will inform the players to do so. In either case, if a player later drops a different token onto the tracker, the script will update to use this new token.

## The Script
The latest script has this code in place, but if you are updating an older version you'll need to copy the `['REVENUE_TRACKER']` code into the OTHER_ACTORS table so it looks like this:
```lua
gameEntities = {
    OTHER_ACTORS = {
            ['BANK'] = {
                moneyLabelGUID = '92adf6',
            },
            ['PRIVATES'] = {
                payPrivatesButtonGUID = 'e20c6e'
            },
            ['REVENUE_TRACKER'] = {
                {['GUID']='ff23a4', ['ROWS']=2, ['COLS']=32, ['START']=1},
                {['GUID']='4b7ea7', ['ROWS']=1, ['COLS']=36, ['START']=65},
                --etc.
            }

    }, COMPANIES = {
```

Each row in the `['REVENUE_TRACKER']` table corresponds to one of the scripting zones we made. If you have more or less scripting zones you'll need more or less rows. Each row has four values you need to supply:
* `['GUID']` is the GUID of the scripting zone.
* `['ROWS']` and `['COLS']` are the number of rows and columns of the revenue tracker covered by that scripting zone specifically.
* `['START']` is the lowest number on the revenue tracker covered by the scripting zone. If your revenue tracker displays the total revenue, you'll need to divide that number by 10.  

Take a moment to compare this picture of our scripting zones and the values we put in to see if it makes sense _(full size image [here](https://i.imgur.com/xoSzgtZ.jpg))_.
![](https://i.imgur.com/xoSzgtZ.jpg)

There is one more, optional, value that you can supply, `['VERTICAL_INC']`. `['VERTICAL_INC']` is the amount revenue increases if you do down one row. Typically this is just the length of the row so you don't need to supply this value, but you may have an oddly shaped revenue tracker like the one below.

![](https://i.imgur.com/zvYBHfF.png)

The gap in the middle of the tracker means we can't just use one zone, but if we use two zones we need to tell the script to jump from '50' to '110' and from '100' to '160'. We do this by setting `['VERTICAL_INC']=10`, that is, each row should be 10 more than the one above it _(remember it's not 100 because we're working with revenue/10)_.

```lua
            ['REVENUE_TRACKER'] = {
                {['GUID']='0e71b9', ['ROWS']=15, ['COLS']=5, ['START']=1, ['VERTICAL_INC'] = 10,},
                {['GUID']='ac97f1', ['ROWS']=15, ['COLS']=5, ['START']=6, ['VERTICAL_INC'] = 10,},
                --etc.
            },
```

## 9/24/2020 Update
You can now add `['REVERSE_COLS']=true` and `['REVERSE_ROWS']=true` to individual sub-tables in the REVENUE_TRACKER table.

`['REVERSE_COLS']=true` means the numbers count from right-to-left. `['REVERSE_ROWS']=true` means the bottom-most row in the scripting zone should contain the lowest numbers and go upwards from there. **In both cases, `['START']` should still refer to the lowest number in the scripting zone.**

```lua
            ['REVENUE_TRACKER'] = {
                {['GUID']='ff23a4', ['ROWS']=4, ['COLS']=32, ['START']=1, ['REVERSE_ROWS']=true},
            }
```

A "snaking" tracker:
```lua
            ['REVENUE_TRACKER'] = {
                {['GUID']='ff23a4', ['ROWS']=1, ['COLS']=10, ['START']=1,},
                {['GUID']='asdfgh', ['ROWS']=1, ['COLS']=10, ['START']=11, ['REVERSE_COLS']=true},
                {['GUID']='qwerty', ['ROWS']=1, ['COLS']=10, ['START']=21,},
                {['GUID']='zxcvbn', ['ROWS']=1, ['COLS']=10, ['START']=31, ['REVERSE_COLS']=true},
            }
```

## Other Options
If you've followed everything above then you're done. The script will do the following by default:
* Right-Clicking a company's payout button will move it's revenue marker. A tooltip on the button informs the players of this. If a company has no revenue marker the script will not break.
* Moving a company's revenue marker manually will automatically adjust the company's input counter to 10 times the chosen value. You'll have to inform players of this yourself.
* Tokens dropped onto the revenue tracker will snap to position, no snap points or grids or other settings required.
* Tokens dropped onto the revenue tracker will be set to "not sticky", meaning they can be picked up without lifting anything that happens to be stacked on top of them.

There are four options you can set globally or on a per-company basis:
* `TRACK_REVENUE`: If set to false, companies will no longer automatically move their revenue marker and the button tooltip will be hidden. This isn't required, but is aesthetically better if a company has no revenue marker.
```
            ['SB'] = {
                inputCounterGUID = '1072a3',
                moneyLabelGUID = '931cfb',
                charterGUID = '8f8f55',
                TRACK_REVENUE = false,
            },
```
* `TRACK_ON_RIGHT_CLICK`: If set to false, this will reverse the script's behavior. _Left-clicking_ will move the company's revenue marker, right-clicking will not. A tooltip on the button informs the players of this.
```
            ['SB'] = {
                inputCounterGUID = '1072a3',
                moneyLabelGUID = '931cfb',
                charterGUID = '8f8f55',
                TRACK_ON_RIGHT_CLICK = false,
            },
```
* `ADJUST_INPUT_BY_REVENUE`: If set to false, numbers will no longer be automatically entered into the company's input counter.
```
            ['SB'] = {
                inputCounterGUID = '1072a3',
                moneyLabelGUID = '931cfb',
                charterGUID = '8f8f55',
                ADJUST_INPUT_BY_REVENUE = false,
            },
```
* `TRACK_REVENUE_PER_SHARE`: If set to true, the numbers on the revenue tracker will not represent "total revenue / 10" but instead will represent "total revenue / issue size". For 10-share companies this is identical, but for anything else it will show the actual amount of dividends received per share. It is recommended to set `ADJUST_INPUT_BY_REVENUE` to false, as it works unintuitively when combined with this option.
```
            ['SB'] = {
                inputCounterGUID = '1072a3',
                moneyLabelGUID = '931cfb',
                charterGUID = '8f8f55',
                TRACK_REVENUE_PER_SHARE = false,
            },
```