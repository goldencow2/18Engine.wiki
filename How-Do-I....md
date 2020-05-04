Here are some ways to combine options to do more complicated tasks. If something isn't listed here, check the [Complete Options List](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List). If you're still having trouble, please contact me so I can improve this wiki and/or the script.

- [Changing how much revenue a private company pays mid-game.](#changing-how-much-revenue-a-private-company-pays-mid-game)
- [Changing how much percentage a certificate represents mid-game.](#changing-how-much-percentage-a-certificate-represents-mid-game)
- [Minor Companies](#minor-companies)
- [Shares and Privates with negative values](#shares-and-privates-with-negative-values)
- [Option shares / half shares](#option-shares---half-shares)

### Changing how much revenue a private company pays mid-game.
For private companies that close, simply removing them from the player's hand or the company charter will cause them to stop paying. You may even delete them or stash them in a bag, though in general this is bad practice in any mod with scripts.

If your private companies needs multiple different pay-out values, copy and paste the private company once for each value it can pay. Give each of these copies its own description according to the format for private companies,  `Private#`. Technically you could stop there and have your players swap the private company certificate out as need be, but you could also use TTS's [States feature](https://kb.tabletopsimulator.com/host-guides/creating-states/) to combine them into a single object. When this combined object changes states, it will also change its description. It would be helpful, but not necessary, to have different artwork for each state reflecting the current payout.
  * Don't try this trick with any object where you provided a GUID _(such as a charter)_. Objects combined into one with the States feature will have different GUIDs and the state currently not showing won't be found by the script _(and probably crash it)_.

### Changing how much percentage a certificate represents mid-game.
The trick above, with states, will work, but 18Engine has a built-in feature for changing issue size. See [ISSUE_SIZE](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#issue_size).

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

### Option shares / half shares
SHARE_DESCRIPTIONS_ARE_PERCENTAGE is suitable for most strange share values, but it is not compatible with multiple values for ISSUE_SIZE. In this case, including a fractional number in the description _(0.5, etc.)_ works just fine.
```
ISSUE_SIZE = {2,5,10,20}
--A share with the description 0.5 would represent 1/4th, 1/10th, 1/20th, or 1/40th of the company respectively.
```