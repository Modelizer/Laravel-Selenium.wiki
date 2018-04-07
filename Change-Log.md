## Welcome to the Laravel Selenium Change Log!

## After v2.0 release all the changes and bug fixes are been push to release board https://github.com/Modelizer/Laravel-Selenium/releases

## v1.2.2
1. Added Middleware to switching to a different database when testing.
2. Clearing cache before booting a browser.

## v1.2.1
1. Incorrect reference of method in auth fixed.

## v1.2.0
1. Bug fixed of `select` API and made interchange parameters.

## v1.1.0
1. Added firefox support.
2. Added `select` and `dontSee` API.

## v1.0.0
1. Added support for selenium server option checkout [selenium option wiki](https://github.com/Modelizer/Selenium/wiki/Selenium-Options).
2. Configured with travis and saucelabs.

## v0.2.8
1. Create a dummy test file command available.
2. Parameters switch `submitForm` now parameters will be `$selector` and second `$inputs`.

## v0.2.7
Added support for Linux(64 bit).

## v0.2.6
`click` method alters to look for any content inside button or HTML tag.

## v0.2.5
`press` method alters to look for any content inside button or HTML tag.

## v0.2.4
InteractWithPage trait bug fixed.

## v0.2.3
Drivers folder deleted! And now drivers will be downloaded as per user-specific operating system.