```
=====================================================================
PHP         : /home/rasmus/php-src/sapi/cli/php 
PHP_SAPI    : cli
PHP_VERSION : 7.0.0-dev
ZEND_VERSION: 3.0.0-dev
PHP_OS      : Linux - Linux debian 3.2.0-4-amd64 #1 SMP Debian 3.2.65-1+deb7u2 x86_64
INI actual  : /home/rasmus/php-src/tmp-php.ini
More .INIs  :  
CWD         : /home/rasmus/php-src
Extra dirs  : 
VALGRIND    : Not used
=====================================================================
Running selected tests.
PASS SimpleXML: var_dump() [ext/simplexml/tests/000.phpt] 
PASS SimpleXML: Simple document [ext/simplexml/tests/001.phpt] 
PASS SimpleXML: clone [ext/simplexml/tests/002.phpt] 
PASS SimpleXML: Entities [ext/simplexml/tests/003.phpt] 
PASS SimpleXML: CDATA [ext/simplexml/tests/004.phpt] 
PASS SimpleXML: Text data [ext/simplexml/tests/005.phpt] 
PASS SimpleXML: foreach [ext/simplexml/tests/006.phpt] 
PASS SimpleXML: Attributes [ext/simplexml/tests/007.phpt] 
PASS SimpleXML: XPath [ext/simplexml/tests/008.phpt] 
PASS SimpleXML: foreach [ext/simplexml/tests/009.phpt] 
PASS SimpleXML: foreach [ext/simplexml/tests/009b.phpt] 
PASS SimpleXML: Simple Inheritance [ext/simplexml/tests/010.phpt] 
PASS SimpleXML: echo/print [ext/simplexml/tests/011.phpt] 
PASS SimpleXML: Attribute creation [ext/simplexml/tests/012.phpt] 
PASS SimpleXML: Split text content [ext/simplexml/tests/013.phpt] 
PASS SimpleXML: adding/removing attributes (direct) [ext/simplexml/tests/014.phpt] 
PASS SimpleXML: adding/removing attributes (single) [ext/simplexml/tests/014a.phpt] 
PASS SimpleXML: adding/removing attributes (second) [ext/simplexml/tests/014b.phpt] 
PASS SimpleXML: accessing singular subnode as array [ext/simplexml/tests/015.phpt] 
PASS SimpleXML: modifying attributes of singular subnode [ext/simplexml/tests/016.phpt] 
PASS SimpleXML: concatenating attributes [ext/simplexml/tests/016a.phpt] 
PASS SimpleXML: iteration through subnodes [ext/simplexml/tests/017.phpt] 
PASS SimpleXML: iteration through subnodes and attributes [ext/simplexml/tests/018.phpt] 
PASS SimpleXML: foreach with children() [ext/simplexml/tests/019.phpt] 
PASS SimpleXML: Attribute compared to string [ext/simplexml/tests/020.phpt] 
PASS SimpleXML: Element check [ext/simplexml/tests/021.phpt] 
PASS SimpleXML: Attributes inside foreach [ext/simplexml/tests/022.phpt] 
PASS SimpleXML: Attributes with entities [ext/simplexml/tests/023.phpt] 
PASS SimpleXML: XPath and attributes [ext/simplexml/tests/024.phpt] 
PASS SimpleXML: getting namespaces [ext/simplexml/tests/025.phpt] 
PASS SimpleXML: getName() [ext/simplexml/tests/026.phpt] 
PASS SimpleXML: Adding an elements [ext/simplexml/tests/027.phpt] 
PASS SimpleXML: Adding an elements without text [ext/simplexml/tests/028.phpt] 
PASS SimpleXML: foreach and count [ext/simplexml/tests/029.phpt] 
PASS SimpleXML: isset and unset by offset [ext/simplexml/tests/030.phpt] 
PASS SimpleXML: addChild and addAttribute [ext/simplexml/tests/031.phpt] 
PASS SimpleXML: comparing instances [ext/simplexml/tests/032.phpt] 
PASS SimpleXML: casting instances [ext/simplexml/tests/033.phpt] 
PASS SimpleXML: cast to array [ext/simplexml/tests/034.phpt] 
PASS SimpleXML: __toString [ext/simplexml/tests/035.phpt] 
PASS SimpleXML: overriden count() method [ext/simplexml/tests/036.phpt] 
PASS SimpleXMLElement->addAttribute() [ext/simplexml/tests/SimpleXMLElement_addAttribute_basic.phpt] 
PASS SimpleXMLElement: Test to ensure that the required attribute name correctly is giving a warning [ext/simplexml/tests/SimpleXMLElement_addAttribute_required_attribute_name.phpt] 
PASS Testing getDocNamespaces() with invalid XML [ext/simplexml/tests/SimpleXMLElement_getDocNamespaces.phpt] 
SKIP Testing xpath() with invalid XML [ext/simplexml/tests/SimpleXMLElement_xpath.phpt] reason: - 32-bit only
PASS Bug #24392 (empty namespaces causing confusion) [ext/simplexml/tests/bug24392.phpt] 
PASS Bug #26976 (Can not access array elements using array indices) [ext/simplexml/tests/bug26976.phpt] 
PASS Bug #27010 (segfault and node text not displayed when returned from children()) [ext/simplexml/tests/bug27010.phpt] 
PASS Bug #35785 (SimpleXML memory read error) [ext/simplexml/tests/bug35785.phpt] 
PASS Bug #36611 (assignment to SimpleXML object attribute changes argument type to string) [ext/simplexml/tests/bug36611.phpt] 
PASS Bug #37076 (SimpleXML ignores .=) [ext/simplexml/tests/bug37076.phpt] 
PASS Bug #37076 (SimpleXML ignores .=) (appending to unnamed attribute) [ext/simplexml/tests/bug37076_1.phpt] 
PASS Bug #39760 (autocreating element doesn't assign value to first node) [ext/simplexml/tests/bug37386.phpt] 
PASS Bug #37565 (Using reflection::export with simplexml causing a crash) [ext/simplexml/tests/bug37565.phpt] 
PASS Bug #38347 (Segmentation fault when using foreach with an unknown/empty SimpleXMLElement) [ext/simplexml/tests/bug38347.phpt] 
PASS Bug #38354 (Unwanted reformatting of XML when using AsXML) [ext/simplexml/tests/bug38354.phpt] 
PASS Bug #38406 (crash when assigning objects to SimpleXML attributes) [ext/simplexml/tests/bug38406.phpt] 
PASS Bug #38424 (Different attribute assignment if new or exists) [ext/simplexml/tests/bug38424.phpt] 
PASS Bug #39662 (Segfault when calling asXML() of a cloned SimpleXMLElement) [ext/simplexml/tests/bug39662.phpt] 
PASS Bug #39760 (cloning fails on nested SimpleXML-Object) [ext/simplexml/tests/bug39760.phpt] 
PASS Bug #40451 (addAttribute() may crash when used with non-existent child node) [ext/simplexml/tests/bug40451.phpt] 
PASS Bug #41175 (addAttribute() fails to add an attribute with an empty value) [ext/simplexml/tests/bug41175.phpt] 
PASS Bug #41582 (SimpleXML crashes when accessing newly created element) [ext/simplexml/tests/bug41582.phpt] 
PASS Bug #41861 (getNamespaces() returns the namespaces of a node's siblings) [ext/simplexml/tests/bug41861.phpt] 
PASS Bug #41867 (getName is broken) [ext/simplexml/tests/bug41867.phpt] 
PASS Bug #41947 (addChild incorrectly registers empty strings as namespaces) [ext/simplexml/tests/bug41947.phpt] 
PASS Bug #42259 (SimpleXMLIterator loses ancestry) [ext/simplexml/tests/bug42259.phpt] 
PASS Bug #42369 (Implicit conversion to string leaks memory) [ext/simplexml/tests/bug42369.phpt] 
PASS Bug #43221 (SimpleXML adding default namespace in addAttribute) [ext/simplexml/tests/bug43221.phpt] 
PASS Bug #44478 (Inconsistent behaviour when assigning new nodes) [ext/simplexml/tests/bug44478.phpt] 
PASS Bug #45553 (Using XPath to return values for attributes with a namespace does not work) [ext/simplexml/tests/bug45553.phpt] 
PASS Bug #46003 (isset on nonexisting nodes return unexpected results) [ext/simplexml/tests/bug46003.phpt] 
PASS Bug #46047 (SimpleXML converts empty nodes into object with nested array) [ext/simplexml/tests/bug46047.phpt] 
PASS Bug #46048 (SimpleXML top-level @attributes not part of iterator) [ext/simplexml/tests/bug46048.phpt] 
PASS Bug #48601 (xpath() returns FALSE for legitimate query) [ext/simplexml/tests/bug48601.phpt] 
PASS Bug #51615 (PHP crash with wrong HTML in SimpleXML) [ext/simplexml/tests/bug51615.phpt] 
PASS Bug #62328 (implementing __toString and a cast to string fails) [ext/simplexml/tests/bug62328.phpt] 
PASS Bug #66084 simplexml_load_string() mangles empty node name, var_dump variant [ext/simplexml/tests/bug66084_0.phpt] 
PASS Bug #66084 simplexml_load_string() mangles empty node name, json variant [ext/simplexml/tests/bug66084_1.phpt] 
PASS Bug #55218 getDocNamespaces from current element and not root [ext/simplexml/tests/feature55218.phpt] 
PASS SimpleXML [profile]: Accessing a simple node [ext/simplexml/tests/profile01.phpt] 
PASS SimpleXML [profile]: Accessing an array of subnodes [ext/simplexml/tests/profile02.phpt] 
PASS SimpleXML [profile]: Accessing an attribute [ext/simplexml/tests/profile03.phpt] 
PASS SimpleXML [profile]: Accessing a namespaced element [ext/simplexml/tests/profile04.phpt] 
PASS SimpleXML [profile]: Accessing an aliased namespaced element [ext/simplexml/tests/profile05.phpt] 
PASS SimpleXML [profile]: Accessing a namespaced attribute [ext/simplexml/tests/profile06.phpt] 
PASS SimpleXML [profile]: Accessing an aliased namespaced attribute [ext/simplexml/tests/profile07.phpt] 
PASS SimpleXML [profile]: Accessing a namespaced attribute without a namespace [ext/simplexml/tests/profile08.phpt] 
PASS SimpleXML [profile]: Accessing a namespaced element without a namespace [ext/simplexml/tests/profile09.phpt] 
PASS SimpleXML [profile]: Accessing two attributes with the same name, but different namespaces [ext/simplexml/tests/profile10.phpt] 
PASS SimpleXML [profile]: Accessing two elements with the same name, but different namespaces [ext/simplexml/tests/profile11.phpt] 
PASS SimpleXML [profile]: Accessing namespaced root and non namespaced children [ext/simplexml/tests/profile12.phpt] 
PASS SimpleXML [profile]: Accessing by namespace prefix [ext/simplexml/tests/profile13.phpt] 
PASS SimpleXML [interop]: simplexml_import_dom [ext/simplexml/tests/simplexml_import_dom.phpt] 
PASS simplexml_load_file() [ext/simplexml/tests/simplexml_load_file.phpt] 
PASS SPL: SimpleXMLIterator [ext/simplexml/tests/sxe_001.phpt] 
PASS SPL: SimpleXMLIterator and recursion [ext/simplexml/tests/sxe_002.phpt] 
PASS SPL: SimpleXMLIterator and getChildren() [ext/simplexml/tests/sxe_003.phpt] 
PASS SPL: SimpleXMLIterator and overridden iterator methods() [ext/simplexml/tests/sxe_004.phpt] 
PASS SPL: SimpleXMLIterator and overriden count() [ext/simplexml/tests/sxe_005.phpt] 
=====================================================================
Number of tests :  100                99
Tests skipped   :    1 (  1.0%) --------
Tests warned    :    0 (  0.0%) (  0.0%)
Tests failed    :    0 (  0.0%) (  0.0%)
Expected fail   :    0 (  0.0%) (  0.0%)
Tests passed    :   99 ( 99.0%) (100.0%)
---------------------------------------------------------------------
Time taken      :    3 seconds
=====================================================================
```