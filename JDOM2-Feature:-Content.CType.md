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

