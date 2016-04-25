csas - mark an external string as unsafe.

### Description

`bool csas(string $str[, string ...])`

Marks any given external string as unsafe for the CSAS handler.

### Parameters

`str`

The string that you want to mark as unsafe. Must be external.

### Return value:
On success, it will return true. 
If it reads an internal string it will print out an error and return false.
If csas is not enabled in the php.ini file, it will return true regardless.

### Examples