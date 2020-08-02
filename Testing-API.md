### _**This Testing API is still work-in-progress.**_

To allow developing and testing the app without a valid account and to keep traffic to the real API low, I have created my own API.
It emulates the Untis API but returns fake data without any real functionality (like user account management).

***

To use this Testing API, you just need to create a new profile within BetterUntis with the following advanced settings:

> <img src="/SapuSeven/BetterUntis/wiki/images/testing-api-settings.png" width="400">

* [x] Untis API Path: [`https://sapuseven.com/app/BetterUntis/testing-api/API.php`](https://sapuseven.com/app/BetterUntis/testing-api/API.php)
* [x] Skip school id resolution
* [x] Skip app secret resolution

***

As of now, it does not matter which school id or user data you input.
