# Generics

'Generics' has been applied to all levels of JDOM, in too many places to list them all, but of significance are:

* Element (and where applicable, Document) Content, Namespace and Attribute collection manipulation
* XPath expressions
* XSL Transform interfaces

Some of the major changes are described in more depth.

## Collections

All Collection-based values now have the correct generic typing, and, where it is not possible to guarantee a generic type through the JDOM API, the Filter class can be used to 'coerce' the data in to the correct type. In other words, the Filter class not only applies a Generic typing to the data, but it (silently) filters out any content that does not conform to the Filter's specification.

This makes the following structures possible:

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

Other methods impacted by this type of change are:

* getParent() - for Text, CDATA, Attribute content these always return Element
* setParent() - always return the core type (e.g. `Element.setParent(...)` returns Element).
* clone() - always return the core type (e.g. `Element.clone()` returns Element).

# Functionality Additions/Enhancements

The following major features have been added or updated

## XPath

The XPath library has been substantially revamped, although the changes are internal. The API is currently unchanged, though it will be changing in the near future to make the factory-type methods work correctly.

The new implementation of XPath still uses (by default) Jaxen in the back-end, but it no longer uses the 'interface layer' embedde din the Jaxen library, but implements a replacement interface layer in JDOM. The new interface layer allows for the build process to be simpler (removes the circular compile dependency). Additionally, the current JDOM layer in JAXEN only supports `org.jdom.*` classes, not `org.jdom2.*`.

## StAX XML Library

The StAX library has been available since almost 2003, and in 2008 it was formally introduced in to the Java6 release. The library is independently available for Java5 though.

JDOM2 introduces anput and output handlers for the StAX API, allowing JDOM documents to be built from StAX XMLStreamReader and XMLEventReader instances, and allowing JDOM to be directly output to StAX XMLStreamWriter and XMLEventWriter instances.

In the 'spirit' of StAX, JDOM allows for the streams to be processed in 'fragmets', in such a way that you can parse JDOM fragments from the StAX readers whatever their source, and JDOM can be written in fragments to StAX writers.

## Core

### Extended Filter

Filter instances keep their _match()_ method, but are extended to have the _filter()_ method which returns the input value in the same generic type as the Filter.

## Input

## Output


