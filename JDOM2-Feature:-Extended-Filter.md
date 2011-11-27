Filter instances keep their `match()` method, but are now extended to have the `filter(Object)` method which returns the input value in the same generic type as the Filter.

Further, the Filter interface has been expanded with the negate(), and(Filter) and or(Filter) and refine(Filter) methods which now formalize much of what the AbstractFilter class did.

These changes will impact anyone who has custom implementations of the Filter interface, but this should be mitigated if they extended the AbstractFilter class rather than a full Filter interface implementation.

This extension grew out of the complex requirements for XPath result management. XPath expressions can return all sorts of non-JDOM data, including String, Boolean, and Double. Handling such diverse data in a Generics friendly way is a challenge, but this Filter extension will allow the XPath results to be almost seamlessly integrated... but that has not yet arrived.

The infrastructure that Filter provides though is already available, and it provides a cure pillar for the Generics support.

In addition to the Filter interface changes, there is also now a factory class called _Filters_ (note the plural) which provides convenient ways to access Filter instances easily. Some of Filter instances are re-entrant and thread-safe, and the Filters factory will re-use these Filter instances where appropriate.


