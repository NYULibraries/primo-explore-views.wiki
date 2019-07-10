# Request buttons

(todo: add picture)

## `Request`
Aleph's vanilla request form.

(todo: screenshot)

If the patron is from NYU Shanghai, show the default `Request` buttons if it is appropriate for the record.
3) Otherwise, hide the default `Request` buttons for unavailable holdings.

When the patron clicks this button, Primo displays a form for requesting the record.

(todo: form screenshot)

## `Request E-ZBorrow`
Request the record via E-ZBorrow

(todo: screenshot)

If the patron is authorized with E-ZBorrow privileges, the holding is considered 'unavailable', and the holding is a physical book, then show.

When the patron clicks this button, the browser opens the E-ZBorrow interface in a new window.

## `Request ILL`
Request the record via ILL

(todo: screenshot)

If the E-ZBorrow criteria has already been fulfilled, do not show. Otherwise, if the patron is authorized with ILL privileges, and the holding is considered 'unavailable', then show.

When patron clicks this button, the browser opens the ILL interface with some pre-filled data in a new window.

## `Schedule a video loan`
Schedule a video loan through Avery Fisher Center

(todo: screenshot)

If the patron is eligible for AFC scheduling and the holding is from Bobst Avery Fisher Center, then show.

When the patron clicks this button, the browser opens `https://nyu.qualtrics.com/jfe/form/SV_eKBzul896KmAWVL` in a new window.

## `Login to see request options`
Triggers a login via Primo

(todo: screenshot)

If the patron is not logged in, show.

When the patron clicks the button, the patron is logged in to the Bobcat interface.

## Other messages

### `Request not available.`

There are no request options available to the patron.

### `Unable to retrieve request options`

There was an error in getting information about the patron to determine what kind of requests should be available.

### `Retrieving request options...`

Information about the patron is loading.