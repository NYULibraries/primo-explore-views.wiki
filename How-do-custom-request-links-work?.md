# Request Button Functionality

What buttons is it possible to show? What do they do?

## `Request`
Recall action defined by Primo
## `Request E-ZBorrow`
* Opens a link in a new window: `https://login.library.nyu.edu/ezborrow/nyu?query=ti={title}&au={author}`
* `title`: `pnx.adddata.btitle`
* `author`: f`pnx.addata.au`
## `Request ILL`
* Opens a link in a new window: `https://ill.library.nyu.edu/illiad/illiad.dll/OpenURL?{openurl}`
* `openurl`: `delivery.link` with `displayLabel`...
  * NYU institution view: `lln10`
  * NYUAD institution view: `lln11`
  * NYUSH institution view: `lln40` (note: this newer link is specified for better ILL form filling, versus the other links which are intended for GetIt)
  * CU institution view: `lln13`
## `Schedule a video loan`
Opens a new link to `https://nyu.qualtrics.com/jfe/form/SV_eKBzul896KmAWVL`
## `Login to see request options`
Triggers a login via Primo

# Showing Buttons Logic

Explanation of when buttons are hidden/shown

## `Request`
Whether or not a request button is shown is defined by two layers of implementation. Primo generally shows the button for records depending on whether a user is able to recall items, and whether those items are available or unavailable. However, additional frontend logic has been implemented to hide these buttons under certain circumstances.

1) If no user is logged in, all default request buttons are hidden.
2) If the user is an NYUSH patron, show the default `Request` buttons.
3) Otherwise, hide the default `Request` buttons for 'unavailable' holdings.
  * If a traditional, single-volume item, all the holdings corresponding to an item is considered unavailable if all other holdings within the currently displayed OvP library is also unavailable. If one or more are available, 
  * If a multi-volume item, then each volume is considered individually. The default `Request` button from Primo is shown.