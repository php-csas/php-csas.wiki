url_start_sanitize - sanitizes url start attributes

###Description

`$string url_start_sanitize(string $string)`

purges any string that does not begin with one of the three accepted protocols:

* http:

* https:

* mailto:

###Parameters
string

string you want to sanitize

###Return value:
returns given string if it possesses an acceptable protocol.
otherwise it returns an empty string.
###Examples