# Request Buttons

What are the buttons? What do they do? What data drives their links?

## `Request`
Recall action defined by Primo
## `Request E-ZBorrow`
* Opens a link in a new window: `https://login.library.nyu.edu/ezborrow/nyu?query=ti={title}&au={author}`
* `title`: `pnx.adddata.btitle`
* `author`: `pnx.addata.au`
* When title and/or author or absent, the query string handles this accordingly.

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

## Unavailable definition
  * A holding is considered unavailable when any of the following patterns in `itemFields` are matched:  
    ```js
    /Requested/g  // 'Requested' appears anywhere in the string
    /\d{2}\/\d{2}\/\d{2}/g, // dd/dd/dd appears anywhere in the string
    'Requested'
    'Billed as Lost'
    'Claimed Returned'
    'In Processing'
    'In Transit'
    'On Hold'
    'Request ILL'
    'On Order'
    ```
  * For a traditional, single-volume item, the availability is considered collectively within the currently viewed library in OvP. All the holdings corresponding to an item are considered unavailable if each other holdings within the currently displayed OvP library is also unavailable.
  * For a multi-volume item, then each volume/holding is considered individually.

## `Request`
Whether or not a request button is shown is defined by two layers of implementation. Primo generally shows the button for records depending on whether a patron is able to recall items, and whether those items are available or unavailable. However, additional frontend logic has been implemented to hide these buttons under certain circumstances.

1) If no patron is logged in, all default request buttons are hidden.
2) Otherwise, if the patron is an NYUSH patron, show the default `Request` buttons.
    * NYUSH patron statuses: `"20", "21", "22", "23"`
3) Otherwise, hide the default `Request` buttons for 'unavailable' holdings.

## `Request E-ZBorrow`

1) If the patron is not logged in, do not show.
2) Otherwise, if an authorized E-ZBorrow patron and the holding is considered 'unavailable' and the holding is considered a physical book, then show.
    * Authorized statuses:
      ```
      "50", "51", "52", "53", "54", "55", "56", "57", "58", "60", "61", "62", "63", "65", "66", "80", "81", "82", "30", "31", "32", "33", "34", "35", "36", "37", "38", "39", "40", "41
      ```
    * A holding is considered a physical book if `pnx.addata.ristype` is `BOOK` or `BOOKS`

## `Request ILL`

1) If the patron is not logged in, do not show.
2) Otherwise, if the E-ZBorrow criteria has already been fulfilled, do not show.
3) Otherwise, if an authorized ILL patron and the holding is considered 'unavailable', then show.
    * Authorized statuses:
      ```
      "20", "21", "22", "23", "30", "31", "32", "34", "35", "37", "50", "51", "52", "53", "54", "55", "56", "57", "58", "60", "61", "62", "63", "65", "66", "80", "81", "82", "89"
      ```

## `Schedule a video loan`

1) If the patron is not logged in, do not show.
2) Otherwise, if the patron is eligible for AFC scheduling AND the item is held in Bobst Avery Fisher Center (`BAFC`), then show.
    * Authorized statuses:
      ```
      "03", "05", "10", "12", "20", "21", "30", "32", "50", "52", "53", "54", "61", "62", "70", "80", "89", "90"
      ```
## `Login to see request options`

If the patron is not logged in, show.


## Other messages

### `Request not available.`

If no buttons are shown, then the text from the Primo backend corresponding to `item.request.blocked` is shown.

### `Unable to retrieve request options`

If fetching the patron's data fails (most likely due to a PDS issue), this message is shown

### `Retrieving request options...`

While the patron's data is loading, this message is shown. This will likely occur so fast that the message will not be visible to the web user. If this is visible for an extended period of time, this is a potential sign of PDS performance issues.