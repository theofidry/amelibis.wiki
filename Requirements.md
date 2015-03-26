# Users

## Roles

* `admin`
* `user`
* `anonymous`

# Features

Actions without mention of permission or access rights are available for all users regardless of their roles.

## Front page

* goal of the project
* use case
* register
* install
* report issue

## List view

View in which the user can view all LPP items. Available actions:
* Search an LPP item by code
* Search an LPP item by classification
* Add new LPP item [admin]

## Detail view

View in which the user can view the LPP item and its history.
* Edit data (histo included) [admin]
* Add new LPP item [admin]

## User

* user profile (view + edit)
* have to confirm email
* have API key and regenerate one
* view API usage

## Admin

* users management
* view API usages
* check AMELI sources
  * automatized: notify admins on change
  * manual
* view AMELI diff per source file
  * compare the current version of AMELI sources with the new one and show a view of diff. For each can have a detail popup/view to see the current with the new. The comparison must be done between AMELI raw sources to avoid to have to handle typo differences...

# API

* available to end user (explorer)

# Database

## Entities

### LPPItem

* `type` (`boolean`, default to `false`): if `true` is codified, otherwise is not.
* `code` (`string`, `ID`): (`CODE_TIPS`) AMELI code, a number of seven digits if is codified, otherwise may be anything.
* `classification` (`text`, `nullable`): (`NOM_COURT`) short classification of the LPP item.
* Other properties cf AMELI doc.


## HistoryElem (with prices)

* `price` (`float`): price in euros.
* `dateBegin` (`datetime` - y/m/d): date at which the history element validity starts.
* `dateEnd` (`datetime` - y/m/d): date at which the history element validity ends.
* Other properties cf AMELI doc.

# Relations

* `LPPItem` has `0:n` `HistoryElem`
* `HistoryElem` has `1` `LPPItem`