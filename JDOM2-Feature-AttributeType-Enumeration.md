Attributes have an Attribute Type. In JDOM 1.x the type was expressed using an int constant and lookup tables to convert the constant to a name.

JDOM2 has replaced this system with an AttributeType enumeration.

The way it has been done makes it possible in many cases to do a simple re-compile for JDOM2, but, in some cases you will need to change your variables from int to AttributeType (if you have code that is saving the type somewhere). If you are just referencing existing constants then it should all just work.


