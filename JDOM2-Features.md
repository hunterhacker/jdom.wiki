# JDOM2 Features

Apart from the details described below, it is important not to forget that JDOM2 is delivered with a completely different package name: - all JDOM2 classes are now in the `org.jdom2.*` package hierarchy.

This change is guaranteed to break all compatibility with JDOM1. The decision was made to do it this way so that:

1. changes to the API are possible
1. JDOM users will need to re-visit their code to change the import statements (at least) and at that time they can take advantage of other JDOM2 features
1. it is possible to simultaneously run both JDOM and JDOM2 in the same Java VM if necessary.

In addition to this obvious change, there are a lot of other changes.


# Generics

'Generics' has been applied to all levels of JDOM, in too many places to list them all, but of significance are:

* Element (and where applicable, Document) Content, Namespace and Attribute collection manipulation
* XPath expressions
* XSL Transform interfaces

Some of the major changes are described in more depth.


## Generic Collections

All Collection-based values now have the correct generic typing, and, where it is not possible to guarantee a generic type through the JDOM API, the Filter class can be used to 'coerce' the data in to the correct type. In other words, the Filter class not only applies a Generic typing to the data, but it (silently) filters out any content that does not conform to the Filter's specification.

This makes the following types of code structures possible (using CDATA as an example):

```java
List<CDATA> childcdata = rootelement.getContent(Filters.cdata());
```

Or, put a different way, it also makes nicely typed loops possible:

```java
for (CDATA cdata : rootelement.getContent(Filters.cdata()) {
  ...
}
```


## Co-Variant Return types

JDOM has always allowed the 'chaining' of JDOM method calls (where possible). For example:

```java
    Element root = new Element("root").setAttribute("att","val").addContent(new Text("string"));
```

This functionality has been expanded where possible to other areas, using a common underlying API, but returning appropriate data types.

For example, JDOM has always had the `public Content detach();` method on the Content types. Now in JDOM2 the actual Content's type is returned (which allows chaining of methods, and reduces the requirement for casting values):

```java
    Element p = new Element("parent");
    Element c = new Element("child");
    p.addContent(c);
    c.detach().setAttribute("att", "val");
```

Methods impacted by this type of change are:

* detach()
* setParent()
* clone()
* CDATA.setText() now returns CDATA (not Text).



# Content Namespaces and Namespaces-in-Scope

Namespaces create a fair amount of confusion, and a number of different mechanisms existed in the code to locate and process Namespace data. These numerous internal mechanisms were not available to JDOM users, resulting in the users having to implement similar functionality in their code. These disparate mechanisms can now be replaced by just two 'standard' mechanisms:

* Content class now has three new methods `List<Namespace> getNamespacesInScope()`, `List<Namespace> getNamespacesInherited()`, and `List<Namespace> getNamespacesIntroduced()`. These detail those Namespaces which are in scope for the Content, which of the in-scope Namespaces are inherited from the Parent scope, and which are introduced by the content. These three methods are 'dynamic', calculating the values as the method is called. This means that it can be slow to call this method often.
* New class NamespaceStack (which is a java.util.Iterable instance) has been introduced which allows for the JDOM content to be processed in a batch. This is more efficient than the getNamespacesInScope() method calls, but it needs to be maintained as the document is traversed. There are two methods used for maintaining the namespaceStack - push(Element) and pop(). The actual namespaces in scope can then be queried using the iterator() method, as well as the addedForward() and addedReverse() methods.

In addition to centralizing the Namespace handling of JDOM content, JDOM now has a reliable and consistent mechanism for ordering Namespace values. Namespaces are always accessed from the perspective of some Content, for example, an Element. In this case (Element), the order of the Namespaces in scope will be: first the Element's Namespace, followed by the remaining Namespaces in alphabetical order by prefix.

All JDOM processes that expose Namespaces will use the above system, thus, all iterators, lists, and XML output will output the XMLNamespaces in that order.

