PHP-CSAS includes sanitization functions for the following contexts, though more can be added (see [this page](https://github.com/php-csas/php-csas/wiki/Adding-Sanitizers) on adding sanitizers):

- HTML PCDATA
- HTML QUOTED
- HTML UNQUOTED
- JS STRING
- URL START
- URL GENERAL
- URL QUERY

See [`sanitizers/sanitizers.c`](https://github.com/php-csas/php-csas/blob/master/sanitizers/sanitizers.c) for the implementations of these functions.