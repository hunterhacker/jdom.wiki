The following are queries coming up as part of the JDOM2 migration.

To foster discussion, they have been broken down in to various sections. This page will be used as the basis for writing a migration document (or this page may just become the migration document...).

# Open Discussions.

Potential issues? Are these issues? What do you think?

* org.jdom2.transform.JDOMResult has: public final static String JDOM_FEATURE = "http://org.jdom2.transform.JDOMResult/feature";
* org.jdom2.transform.JDOMSource has: public final static String JDOM_FEATURE = "http://org.jdom2.transform.JDOMSource/feature";
* org.jdom2.xpath.XPath has:    private final static String  XPATH_CLASS_PROPERTY = "org.jdom2.xpath.class";

XPath API does not have a 'factory-type' interface. This makes it impossible to use two different XPath engines concurrently in the same JVM. The API needs to be re-visited.

The following issues have come up as part of the JUnit coverage expansion.

* Issue #13 - Convert all Exception types in the Collections-based structures (ContentList, FilterList, AttributeList) to throw Exceptions that match the Collections API specification. Specifically, JDOM throws IlegalAddException(Which is n IllegalArgumentException) for all illegal adds, but the List API specifies that for lists that have constraints on the data types, and whether they accept null values, that those lists should also throw ClassCastException and NullPointerException respectively. In order for the JUnit tests to be consistent with the 'baseline' (ArrayList), I have converted the code to throw the specifiec types, but this is up for discussion and could be reverted.

* Issue #18 - Filter interface should include and() or() and negate().

# Decided, but not implemented migraton issues


# Fully complete issues.
