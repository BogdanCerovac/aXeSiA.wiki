# Welcome to the aXeSiA wiki!

## Intro

### Main pitch
Running automatic accessibility (and for example performance) tests against list of urls parsed from site's sitemap.xml and getting a simple statistics with trends etc.

### Warning
This is a quick and dirty prototype I made in my spare time, for axe-hackaton, and I do not take any responsibility for it!
Please also note that some sites have special policies and it can even be illegal to crawl them - so make sure you are allowed to crawl a site before using this software. 

## Installation

NodeJS LTS needed, then just run `npm ci` to install the project with a clean slate (because of dependencies). Currently only tested on Windows...

## Runtime

Currently we are using hard-coded Javascript object with following structure;

`const mainCFG = {
  mainURL: 'https://www.itumx.no/sitemap.xml',
  cookieConsent: {
    selector: '#onetrust-accept-btn-handler',
    waitForReload: false
  },
  pathForScreenshots : './out/screens/test/'
};`

* `mainURL` - should be a full, valid URL pointing to site's sitemap.xml
* `cookieConsent` can be set to `false` if you do not need to click on a cookie consent button. Otherwise use  CSS `selector` of the desired button (for example "I agree" etc.) and define `waitForReload `true/false if page will need to be reloaded after click.
* `pathForScreenshots` is your local path for screenshots if you want them

## Analytics

TODO

## Known issues

* sometimes cookie consent script does not detect the button although it is there when checking the page. Or sometimes we click on the button but cookie consent provider uses some techniques that does not persist cookie consent between page loads... TBD

## To be defined

* a lot of opportunities with better code, UI, SaaS, hosting, multiple threads, statistics and data mining, forecasting, regression testing, additional integrations with non-open source and external APIs, etc.
