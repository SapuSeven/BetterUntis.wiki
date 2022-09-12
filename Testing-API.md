### _**The Testing API is still work-in-progress. Not all features are supported yet.**_

<img src="https://user-images.githubusercontent.com/9549504/189631164-b0f3a754-31de-41cf-967b-92bd84bad0cf.png" align="right" width="300" height="300" />

To allow developing and testing the app without a valid account and to keep traffic to the real API low, I have created my own API.
It emulates the Untis API but returns fake data without any real functionality (like user account management).

For the time being, I decided to keep the project closed-source. Rest assured that there's no data being stored or collected on my servers.

To use the Testing API, you just need to create a new profile within BetterUntis with the following settings:

* School name or ID: _any non-empty string_
* Anonymous login: **enable**
* Show advanced settings: **enable**
* Untis API path: [`https://api.sapuseven.com/untis/testing`](https://api.sapuseven.com/untis/testing)

Alternatively, just scan the QR code to the right.

<details>
  <summary>Old version</summary>


To use this Testing API, you just need to create a new profile within BetterUntis with the following advanced settings:

> <img src="/SapuSeven/BetterUntis/wiki/images/testing-api-settings.png" width="400">

* Untis API Path: [`https://sapuseven.com/app/BetterUntis/testing-api/API.php`](https://sapuseven.com/app/BetterUntis/testing-api/API.php)
* [x] <strike>Skip school id resolution</strike> _- Not required any more_
* [x] Skip app secret resolution _(optional for now)_

***

As of now, it does not matter which school id or user data you input.
</details>

# Official Demo Accounts

These accounts are provided by the Untis GmbH, so there is no control over them.

**Update: Untis seems to have disabled all demo account access.
The accounts listed below will not work any more.**

<details>
  <summary>Accounts</summary>

## Teacher Demo Account

* School name: `demomobile`
* Username: `hero`
* Key or Password: `EL4YJQXIPD3ZSG7U`
* Untis API Path: [`https://demo.webuntis.com/WebUntis/jsonrpc_intern.do`](https://demo.webuntis.com/WebUntis/jsonrpc_intern.do)
* [x] Skip school id resolution
* [x] Skip app secret resolution

</details>