When outputting JDOM in some other format, the Namespace declarations will always be output before any Attributes for the Element.

It is worth noting that in JDOM 1.x that Namespaces are not centrally coordinated, so to identify the Namespaces in scope on an Element you would have to inspect 5 places:

1. the Element's Namespace
1. each of the Element's Attributes
1. Any additional namespaces declared explicitly for the Element
1. any Namespace set on the Element's parent, but not redeclared by something on this Element
1. any of the default namespaces ( the default and xml namspaces).

The getNamespacesInScope() method does exactly the above, so it requires a scan of the Element and it's ancestry. Do not use it in 'tight' loops or performance critical code. Use the NamespaceStack implementation instead.

The getNamespacesIntroduced() method returns a subset of the getNamespacesInScope() method. The subset contains only those namespaces which are on this content, but are not on the content's parent. The order of the Namespaces is the same as they would appear in the getNamespacesInScope().

The getNamespacesInherited() method returns a subset of the getNamespacesInScope() method too. This subset contains only those Namespaces in scope on this Element, but also in scope on the Element's parent. The order of the Namespaces is the same as they would appear in the getNamespacesInScope().

The getNamespacesInherited() and getNamespacesIntroduced() are mutually exclusive, and the union of them will always be the full getNamespacesInScope() set.

Special notes about this functionality are:

