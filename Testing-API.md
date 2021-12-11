### _**This Testing API is still work-in-progress.**_

To allow developing and testing the app without a valid account and to keep traffic to the real API low, I have created my own API.
It emulates the Untis API but returns fake data without any real functionality (like user account management).

***

To use this Testing API, you just need to create a new profile within BetterUntis with the following advanced settings:

> <img src="/SapuSeven/BetterUntis/wiki/images/testing-api-settings.png" width="400">

* Untis API Path: [`https://sapuseven.com/app/BetterUntis/testing-api/API.php`](https://sapuseven.com/app/BetterUntis/testing-api/API.php)
* [x] <strike>Skip school id resolution</strike> _- Not required any more_
* [x] Skip app secret resolution _(optional for now)_

***

As of now, it does not matter which school id or user data you input.

# Official Demo Accounts

These accounts are provided by the Untis GmbH, so there is no control over them.

**Update: Untis seems to have disabled all demo account access.
The accounts listed below will not work any more.**

## Teacher Demo Account

* School name: `demomobile`
* Username: `hero`
* Key or Password: `EL4YJQXIPD3ZSG7U`
* Untis API Path: [`https://demo.webuntis.com/WebUntis/jsonrpc_intern.do`](https://demo.webuntis.com/WebUntis/jsonrpc_intern.do)
* [x] Skip school id resolution
* [x] Skip app secret resolution