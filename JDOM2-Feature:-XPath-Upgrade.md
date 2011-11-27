The XPath library has been substantially revamped behind-the-scenes. The API is currently unchanged, though it will be changing in the near future to make the factory-type methods work correctly.

The new implementation of XPath still uses (by default) Jaxen in the back-end, but it no longer uses the 'interface layer' embedded in the Jaxen library, but implements a replacement interface layer in JDOM. The new interface layer allows for the build process to be simpler (removes the circular compile dependency). Additionally, the current JDOM layer in JAXEN only supports `org.jdom.*` classes, not `org.jdom2.*`.

Of significance in this update is that you can use any JDOM content as the context for an XPath expression, not just Element and Document content. Also, the improved performance of the Iterators in JDOM has a very direct impact on XPath performance, so XPath expressions are now much faster.

