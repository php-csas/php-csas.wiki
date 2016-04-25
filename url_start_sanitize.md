url_start_sanitize - sanitizes url start attributes

### Description

`$string url_start_sanitize(string $string)`

purges any string that does not begin with one of the three accepted protocols:

* http:

* https:

* mailto:

### Parameters

`string`

string you want to sanitize

### Return value:

Returns given string if it possesses an acceptable protocol.
Otherwise it returns an empty string.

### Examples