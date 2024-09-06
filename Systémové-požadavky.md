# Koncepce
- doplněk je koncipován jako cross-browser extension, tedy "jeden" kód na všechny prohlížeče

# Prohlížeče
## Google Chrome
- přítomnost `background.scripts` a `background.page` v manifestu omezuje prohlížeč na **minimální verzi [Chrome 121](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background#browser_support:~:text=before%20Chrome%20121%2C%20Chrome%20refuses%20to%20load%20a%20Manifest%20V3%20extension%20with%20background.scripts%20or%20background.page%20present.%20From%20Chrome%20121%2C%20their%20presence%20in%20a%20Manifest%20V3%20extension%20is%20ignored.)**
- testováno na Google Chrome 124.0.6367.78

## Firefox
- přítomnost `background.scripts` a `background.page` v manifestu omezuje prohlížeč na **minimální verzi [Firefox 121](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/background#browser_support:~:text=Before%20Firefox%20120%2C%20Firefox%20did%20not%20start%20the%20background%20page%20if%20service_worker%20was%20present%20(see%20Firefox%20bug%201860304).%20From%20Firefox%20121%2C%20the%20background%20page%20starts%20as%20expected%2C%20regardless%20of%20the%20presence%20of%20service_worker.)**
- testováno na Firefox 124.0.1
- Ve Správci doplňků (_about:addons_) v sekci "Oprávnění" je nutné povolit "Přistupovat k vašim datům pro všechny webové stránky"

## Safari 
- netestováno

## Edge
- netestováno

## Opera
- netestováno
