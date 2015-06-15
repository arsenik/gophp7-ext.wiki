# Summary

This extension  is an OPTIONAL runtime accelerator for [PHK](http://phk/tekwire.net) and [Automap](http://automap.tekwire.net). It does not bring any new features. It just improves performance.

PHK is a 'jar-like' package system for PHP and Automap is a map-based autoloader. Both PECL extensions were merged for performance reasons.

This extension has no configuration settings. Just compile, install, and activate (in your PHP configuration). Once active, it will be used automatically.

# Maintainer

François Laupretre &lt;[francois@php.net](mailto:francois@php.net)&gt;

# Tests

As this extension is just an accelerator, testing is done using phk and automap :

- Install the phk extension and activate it in php.ini.
- Download the [Automap software](https://github.com/flaupretre/automap/releases/latest). Uncompress/untar and run 'cd test && make test'.
- Download the [PHK software](https://github.com/flaupretre/phk/releases/latest). Uncompress/untar and run 'cd test && make test'.

# Migration to PHP 7

Work in progress.

