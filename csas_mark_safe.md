csas_mark_safe - marks an string as safe

### Description

`bool csas_mark_safe(string $str[, string ...])`

Version of uncsas, safe for unmarked strings. Allocates memory for the marking if the string is unmarked.

### Parameters

`str`

The string that you want to mark as safe.

### Return value:
Returns true.
If it doesn't recieve a string it returns false.
### Examples