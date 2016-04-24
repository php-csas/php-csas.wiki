# PHP-CSAS
[![Build Status](https://travis-ci.org/php-csas/php-csas.svg?branch=master)](https://travis-ci.org/php-csas/php-csas)

*One Goal*: Context-Sensitive Auto-Sanitization for PHP

### Overview of Extension
We are building off of the work done by previous leaders in this field, including inspiration from [this paper from Google and UC Berkeley](http://webblaze.cs.berkeley.edu/papers/csas-ccs11.pdf). Languages like Java ([Google Soy Templates](https://developers.google.com/closure/templates/docs/security#autoescaping)), C ([CTemplate](https://htmlpreview.github.io/?https://raw.githubusercontent.com/OlafvdSpek/ctemplate/master/doc/auto_escape.html)), Python ([Django](https://docs.djangoproject.com/en/dev/ref/templates/builtins/#autoescape)) and others have modules similar to PHP-CSAS for implementing auto-escaping for various template languages. Our goal is to bring the functionality of these languages into PHP. 

We developed this extension solely on *PHP 5.4.45* and *Ubuntu 14.04*. Mileage may vary for other versions and systems.

### Background of Project
This project is the senior thesis project for five students (@jaredmichaelsmith, @kylebshr, @josconno, @traviswork, and @davpcunn) at the University of Tennessee, Knoxville, sponsored by the Advanced Security Initiatives Group at Cisco Systems.

### Overview of Documentation

Here is a brief overview of each section. 

#### Using PHP-CSAS

[Getting Started](https://github.com/php-csas/php-csas/wiki/Getting-Started) - Installing, enabling and running PHP-CSAS.

[Testing](https://github.com/php-csas/php-csas/wiki/Testing) - Running tests, test results, contributing.

[Licensing](https://github.com/php-csas/php-csas/wiki/Licensing) - Licensing and third party licenses.

[Function Reference](https://github.com/php-csas/php-csas/wiki/Function-Reference)-Documentation for the php functions added by PHP-CSAS

#### Technical Details

[Semantics](https://github.com/php-csas/php-csas/wiki/Semantics) - How it works and why.

[Adding Sanitizers](https://github.com/php-csas/php-csas/wiki/Adding-Sanitizers) - Instructions on how to add your own additional sanitizers to PHP-CSAS.

[The HTML Parser](https://github.com/php-csas/php-csas/wiki/HTML-Parser) - Details on the HTML parser included in PHP-CSAS.

[Source Files](https://github.com/php-csas/php-csas/wiki/Source-Files) - What source files exist in this extension.