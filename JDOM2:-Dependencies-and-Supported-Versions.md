JDOM depends on a number of third-party libraries and executables. This page documents these dependencies, and any support issues with these libraries.

# Java Version

JDOM2 requires Java6 or later to have its full functionality available. JDOM2 will run on Java5 with some limitations, and some known issues. See [the JDOM2/Java5 page](./JDOM2:-Using-Java5) for details. JDOM2 will not run at all on Java 1.4 o older.

JDOM2 is tested fully with Java6 and Java7. All tests are expected to pass on these platforms (except 3 tests failing because of a Jaxen issue). JDOM2 is tested in a limited way on Java5 with a few documented test failures.

# Jaxen Version

JDOM2 uses [Jaxen 1.1.3](http://jaxen.codehaus.org/releases.html). It has not been tested with any other versions. There is a known problem in Jaxen [JAXEN-215](http://jira.codehaus.org/browse/JAXEN-215) that affects JDOM when retrieving Attribute or Namespace nodes from an XPath expression, where the order of these valuesa re not the same as the way they are returned from the native JDOM methods.

# Xerces Version

JDOM2 cannot pass all of it's tests with the Xerces parser embedded in Java6 or Java7. It needs the external third-party [Xerces jar](http://xerces.apache.org/mirrors.cgi#binary). JDOM2 is currently using version 2.11.0, and includes them in the JDOM2 distribution.

Read the documentation for Xerces, but in short if you want to download your own copy, you download a zip file, you extract it, and then you put the xercesImpl.jar and the xml-apis.jar files from that zip in your classpath.

JDOM2 snapshots (and probably the final JDOM2 packages) are shipped with these two Jars in the 'lib' folder so you do not need to download them from elsewhere. These jars are also referenced as dependencies in any Maven files, so they should automatically be pulled in if you use maven.

The base Java6 and Java7 versions of the parsers successfully process almost all of the JDOM2 test harness. The following are the basic issues with the embedded Java parsers (the failing tests):

* You cannot completely suppress the expansion of external entitites from DTD's (SAXBuilder.setExpandEntities(false) does not work as expected);
* DOM parsing using XML Schema validation of XML Documents with XML Schemas that use xmllink references appears to be broken, and the linked XSD documents are ignored.

# Ant Version

JDOM2 is managed with [Ant 1.8.2](http://ant.apache.org/). Ant uses some features of Ant 1.8.2 which are not present in previous versions (specifically the junit 'batchtest/sort' mechanism). There may be other issues with previous versions of ant. Newer versions of Ant should work fine too.

# JUnit Version

JDOM2 has a comprehensive test suite in [JUnit](https://github.com/KentBeck/junit/downloads). All tests have been built and run with JUnit 4.8.2. There are newer versions available which should also work...

# Cobertura

JDOM2 uses [Cobertura](http://ecobertura.johoop.de/) 1.9.4.1 to report on the [code coverage](http://hunterhacker.github.com/jdom/jdom2/coverage/index.html) of the Unit tests.