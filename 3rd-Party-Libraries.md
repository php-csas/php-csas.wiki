We used several third-party libraries in PHP-CSAS:

- Taint:
    - We built on top of this extension to make PHP-CSAS. Much of the code in `csas.c` is from Taint. We did not make attempts to refactor the existing code unless we had to.
    - License: PHP License, see [licensing page](https://github.com/php-csas/php-csas/wiki/Licensing) for more.
    - Links:
        - [Source Code](https://github.com/laruence/taint)
        - [Documentation](http://php.net/manual/en/book.taint.php)
- CTemplate:
    - We used the HTML Parser code from this library, which is from Google. We also based some of our sanitizers off of CTemplate's sanitization functions.
    - License: See [`htmlparser/LICENSE`](https://github.com/php-csas/php-csas/blob/master/htmlparser/LICENSE).
    - Links:
        - [Source Code](https://github.com/OlafvdSpek/ctemplate)
        - [Documentation](https://htmlpreview.github.io/?https://github.com/OlafvdSpek/ctemplate/blob/master/doc/index.html)