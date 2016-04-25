
### Quickstart

- You will write a new sanitizer function and add it to [`sanitizers/sanitizers.c`](https://github.com/php-csas/php-csas/blob/master/sanitizers/sanitizers.c).
- Consult the [documentation page](https://github.com/php-csas/php-csas/wiki/Sanitizers-Included) on the current sanitizers to see what needs to be done.

### Sanitizer Function Example API

```
char *new_sanitizer_function(char *s, int *len) {
    char *sanitized;

    /* sanitization logic here */
    
    /* Update the length based on the new sanitized string's length */
    *len = new_len; 
    return sanitized;
}
```

- Each sanitizer function takes a string and its length.
- Each sanitizer function returns a new sanitized string and the new length as an argument.