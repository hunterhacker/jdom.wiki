# JDOM2 Features

Apart from the details described below, it is important not to forget that JDOM2 is delivered with a completely different package name: - all JDOM2 classes are now in the `org.jdom2.*` package hierarchy.

This change is guaranteed to break all compatibility with JDOM1. The decision was made to do it this way so that:

1. changes to the API are possible
1. JDOM users will need to re-visit their code to change the import statements (at least) and at that time they can take advantage of other JDOM2 features
1. it is possible to simultaneously run both JDOM and JDOM2 in the same Java VM if necessary.

In addition to this obvious change, there are a lot of other changes.

* [Generics](./JDOM2-Feature-Generics)
* [Namespaces In Scope](./JDOM2-Feature-Namespaces-In-Scope)
* [Collections (and Iterators)](./JDOM2-Feature-Collections)
* [XPath Upgrade](./JDOM2-Feature-XPath-Upgrade)
* [Extended Filter Interface](./JDOM2-Feature-Extended-Filter)
* [Content.CType](./JDOM2-Feature-Content\.CType)
* [AttributeType Enumeration](./JDOM2-Feature-AttributeType-Enumeration)
* [SAX Parsing Updates](./JDOM2-Feature-SAX-Parsing-Updates)
* [StAX Support](./JDOM2-Feature-StAX-Support)
* <del>[Attribute is Content](./JDOM2-Feature-Attribute-is-Content)</del>
* [Outputter Updates](./JDOM2-Feature-Outputter-Updates)
* [End-of-line Sequence](./JDOM2-Feature-End-Of-Line-Termination)
* [JDOMConstants](./JDOM2-Feature-JDOMConstants)
* [Element.sort*(Comparator<...>)](./JDOM2-Feature-Element.sort_Comparator)
* [Reduced Memory Footprint](./JDOM2-Feature-Reduced-Memory-Footprint)
* [Specified Attributes](./JDOM2-Feature-Attribute-Specified)
* [XMLBaseURI](./JDOM2-Feature-XMLBase-URI)
* [Text Coalesce](./JDOM2-Feature-Text-Coalesce)
* [Location-Aware Content](./JDOM2-Feature-Location-Aware)

In addition to the major extensions and features above a number of other notable changes have been made too.

### Serialization

Serialization has been completely audited, revamped, and tested. All core JDOM content is completely serializable. This includes: Namespace, Attribute, all Parent, and all Content.

### Clone

Clonable has been completely audited, revamped, and tested. All core JDOM content is completely cloneable. This includes: Attribute, all Parent, and all Content. Namespace is not Clonable. In addition, the clone() method has been made to have a covariant return type for each of these classes, thus `Element.clone()` returns `Element`, `Text.clone()` returns `Text`, etc.

### Reflection

There were a number of places in JDOM where reflection and introspection was used to determine what features were available. This sort of logic was required to support Java 1.2 while still also making certain Java 1.4 functionality possible. These places have been stripped and replaced with cleaner direct access to code functionality, which now effectively precludes support for previous versions of Java, but that's what JDOM2 is all about.

### JDOMFactory

This interface has been slightly extended to include methods for handling Attributes with the new AttributeType enum. Additionally, there is now a setRoot() factory method.



