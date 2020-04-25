_(This page is a rough work-in-progress just to get something written down)_

Here are some ways to combine options or use options not mentioned in the tutorial to do particular tasks. If there's something not mentioned here, feel free to post it on the issues tab up top.

- [Changing how much revenue a private company pays mid-game.](#changing-how-much-revenue-a-private-company-pays-mid-game)
- [Changing how much percentage a certificate represents mid-game.](#changing-how-much-percentage-a-certificate-represents-mid-game)
- [Minor Companies](#minor-companies)
- [Shares and Privates with negative values](#shares-and-privates-with-negative-values)

### Changing how much revenue a private company pays mid-game.
For private companies that close, simply removing them from the player's hand or the company charter will cause them to stop paying. You may even delete them or stash them in a bag, though in general this is bad practice in any mod with scripts.

If your private companies needs multiple different pay-out values, copy and paste the private company once for each value it can pay. Give each of these copies its own description according to the format for private companies,  `Private#`. Technically you could stop there and have your players swap the private company certificate out as need be, but you could also use TTS's [States feature](https://kb.tabletopsimulator.com/host-guides/creating-states/) to combine them into a single object. When this combined object changes states, it will also change its description.
  * Don't try this trick with any object where you provided a GUID _(such as a charter)_. Objects combined into one with the States feature will have different GUIDs and the state currently not showing won't be found by the script _(and probably crash it)_.

### Changing how much percentage a certificate represents mid-game.
Currently you'll need to use the same multiple-objects workaround described for privates above. You'll also need to set `SHARE_DESCRIPTIONS_ARE_PERCENTAGE = true` or the script will assume your company always has 10 shares.
* Give me, like, a week and there will be a button for changing issue-size mid-game which will be much better for your players.

### Minor Companies
By "minor companies" I mean companies which only have a single certificate and that certificate is the company's charter. 18Engine assumes charters and shares are different objects, so you'll need to set `COMPANY_CHARTERS_ARE_SHARES = true,` for the company(s) in question. This will make the company pay its entire dividend to the player who clicked the "pay out" button. Remember you can set game options for individual companies by including it in the company's table:
```
            ['Example Company'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
                charterGUID = '',
                COMPANY_CHARTERS_ARE_SHARES = true,
            }, 
```
For most 18xx games, you'll also want to turn off the company's ability to full pay and turn on its ability to half pay _(but you don't have to if your game is different)_
```
            ['Example Company'] = {
                inputCounterGUID = '',
                moneyLabelGUID = '',
                charterGUID = '',
                COMPANY_CHARTERS_ARE_SHARES = true,
                COMPANIES_CAN_FULL_PAY = false,
                COMPANIES_CAN_HALF_PAY = true,
            }, 
```
The `COMPANY_CHARTERS_ARE_SHARES` option also sets `HALF_PAY_ROUND` to 1 _("don't round half-pays to the nearest 10")_.  
**WARNING:** There is currently no option for a company initially represented by its charter to later start paying out to shares like a normal company. Either a) make a share certificate to place in the player's hands and use the option for changing issue-size described above or b) make an entirely new company with a new charter and transfer all of the minor's assets to it.

### Shares and Privates with negative values
You can use negative numbers in your share/private descriptions and the script will correctly handle it by taking away money when the company pays dividends. This is useful for 1817-style short-selling or some form of loans/bonds.