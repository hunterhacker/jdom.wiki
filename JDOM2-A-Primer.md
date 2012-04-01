What can you do with JDOM2? Manipulating XML can be done for many reasons, but almost all cases rely
on a traditional input/manipulate/output concept. This page describes the most common things you may
want to do with XML, and describes how JDOM can help.

## Input

You have a file you want the XML from. You just want to load up the XML without validating the content.

```java
  File file = new File("path/to/file.xml");
  SAXBuilder sax = new SAXBuilder();
  Document doc = sax.build(file);
```

The SAXBuilder has a build(String) method which assumes that the String value is a URL reference.
Since file paths are also valid URI's, the above example could thus be simplified to:

```java
  SAXBuilder sax = new SAXBuilder();
  Document doc = sax.build("path/to/file.xml");
```

What if the source XML is in a web-based location?

```java
  // parse the JDOM build.xml file
  SAXBuilder sax = new SAXBuilder();
  URL url = new URL(
        "https://raw.github.com/hunterhacker/jdom/master/build.xml");
  Document doc = sax.build(url);
```

What if you have a String that contains XML (instead of being a reference to some XML).

```java
  String myxml = "<root>mytext</root>";
  SAXBuilder sax = new SAXBuilder();
  Document doc = sax.build(new StringReader(myxml));
```

### What about Validation?

If the XML has an Embedded DocType reference you want to validate against, then specify that the
SAXBuilder should validate using the DTD.

```java
  File file = new File("path/to/file.xml");
  SAXBuilder sax = new SAXBuilder(XMLReaders.DTDVALIDATING);
  Document doc = sax.build(file);
```

If the document has XSD Schema validating specifications then you can enable the 'simple' Schema
validating code:

```java
  File file = new File("path/to/file.xml");
  SAXBuilder sax = new SAXBuilder(XMLReaders.XSDVALIDATING);
  Document doc = sax.build(file);
```

## Processing

Processing JDOM Content is easy. Even starting from Scratch.

### Creating New Content

What if we wanted to build an 'ant' build.xml file? This will be a simple ant file that compiles the
Java source files from "./src" to "./classes"

We want the output to look like:

```
<project default="compile">
  <target name="compile">
    <mkdir dir="./classes" />
    <javac srcdir="./src" destdir="./classes" includes="**/*.java" />
  </target>
</project>
```

We can build the JDOM content with.....

```java
Element mkdir = new Element("mkdir");
mkdir.setAttribute("dir","./classes");

Element javac = new Element("javac");
javac.setAttribute("srcdir", "./src");
javac.setAttribute("destdir", "./classes");
javac.setAttribute("includes", "**/*.java");

Element compile = new Element("target");
compile.setAttribute("name","compile");
compile.addContent(mkdir);
compile.addContent(javac);

Element project = new Element("project");
project.setAttribute("default", "compile");
project.addContent(compile);

Document antbuild = new Document(project);
```

### The JDOM Tree

JDOM maintains a strict parent-child type relationship. Parent-type JDOM instances (Parent) have
methods to access their Content, and Child-type JDOM instances (Content) have methods to access
their Parent. If a Content instance has a null parent it is said to be 'detached'.

You add Content to a Parent instance by using the `addContent(*)` methods as well as a number of
other convenient mechanisms. The `addContent(Content)` mechanism can be seen in the build.xml
example above. Content can be attached to only one Parent at any one time, but it is quite
legitimate, and common, to detach some Content from one place, and re-attach it at another.

Elements and Documents are Parent instances. Elements are also Content. Text, CDATA, EntityRef,
ProcessingInstruction, Comment, and DocType are Content only.

JDOM exposes the parent-child nature of the tree using a number of different mechanisms:

- Parent instances have the `addContent(*)` methods
- Parent instances have the `removeContent(*)` methods
- Parent instances have the `getContentSize()` and `getContent(int)` methods
- Parent instances have the `getContent()` and `getContent(Filter)` methods which return 'live'
  Lists of the Parent's Content  
    - modifications (adding, removing, setting) to the List are reflected immediately in the Parent
    - modifications (adding, removing) to the Parent are reflected immediately in all Lists
- Content instances have the `getParent()`, `getParentElement()` and `getDocument()` methods.
- Content instances have the `detach()` method which removes that instance from its Parent.



### Querying Content

Using the same build example we have above, what if we wanted to get a list of the ant 'targets',
and print their names?

```java
Element root = antbuild.getRootElement();
for (Element target : root.getChildren("target")) {
  System.out.println("We have target " + target.getAttributeValue("name"));
}
```

We could do the same thing using an XPath query:

```java
XPathFactory xpfac = XPathFactory.instance();
XPathExpression xp = xpfac.compile("//target/@name", Filters.attribute());
for (Attribute att : xp.evaluate(antbuild)) {
  System.out.println("We have target " + att.getValue());
}
```


## Output

JDOM supports output to a number of different targets. JDOM content can be output in a 'text' document to OutputStreams and Writers. Additionally, it can be converted to DOM nodes, and similarly it can be used as a source of SAX, and StAX events (streams).

Not only do you have a large number of output formats, but you can control what the XML content on that output will look like.

You choose the type of output by selecting the appropriate 'Outputter', and you choose what the output should look like by configuring an appropriate Format.

For example, if you have the input XML (in a String object) ```<root><child>kid</child></root>```

First, we parse that input to a JDOM Document:

```java
  String myxml = "<root><child>kid</child></root>";
  SAXBuilder sb = new SAXBuilder();
  Document doc = sb.build(new StringReader(myxml));
```

Now, we output that XML to the screen:

```java
  XMLOutputter xout = new XMLOutputter();
  xout.output(doc, System.out);
```

and we get:

```
<?xml version="1.0" encoding="UTF-8"?>
<root><child>kid</child></root>
```

If we want to change the indenting of that document, we can use a 'pretty' format.

```java
  XMLOutputter xout = new XMLOutputter(Format.getPrettyFormat());
  xout.output(doc, System.out);
```

and we get:

```
<?xml version="1.0" encoding="UTF-8"?>
<root>
  <child>kid</child>
</root>
```

What if we wanted to convert our JDOM Document to a DOM Document...

```java
  DOMOutputter dout = new DOMOutputter(Format.getPrettyFormat());
  org.w3c.dom.Document domdoc = dout.output(doc);
```
