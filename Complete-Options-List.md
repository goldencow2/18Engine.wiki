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
**Description:** This company will have a button that pays the amount entered into its counter to shareholders. Those shareholders might be the players, the bank pool, or the company charter depending on other options set.  
```    
    COMPANIES_CAN_FULL_PAY = true,
    COMPANIES_CAN_FULL_PAY = false,
```

## COMPANIES_CAN_HALF_PAY
**Default value:** false  
**Description:** This company will have a button that pays half of the amount entered into its counter to shareholders and add the remaining amount to the company's treasury. For odd amounts, the amount paid to the shareholders is rounded up to the nearest 10 and the amount withheld rounded down to the nearest 10 _(e.g, a dividend of $110 would pay $60 to the players and $50 to the company)_. This can be changed by setting [HALF_PAY_ROUND](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#half_pay_round).
```    
    COMPANIES_CAN_HALF_PAY = true,
    COMPANIES_CAN_HALF_PAY = false,
```

## HALF_PAY_ROUND
**Default value:** 10  
**Description:** Additional option if [COMPANIES_CAN_HALF_PAY](https://github.com/goldencow2/18Engine/wiki/Complete-Options-List#companies_can_half_pay) is set. After dividing the amount entered into the counter by two, the half paid to the  shareholders is rounded up to the nearest multiple of this value and the amount withheld is rounded down to the nearest multiple of this value. Entering `1` is equivalent to not rounding.  
```
     COMPANIES_CAN_HALF_PAY = true,
     HALF_PAY_ROUND = 20
     --- This company has 20 shares, so we want the halves to round up and down to the nearest 20.
```

## BANK_SIZE
**Default value:** none  
**Description:** The amount of money the bank should have at the start of the game. If this is set to anything, even 0, you must provide the GUID of an object to serve as a bank display in `gameEntities -> Other Actors -> ['BANK'] -> moneyLabelGUID`. The script will let you know if you fail to provide it or if the GUID is invalid.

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
**Description:** The GUID of a Tabletop Simulator Notecard object. If set, the script will automatically log transactions by printing them to the notecard _(all transactions are also logged in the chat, regardless of settings)_. The script will let you know if the GUID is invalid.

```
    TRANSACTION_LOG_GUID = 'theGUID',
```
