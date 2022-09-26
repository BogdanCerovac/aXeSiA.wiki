# Welcome to the aXeSiA wiki!

## Intro

https://github.com/BogdanCerovac/aXeSiA/

### Main pitch
Running automatic accessibility (and for example performance) tests against list of URLs parsed from site's sitemap.xml and getting a simple statistics with trends etc.

### Warning
This is a quick and dirty prototype I made in my spare time, for axe-hackaton, and I do not take any responsibility for it!
Please also note that some sites have special policies and it can even be illegal to crawl them - so make sure you are allowed to crawl a site before using this software. [Please read about terms and conditions - no warranty and do check if you can crawl a page before you do it!](https://github.com/BogdanCerovac/aXeSiA/wiki/Terms-and-conditions)

## Installation

NodeJS LTS needed, then just run `npm ci` to install the project with a clean slate (because of dependencies). Currently only tested on Windows...

## Runtime and config

### Using JavaScript config object in `index.js` and then running it with `npm start`

You can use hard-coded JavaScript object with following structure;

`const mainCFG = {
  mainURL: 'https://www.example.com/sitemap.xml',
  cookieConsent: {
    selector: '#accept-cookies-button',
    waitForReload: false
  },
  pathForScreenshots : './out/screens/test/'
};`

* `mainURL` - should be a full, valid URL pointing to site's sitemap.xml
* `cookieConsent` can be set to `false` if you do not need to click on a cookie consent button. Otherwise use  CSS `selector` of the desired button (for example "I agree" etc.) and define `waitForReload `true/false if page will need to be reloaded after click.
* `pathForScreenshots` is your local path for screenshots if you want them

### You can also run `node index.js` with parameters

For example `node index.js --mainURL=https://www.example.com/sitemap.xml --debug=true`  (cookie consent support in command line TODO)

Added --debug=true just for Node output

## Analytics

After audits are saved in the database you can analyze them locally;
please run `npm run serve` and open `localhost` in your favorite browser.

I've added two types of webpages:
- overview page with summary of summaries, per domain - from there you can click on a domain link,
- each domain has a large report page that starts with overall summary, a bit of historical results and latest audit details.
 
## Known issues

* sometimes cookie consent script does not detect the button although it is there when checking the page. Or sometimes we click on the button but cookie consent provider uses some techniques that does not persist cookie consent between page loads...
* sometimes your local environment can cause the loop audits to break. It can often be due to network or load issues. When testing it was quite stable but I've noticed that it is better to close other programs and leave it run uninterrupted... 

## To be defined

* a lot of opportunities with better code, UI, SaaS, hosting, multiple threads, statistics and data mining, forecasting, regression testing, additional integrations with non-open source and external APIs, etc.

## Feature and bug-fix requests

As mentioned - my capacity is very limited - I will try to fix eventual bugs if I stumble upon them and I am planning to use this tool often, but I can not make any promises. Pull requests are most welcome and feel free to use https://github.com/BogdanCerovac/aXeSiA/issues.
