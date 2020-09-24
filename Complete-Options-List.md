(Note: This is woefully out of date. If you scroll down within the script you can find a complete list of options in gameOptionDefaults which should hopefully be explained well enough)

# Game Options
## Format
Options must be pasted into the gameOptions table in a specific format, such as the example below:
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
* Keep your options within the curly braces: `{ }`
* Make sure each option ends with a comma: `,` It's good practice to end even the last option with a comma in case you decide to add more later.
* All options should be written as "option name equals value". Always use an equal sign, always provide a value, and always make sure you've spelled the option correctly _(including capitalization)_.
* If an option's value is a simple number, true, or false, then type it directly. All other values must be enclosed in quotation marks, `' '` or `" "`. Most notably this includes GUIDs, even if that GUID is a bunch of numbers.

## Overriding Game Options
Game options can also be given to individual companies by including it in that company's table. This will override the default value or the value you entered in the gameOptions table.  

For example, the code below would allow this company to payout half of its dividend.
```
            ['Sanuki'] = {
                inputCounterGUID = '192292',
                moneyLabelGUID = '272241',
                charterGUID = '07cac3',
                COMPANIES_CAN_HALF_PAY = true,
            },
```
_(Note: Not all game options can be used this way, such as BANK_SIZE, but any option that you'd expect to be useful should work properly)_

## COMPANIES_CAN_FULL_PAY
**Default value:** true  
**Value type:**  true/false  
**Description:** This company will have a button that pays the amount entered into its counter to shareholders. Those shareholders might be the players, the bank pool, or the company charter depending on other options set.  
```    
    COMPANIES_CAN_FULL_PAY = true,
    COMPANIES_CAN_FULL_PAY = false,
```

## COMPANIES_CAN_HALF_PAY
**Default value:** false  
**Value type:**  true/false  
**Description:** This company will have a button that pays half of the amount entered into its counter to shareholders and add the remaining amount to the company's treasury. For odd amounts, the amount paid to the shareholders is rounded up to the nearest 10 and the amount withheld rounded down to the nearest 10 _(e.g, a dividend of $110 would pay $60 to the players and $50 to the company)_. This can be changed by setting [HALF_PAY_ROUND](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#half_pay_round).
```    
    COMPANIES_CAN_HALF_PAY = true,
    COMPANIES_CAN_HALF_PAY = false,
```

## HALF_PAY_ROUND
**Default value:** 10  
**Value type:**  number or {table}  
**Description:** Additional option if [COMPANIES_CAN_HALF_PAY](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#companies_can_half_pay) is set. After dividing the amount entered into the counter by two, the half paid to the  shareholders is rounded up to the nearest multiple of this value and the amount withheld is rounded down to the nearest multiple of this value. Entering `1` is equivalent to not rounding.  
```
     COMPANIES_CAN_HALF_PAY = true,
     HALF_PAY_ROUND = 20
     --- This company has 20 shares, so we want the halves to round up and down to the nearest 20.
```
You can enter a table of values for HALF_PAY_ROUND, such as `{1,5,10}`. This is meant to be combined with a table of values for [ISSUE_SIZE](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#issue_size), allowing a different rounding scheme depending on how many shares the company has. The script will inform you if you failed to put in a table for ISSUE_SIZE or if the length of the tables don't match.
```
     COMPANIES_CAN_HALF_PAY = true,
     ISSUE_SIZE = {2,5,10,20}
     HALF_PAY_ROUND = {1,5,10,10}
     --The amount to round to depends on if the company has 2, 5, 10, or 20 shares
```

## BANK_SIZE
**Default value:** none  
**Value type:**  number   
**Description:** The amount of money the bank should have at the start of the game. If this is set to anything, even 0, you must provide the GUID of an object to serve as a bank display in `gameEntities -> Other Actors -> ['BANK'] -> moneyLabelGUID`. The script will inform you if you fail to provide it or if the GUID is invalid.

```
gameOptions = {
     BANK_SIZE = 10000
}

gameEntities = {
    OTHER_ACTORS = {
            ['BANK'] = {
                moneyLabelGUID = 'theGUID',
            },
```

## TRANSACTION_LOG_GUID
**Default value:** none  
**Value type:**  "string"  
**Description:** The GUID of a Tabletop Simulator Notecard object. If set, the script will automatically log transactions by printing them to the notecard _(all transactions are also logged in the chat, regardless of settings)_. The script will inform you if the GUID is invalid.

```
    TRANSACTION_LOG_GUID = 'theGUID',
```

## MONEY_SYMBOL
**Default value:** none  
**Value type:**  "string"  
**Description:** A symbol or word that will be added to the front or end of all money displays and logs. Defaults to the front of the number, set [MONEY_SYMBOL_POSITION](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#money_symbol_position) to move it to the back.
```
    MONEY_SYMBOL = '$',
    MONEY_SYMBOL = 'Splägels',
```

## MONEY_SYMBOL_POSITION
**Default value:** 'front'  
**Value type:**  "string"  
**Description:** Set this to 'end' to move the money symbol set in [MONEY_SYMBOL](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#money_symbol) to the back. This really _should_ be a true/false field but you're stuck with this.
```
    MONEY_SYMBOL_POSITION = 'end',
```

## BANK_POOL_SHARES_PAY_COMPANY & BANK_POOL_ZONE_GUID
**Default value:** false  
**Value type:**  true/false  
**Description:** If set to true, a company will pay itself dividends for any shares in the bank pool _(open market)_. If this option is set in gameOptions or for at least one company, you must set BANK_POOL_ZONE_GUID in gameOptions to the GUID of a [Scripting Zone](https://kb.tabletopsimulator.com/game-tools/zone-tools/#scripting-zone). The script will inform you if you fail to provide a GUID or if the GUID is invalid.
```
    BANK_POOL_SHARES_PAY_COMPANY = true,
    BANK_POOL_ZONE_GUID = 'theGUID',
```

## IPO_SHARES_PAY_COMPANY & IPO_ZONE_GUID
**Default value:** false  
**Value type:**  true/false  
**Description:** If set to true, a company will pay itself dividends for any shares in the IPO _(initial offering)_. If this option is set in gameOptions or for at least one company, you must set IPO_ZONE_GUID in gameOptions to the GUID of a [Scripting Zone](https://kb.tabletopsimulator.com/game-tools/zone-tools/#scripting-zone). The script will inform you if you fail to provide a GUID or if the GUID is invalid.
```
    IPO_SHARES_PAY_COMPANY = true,
    IPO_ZONE_GUID = 'theGUID',
```

## CHARTER_SHARES_PAY_COMPANY
**Default value:** false  
**Value type:**  true/false  
**Description:** If set to true, a company will pay itself dividends for any of its shares on its own charter. 
```
    CHARTER_SHARES_PAY_COMPANY = true,
```

## COMPANIES_CAN_CROSS_INVEST
**Default value:** false  
**Value type:**  true/false  
**Description:** If set to true, the shares of this company (or all companies if set in gameOptions) can be owned by other companies. Note: If setting this for individual companies, that means the set company will _pay_ dividends to other companies. It won't _receive_ dividend from other companies unless COMPANIES_CAN_CROSS_INVEST is true for them as well.
```
     COMPANIES_CAN_CROSS_INVEST = true
```
This option is further modified with `COMPANIES_CAN_OWN_OTHER_SHARES`. This is true by default, but irrelevant if no companies are set with COMPANIES_CAN_CROSS_INVEST. Companies with `COMPANIES_CAN_OWN_OTHER_SHARES` set to false will not be paid dividends for shares in other companies, even if those companies have `COMPANIES_CAN_CROSS_INVEST` set to true.

In practice, if every company can own every company like in 1841 then you can set `COMPANIES_CAN_CROSS_INVEST` to true in gameOptions and call it a day.
```lua
     --This company CAN own shares in other companies and other companies CAN own shares in it.
     COMPANIES_CAN_CROSS_INVEST = true
     COMPANIES_CAN_OWN_OTHER_SHARES = true

     --This company can own shares in other companies but other companies CANNOT own shares in it.
     COMPANIES_CAN_CROSS_INVEST = false
     COMPANIES_CAN_OWN_OTHER_SHARES = true

     --This company CANNOT own shares in other companies but other companies CAN own shares in it.
     COMPANIES_CAN_CROSS_INVEST = true
     COMPANIES_CAN_OWN_OTHER_SHARES = false
```

## COMPANIES_CAN_OWN_OTHER_SHARES
**Default value:** true  
**Value type:**  true/false  
**Description:** If set to true, the shares of this company (or all companies if set in gameOptions) can be owned by other companies. Note: If setting this for individual companies, that means the set company will _pay_ dividends to other companies. It won't _receive_ dividend from other companies unless COMPANIES_CAN_CROSS_INVEST is true for them as well.
```
     COMPANIES_CAN_CROSS_INVEST = true
```

## SHARE_DESCRIPTIONS_ARE_PERCENTAGE
**Default value:** false  
**Value type:**  true/false  
**Description:** If set to true, the script will expect the description of the shares to be the percentage of dividends that share should receive, e.g 5%, 20%, 50%. As a reminder, share descriptions must be of the form `name#` or `name #`
```
    SHARE_DESCRIPTIONS_ARE_PERCENTAGE = false,
    --- A share with the description 'name2' counts as two shares.
    SHARE_DESCRIPTIONS_ARE_PERCENTAGE = true,
    --- A share with the description 'name2' counts as 2%.
```

## USE_PRIVATES
**Default value:** false  
**Value type:**  true/false  
**Description:** Creates a button that, when pressed, will cause any object with the description `Private#` or `Private #` to pay money to the player or company holding it. If this is set, you must provide the GUID of an object to serve as the button in `gameEntities -> Other Actors -> ['PRIVATES'] -> payPrivatesButtonGUID`. The script inform you if you fail to provide it or if the GUID is invalid.

```
gameOptions = {
     USE_PRIVATES = true
}

gameEntities = {
    OTHER_ACTORS = {
            ...
            ['PRIVATES'] = {
                payPrivatesButtonGUID = 'theGUID'
            },
```

## COMPANIES_CAN_OWN_PRIVATES
**Default value:** true  
**Value type:**  true/false  
**Description:** If set to false, the script will not bother to check company charters for privates. Currently a fairly useless setting, eventually it may mean you won't have to provide charter GUIDs when creating your mod.

## ISSUE_SIZE
**Default value:** 10  
**Value type:**  number or {table}  
**Description:** The total number of shares a company has. This option does nothing if SHARE_DESCRIPTIONS_ARE_PERCENTAGE is set to true. In other words, the # in your share descriptions must represent the number of shares that certificate represents.
```
    ISSUE_SIZE = 20
    --Each share represents 1/20th of the company.
```
You can enter a table of values for ISSUE_SIZE, such as `{2,5,10}`. This will automatically create a button that, when clicked, changes the issue size of the company. The button's text will also display the current issue size. The company's default issue size will be the first value listed.
```
    ISSUE_SIZE = {5,10,20}
    --Each share represents 1/5th, 1/10th, or 1/20th of the company.
```
See [HALF_PAY_ROUND](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#half_pay_round) if your companies can both change size and half pay.

## COMPANY_CHARTERS_ARE_SHARES
**Default value:** false  
**Value type:**  true/false  
**Description:** This option turns the company into the typical "minor company" found in certain 18xx games, and thus does several things. See [HERE](https://github.com/goldencow2/18Engine/wiki/How-Do-I...#minor-companies) for a thorough explanation.

## COMPANY_CREDITS
**Default value:** false  
**Value type:**  true/false  
**Description:** Companies with this set to true will not take from or give money to the bank. Only relevant if BANK_SIZE is set. 

## COMPANIES_CAN_BANK_TRANSFER
**Default value:** true  
**Value type:**  true/false  
**Description:** Companies with this set to false will not have "Spend Money" or "Take Money" buttons. This is useful for things that have shares but don't actually handle money themselves.

## COMPANIES_PAY_FLAT_RATE
**Default value:** false  
**Value type:**  true/false  
**Description:** If true, each share pays its owner the amount entered into the input counter instead of dividing that amount between the shares. If SHARE_DESCRIPTIONS_ARE_PERCENTAGE is set, each 10% owned pays this amount. This is useful for game systems that are too complex to be handled as privates but not actually a company in the traditional sense.

## HAND_SHARES_PAY_PLAYER
**Default value:** true  
**Value type:**  true/false  
**Description:** If set to false, the script will not search the players' hands for shares. Typically you'd also set the shareZoneGUID option for each player.

## shareZoneGUID
**Default value:** none  
**Value type:**  "string"  
**Description:** _(This option is added to the table of each individual player)_ The GUID of a scripting zone or any other object _(such as a notecard, a block, etc.)_. If a scripting zone is entered, shares placed in that zone will pay the corresponding player. If an object is entered, shares placed on top of that object will pay the corresponding player. This is in addition to shares in the player's hand unless HAND_SHARES_PAY_PLAYER is set to false.
```
    }, PLAYERS = {
            ['Red'] = {
                inputCounterGUID = 'a7beda',
                moneyLabelGUID = 'b1bbcf',
                shareZoneGUID = '49bc12'
            },
            --etc.
```


