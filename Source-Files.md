## File Structure Overview:
- `config.m4` and `config.w32`: C config file for the CSAS extension.
- `csas.c`: C Source file for the extension.
- `php_csas.h`: C Header file for the extension.
- `sanitizers/sanitizers.c`: Sanitizers used by PHP-CSAS on unsafe input.
- `sanitizers/sanitizers.h`: C Header file for sanitizers.c.
- `htmlparser/`: Contains the HTML parsing code.
- `tests/`: Includes all of the tests written using [phpt](https://qa.php.net/write-test.php).