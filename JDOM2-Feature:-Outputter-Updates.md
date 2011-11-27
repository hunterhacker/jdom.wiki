The internals of XMLOutputter have been completely reworked. The public API itself is unchanged, but the implementation has been modified to meet the following goals:

1. Consistency of output - changing the way that Namespaces are output was hard to do without some changes.
1. Consistency of subclass-interface - people wanting to subclass the XMLOutputter had a real challenge finding the right hooks.
1. Complexity of implementation - managing the Namespaces and Format changes was a problem for performance and for complexity.

This change has a significant impact on people who sub-class the XMLOutputter, but the benefit on the subclassing-API is significant.

An Interface is used to describe what types of data needs to be output, and a fully functional Abstract class implementing that interface is provided. The Abstract class is compatible with JDOM 1.x output formats. For those times where using the Format class is insufficient for customizing the XMLOutput, you can choose to either implement the base interface, or using a Decorator pattern, you can subclass the Abstract class.

This same mechanism has been used for implementing the new StAX Outputters.

This process allows the default system to implement high-performance and reusable classes for output, while at the same time making it easier to subclass and customize the output if you need to.

To support the Outputters the NamespaceStack and FormatStack are available. These classes are efficient ways of maintaining Namespace scopes and output state respectively. 
