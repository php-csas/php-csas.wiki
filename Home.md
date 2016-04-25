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

#### Quickstart

[Getting Started](https://github.com/php-csas/php-csas/wiki/Getting-Started)

[Testing](https://github.com/php-csas/php-csas/wiki/Testing)

[Compatibility](https://github.com/php-csas/php-csas/wiki/Compatibility)

[Licensing](https://github.com/php-csas/php-csas/wiki/Licensing)

#### Technical Details

[Function Reference and PHP API](https://github.com/php-csas/php-csas/wiki/Function-Reference)

[Semantics](https://github.com/php-csas/php-csas/wiki/Semantics)

[The HTML Parser](https://github.com/php-csas/php-csas/wiki/HTML-Parser)

#### Developing and Extending PHP-CSAS

[Source File Overview](https://github.com/php-csas/php-csas/wiki/Source-Files)

[Adding Sanitizers](https://github.com/php-csas/php-csas/wiki/Adding-Sanitizers)

#### Additional Details

[3rd Party Libraries Used in PHP-CSAS](https://github.com/php-csas/php-csas/wiki/3rd-Party-Libraries)