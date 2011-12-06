The XPath library has been substantially revamped behind-the-scenes. The 'normal' API is unchanged, though there are changes for people who have their own implementations of the XPath interface, or use a factory other than the default Jaxen factory.

(**removed functionality**) There are also changes for people who serialize XPath instances. See notes on this later.

The new implementation of XPath still uses (by default) Jaxen in the back-end, but it no longer uses the 'interface layer' embedded in the Jaxen library, but implements a replacement interface layer in JDOM. The new interface layer allows for the build process to be simpler (removes the circular compile dependency). Additionally, the current JDOM layer in JAXEN only supports `org.jdom.*` classes, not `org.jdom2.*`.

Of significance in this update is that you can use any JDOM content as the context for an XPath expression, not just Element and Document content. Also, the improved performance of the Iterators in JDOM has a very direct impact on XPath performance, so XPath expressions are now much faster.

## Serialization

JDOM 1.x allowed XPath expressions to be serialized. JDOM2 has removed this ability. The reasons are:

1. The factory used to create this XPath expression may be different on the far side of the serialization link.
1. The Namespaces attached to the XPath expression were not serialized, and were lost.
1. The variables that were set on the XPath expression were not serialized, and there is no way to guarantee serialization because variables can be non-serializable plain Object references.

Basically, serialization was not fully functional, and cannot be made functional. So it does not makes sense to support it as part of the library. Instead, anyone needing to serialize the expression can take responsibility for doing it themselves.

## XPathFactory

The mechanism used to implement alternate XPath engines in JDOM has been revised. This will impact anyone who uses an XPath engine other than the default 'Jaxen' implementation. The changes are significant for thos with customizations.

Firstly, for most users the change will be transparent. XPath.newInstance(String) will work as expected (which is how people have been doing XPath creationg all the time in JDOM 1.x ).

The difference is that XPath.newInstance(String) now delegates to the XPathFactory.newInstance().compile(String) method.

If you want custom XPath instances you need to create an extension of the XPathFactory class, and override its compile() Method to return an XPath of your custom type. Currently the exiting Jaxen implementation is implemeted this way as a default implementation. Have a look at [the code](https://github.com/hunterhacker/jdom/commit/30f5871a1d850d50d062a8a40c9d50431399981f#diff-2) if you want to see how it is done.
