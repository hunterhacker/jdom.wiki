# Generics

'Generics' has been applied to all levels of JDOM. All Collection-based values now have the correct generic typing, and, where it is not possible to guarantee a generic type through the JDOM API, the Filter class can be used to 'coerce' the data in to the correct type.

This makes the following structures possible:

`List<CDATA> childcdata = rootelement.getContent(Filters.cdata());`

Or, put a different way, it also makes nicely typed loops possible:

`
for (CDATA cdata : rootelement.getContent(Filters.cdata()) {
  ...
}
`

# Functionality Additions/Enhancements

## Core

### Extended Filter

Filter instances keep their _match()_ method, but are extended to have the _filter()_ method which returns the input value in the same generic type as the Filter.

## Input

## Output


