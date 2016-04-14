# PHP-CSAS
[![Build Status](https://travis-ci.org/php-csas/php-csas.svg?branch=master)](https://travis-ci.org/php-csas/php-csas)

- *One Goal*: Context-Sensitive Auto-Sanitization for PHP

## Overview
- We are building off of the work done by previous leaders in this field, including inspiration from a [paper from Google and UC Berkeley](http://webblaze.cs.berkeley.edu/papers/csas-ccs11.pdf). Languages like Java ([Google Soy Templates](https://developers.google.com/closure/templates/docs/security#autoescaping)), C ([CTemplate](https://htmlpreview.github.io/?https://raw.githubusercontent.com/OlafvdSpek/ctemplate/master/doc/auto_escape.html)), and Python ([Django](https://docs.djangoproject.com/en/dev/ref/templates/builtins/#autoescape)) and others have modules similar to PHP-CSAS for implementing auto-escaping for various template languages. Our goal is to bring the functionality of these languages into PHP. 

### Overview of Documentation

Here is a brief overview of each section. 

#### Using PHP-CSAS

- **Getting Started**: Installing, enabling and running PHP-CSAS.
- **Testing**: Running tests, test results, contributing.
- **Licensing**: Licensing and third party licenses.

#### Technical Details

- **File Structure**: What source files exist in this extension.
- **Semantics**: How it works and why.
- **Adding Sanitizers**: Instructions on how to add your own additional sanitizers to PHP-CSAS.
- **The HTML Parser**: Details on the HTML parser included in PHP-CSAS.
