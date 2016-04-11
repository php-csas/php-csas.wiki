# Installing and Enabling PHP-CSAS

One of our long term goals is to be available via PECL. However, it's not difficult to install PHP-CSAS yourself following these instructions:

```bash
# Clone the repo
git clone https://github.com/php-csas/php-csas.git

# Build the source
cd ~/php-csas && sh ~/php-csas/build_extension.sh

# Enable PHP-CSAS
sudo /bin/sed -i "1828i extension=csas.so"  $PHPDIR/php-install-directory/lib/php.ini
sudo /bin/sed -i "1830i csas.enable = 1"  $PHPDIR/php-install-directory/lib/php.ini
```

# Running

Once PHP-CSAS is enabled, it will apply to all php interpreted on your machine. You can check that PHP-CSAS is installed and enabled using `phpinfo()`.