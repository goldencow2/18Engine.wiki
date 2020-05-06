(bug fixes from before 2.0 aren't listed)

### 2.3
* Inputting values is now much more liberal.
  * You no longer need to enter charterGUID unless the options selected for that company require it (anything that requires the script to know "what's on the charter" such as CHARTER_SHARES_PAY_COMPANY).
  * You no longer need to enter a moneyLabelGUID if the company doesn't have one. This is useful for something like a "national" company that pays varying dividends but doesn't handle money.
* Companies have a NAME option, `NAME = 'asdf'`, which overrides the default name that you see in the logs. 

### 2.2
* New option, COMPANY_CREDITS. If set to true, company money won't mix with bank money. The logs will still say it does, but the actual total won't change.

### 2.1
* Companies can change issue size mid-game.

### 2.0
* Proper saving system

### 1.2.8
* Proportional payouts option

### 1.2
*  Minor companies

### 1.1
* Private companies

### 1.0
* Release