* Not all JDOM content has an Element parent, either becuase it is a document-level Content, or because it is detached. These instances are assumed to have a 'virtual' ancestry for Namespace purposes, and this virtual ancestor has the in-scope set of Namespaces consisting of the XML namespace xmlns:xml="http://www.w3.org/XML/1998/namespace" and the NO_NAMESPACE Namspace (URI is "", and prefix is "").
* For all non-Element and non-Attribute content (Comment, Text, CDATA, Processing, EntityRef, DocType) the in-scope Namespaces will be the same as the content's Parent Element (or the 'virtual' set if the content does not have a parent Element). The getNamespacesIntroduced() list will always be empty. The order for these content types will be the same as the order in the parent Element even though these content types do not have a Namespace concept.
* Attributes have always been a special case for Namespaces. Non-prefixed Attributes are always in the NO_NAMESPACE namespace (even if the Attribute's parent Element has re-bound the 'default' (no-prefix) namespace to some other URI). Thus, it is possible for the Namespace set for an Attribute to be different from the Attribute's parent Element (because the Attribute can potentially re-bind the "" prefix to the "" URI). It also follows that the order of the in-scope Namespaces will always be the Attribute's Namespace, followed by other in-scope Namespaces in prefix order. The getNamspacesIntroduced() set will always be empty **unless** the Attribute re-binds the "" prefix to the "" URI.


# Collections and Iterators

All JDOM class instances that have core Java API interfaces (List, Iterator, ListIterator, etc.) now behave in the exact same way as those core API implementations. JDOM classes throw NullPointerException, ConcurrentModificationsException, ClassCastException, NoSuchElementException, IllegalStateException, etc. in the same circumstances that the core API implementations would. This provides a measure of consistency and predictability.

The core JDOM Lists and Iterators have been streamlined and profiled to make them more efficient. Navigating JDOM is more efficient. One significant change in this regard is that the Filtered Content Lists in Element and Document now have a lazy-initialization process. Specifically, in JDOM 1.x, all Filtered Lists and Iterators would immediately scan and index the underlying List. In JDOM2 this process is done only as-needed.

In addition, all the Iterator modification methods are now fully supported. You can use the remove() method on simple Iterators, and the add(), remove(), set() methods on ListIterator instances. This includes the now more efficient DescendantIterator that is available using the `getDescendants()` or `getDescendants(Filter)` on Element or Document.

Obviously this excludes some collections which are read-only, like the results of XPath expressions, and the getNamespacesInScope() collections. Those Collections and Interators will throw UnsupportedOperationException if attempts are made to modify them.

There is one significant deviation from JDOM 1.x with respect to some Collections. The Element and Document Content has been stored in a List in JDOM, and this list has always thrown a ConcurrentModificationException if a particular Content item in the List has been 'swapped' with a List.set() call (or the set() call of some other Iterator). This does not conform to the java.util.* general implementations of List because set() is not considered to be a 'structural modification' to the list (it does not change the List's size). JDOM2 replicates the behaviour of other List implementations, and the set() method call on the List of Content no longer triggers a ConcurrentModificationException in active Iterators.

# XPath

The XPath library has been substantially revamped behind-the-scenes. The API is currently unchanged, though it will be changing in the near future to make the factory-type methods work correctly.

The new implementation of XPath still uses (by default) Jaxen in the back-end, but it no longer uses the 'interface layer' embedded in the Jaxen library, but implements a replacement interface layer in JDOM. The new interface layer allows for the build process to be simpler (removes the circular compile dependency). Additionally, the current JDOM layer in JAXEN only supports `org.jdom.*` classes, not `org.jdom2.*`.

Of significance in this update is that you can use any JDOM content as the context for an XPath expression, not just Element and Document content. Also, the improved performance of the Iterators in JDOM has a very direct impact on XPath performance, so XPath expressions are now much faster.


# Extended Filter Interface

Filter instances keep their `match()` method, but are now extended to have the `filter(Object)` method which returns the input value in the same generic type as the Filter.

Further, the Filter interface has been expanded with the negate(), and(Filter) and or(Filter) and refine(Filter) methods which now formalize much of what the AbstractFilter class did.

These changes will impact anyone who has custom implementations of the Filter interface, but this should be mitigated if they extended the AbstractFilter class rather than a full Filter interface implementation.

This extension grew out of the complex requirements for XPath result management. XPath expressions can return all sorts of non-JDOM data, including String, Boolean, and Double. Handling such diverse data in a Generics friendly way is a challenge, but this Filter extension will allow the XPath results to be almost seamlessly integrated... but that has not yet arrived.

The infrastructure that Filter provides though is already available, and it provides a cure pillar for the Generics support.

In addition to the Filter interface changes, there is also now a factory class called _Filters_ (note the plural) which provides convenient ways to access Filter instances easily. Some of Filter instances are re-entrant and thread-safe, and the Filters factory will re-use these Filter instances where appropriate.


# All Content has Content.CType

A lot of JDOM processing relies on scanning sets of JDOMContent for certain types of data. This has traditionally been done using the `instanceof` operator. JDOM2 introduces the Content.CType enum which allows the type-checking to be done using the Enumeration process rather than instanceof. Additionally, this makes it possible to process Collections of content using a `switch` statement:

```java
  for (Content c : element.getContent()) {
     switch (c.getCType()) {
         case Element :
               ... // do something with Element content
               break;
         .....
     }
  }
```

# Attribute Types Enumeration.

Attributes have an Attribute Type. In JDOM 1.x the type was expressed using an int constant and lookup tables to convert the constant to a name.

JDOM2 has replaced this system with an AttributeType enumeration.

The way it has been done makes it possible in many cases to do a simple re-compile for JDOM2, but, in some cases you will need to change your variables from int to AttributeType (if you have code that is saving the type somewhere). If you are just referencing existing constants then it should all just work.


# SAX Parsing

The SAX parsing process has been significantly revamped with the internals being reworked with 4 objectives:

1. Fix a memory-reference that was not being released when it should be (issue #52)
1. Improve the performance of parser reuse
1. Simplify the process of specifying SAX XMLReaders
1. Simplofy and rationalixe the processes reqired for extending SAXBuilder and SAXHandler.

Some methods on SAXBuilder have been renamed to make the API more consistent (with the old names being deprecated, not removed). A whole new package has been created (org.jdom2.input.sax) to contain the classes now available to support the SAX parsing process.

THe process for describing and acquiring the XMLReaders needed for SAX processing has been simplified to the extent that it should be possible to parse your document in almost any manner without having to set a SAX property or feature. JDOM should have a mechanism available that makes it possible to not have to worry about the parser settings ever again. Well, that's the goal.

See the JavaDoc documentation on SAXBuilder as well as the comprehensive package documentation on the org.jdom2.input.sax package (for example, look here: http://hunterhacker.github.com/jdom/jdom2/apidocs/org/jdom2/input/sax/package-summary.html )

# StAX XML Library

The StAX library has been available since almost 2003, and in 2006 it was formally introduced in to the Java6 release. The library is independently available for Java5 though.

JDOM2 introduces input and output handlers for the StAX API, allowing JDOM documents to be built from StAX XMLStreamReader and XMLEventReader instances, and allowing JDOM to be directly output to StAX XMLStreamWriter and XMLEventWriter instances.

In the 'spirit' of StAX, JDOM allows for the streams to be processed in 'fragments', in such a way that you can parse JDOM fragments from the StAX readers whatever their source, and JDOM can be written in fragments to StAX writers.

# Attribute is now Content (but Document is not?)

This is a debatable change still.

The Attribute class does not extend Content in JDOM 1.x. The DOM and XPath libraries each treat Attributes as 'just another Node', and Attributes have a common inheritance ancestry with other XML nodes like Text, and Comment.

Since Attribute needs to follow the same parent/child relationship as other content it is useful to simply have common ancestry to deal with these relationships (and with Namespace handling).

For these reasons Attribute now extends Content. This change should be transparent to most people, but, it makes it possible to do things like simply adding Attribute instances with other Content, or in the same way as other content.

Specifically, calling `myelement.addContent(new Attribute("att", "val"));` is functionally equivalent to `myelement.setAttribute(new Attribute("att", "val"));`. Attribute instances added using Element.addContent() and related methods will not be visible in Element.getContent() and related method results, only in Element.getAttributes() and related methods.

Thus, while 'Attribute is a Content' makes the XML tree easier to manage, it also introduces some ambiguity in the Element.addContent() and related methods.

The value of this change (like all other changes) is still open for debate.



# XMLOutputter and other Outputters

The guts behind this class has been completely reworked. The API itself is unchanged, but the implementation has been modified to meet the following goals:

1. Consistency of output - changing the way that Namespaces are output was hard to do without some changes.
1. Consistency of subclass-interface - people wanting to subclass the XMLOutputter had a real challenge finding the right hooks.
1. Complexity of implementation - managing the Namespaces and Format changes was a problem for performance and for complexity.

This change has a significant impact on people who sub-class the XMLOutputter, but the benefit on the subclassing-API is significant.

An Interface is used to describe what types of data needs to be output, and a fully functional Abstract class implementing that interface is provided. The Abstract class is compatible with JDOM 1.x output formats. For those times where using the Format class is insufficient for customizing the XMLOutput, you can choose to either implement the base interface, or using a Decorator pattern, you can subclass the Abstract class.

This same mechanism has been used for implementing the new StAX Outputters.

This process allows the default system to implement high-performance and reusable classes for output, while at the same time making it easier to subclass and customize the output if you need to.

To support the Outputters the NamespaceStack and FormatStack are available. These classes are efficient ways of maintaining Namespace scopes and output state respectively. 

# Core Changes

In addition to the major extensions and features above a number of other notable changes have been made too.

### Reflection

There were a number of places in JDOM where reflection and introspection was used to determine what features were available. This sort of logic was required to support Java 1.2 while still also making certain Java 1.4 functionality possible. These places have been stripped and replaced with cleaner direct access to code functionality, which now effectively precludes support for previous versions of Java, but that's what JDOM2 is all about.

### JDOMFactory

This interface has been slightly extended to include methods for handling Attributes with the new AttributeType enum. Additionally, there is now a setRoot() factory method.



