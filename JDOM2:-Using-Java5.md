Please see the [JDOM2 Supported Versions page](./JDOM2:-Dependencies-and-Supported-Versions) for a statement about Java supported versions.

JDOM2 does not fully support Java5 out-of-the-box. JDOM2 uses some Java6 features that have to be added in to Java 5 to make them work. Additionally, even when the code runs on Java5, there are a few Java5 issues which may affect your program. This page documents how to set up JDOM2 in a Java5 envionment, what limitations you may run in to, and how you may be able to work around those limitations.

Note that bugs encountered in JDOM2 when running under Java5 are likely to be set with a very low priority unless they can be reproduced in Java6 or later.

# Xerces

Java5 internally contains an Xerces parser, but it is buggy, old, and slow. It is recommended that you include the latest Xerces parser independantly on your classpath. The version JDOM2 is tested with is Xerces 2.11