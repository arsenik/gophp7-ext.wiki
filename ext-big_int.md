# Summary
big_int library provides a set of functions for calculations with arbitrary length integers and bitsets.

Homepage: <http://valyala.narod.ru/big_int/> (gives error 503 as of this writing)  
Maintainer: Alexander Valyalkin <valyala@gmail.com>  
Tests: [Provisionally](#tests)   
Documentation: [Limited](#documentation)   
Works on PHP5: Yes   
Works on PHP7: Unknown  
Is Good on PHP7: Unknown   
Last Release Date: 2005-05-30  
Duplicates the functionality of BCMath and GMP, though the notes (from 2005) claim big_int is faster.

# To Do
- Tabling this for now, since this functionality is duplicated by BCMath and GMP.
- Contact current listed maintainer to gauge level of involvement and interest in moving forward.
- Port tests to phpt
- Check test code coverage   
- Add/update tests as appropriate   
- Check on PHP7

# Documentation
An API reference file is included in the /docs/ folder of the tarball.

Documentation is lacking:   
- Information on compiling the extension
- Information on using the extension

# Tests
The extension has a set of tests, though they aren't in .phpt format, and it's not immeditately clear what they are asserting as expected behavior.

# Notes
Latest open bug was filed 2009-07-09, patch submitted 2013-01-26.
The same functionality here is offered by BCMath and GMP, though the notes claim that big_int is faster.