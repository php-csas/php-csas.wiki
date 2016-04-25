- Write a new sanitizer function, add it to [`sanitizers/sanitizers.c`](https://github.com/php-csas/php-csas/blob/master/sanitizers/sanitizers.c)

## Sanitizer Function API

```
char *new_sanitizer_function(char *s, int slen) {
    char *sanitized;
    ...sanitization logic here...
    return sanitized;
}
```

- Each sanitizer function takes a string and its length.
- Each sanitizer function returns a new sanitized string and the new length as an argument.