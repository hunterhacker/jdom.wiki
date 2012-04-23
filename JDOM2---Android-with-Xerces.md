Installing and using Xerces in your Android project is not simple.

The default XMLReader is `org.apache.harmony.ExpatReader`. This class is loaded irrespective of whether your 'android dependencies' jar is before the android-core jar in your ecplipse classpath. I take it to mean that Android does not implement the JAXP process completely....

# Failed Attempt 1

So, the logical thing to do is to force the Xerces logic in to the process.... the following code attempts to load an XMLSchema validator that uses the 'internally refereced' xsd to validate a document.

```java
	final SchemaFactory sfac = SchemaFactory.newInstance(
			"http://www.w3.org/2001/XMLSchema", 
			"org.apache.xerces.jaxp.validation.XMLSchemaFactory", 
			this.getClass().getClassLoader());
	final Schema schema = sfac.newSchema();
```

Unfortunately, the internal Xerces code has, buried in it, a reference to StAX....

```
04-23 02:19:55.837: I/dalvikvm(632): threadid=3: reacting to signal 3
04-23 02:19:55.857: I/dalvikvm(632): Wrote stack traces to '/data/anr/traces.txt'
04-23 02:19:56.337: I/dalvikvm(632): threadid=3: reacting to signal 3
04-23 02:19:56.387: I/dalvikvm(632): Wrote stack traces to '/data/anr/traces.txt'
04-23 02:20:32.988: E/dalvikvm(632): Could not find class 'javax.xml.transform.stax.StAXSource', referenced from method org.apache.xerces.jaxp.validation.XMLSchemaFactory.newSchema
04-23 02:20:32.988: W/dalvikvm(632): VFY: unable to resolve instanceof 200 (Ljavax/xml/transform/stax/StAXSource;) in Lorg/apache/xerces/jaxp/validation/XMLSchemaFactory;
04-23 02:20:33.268: W/dalvikvm(632): VFY: unable to find class referenced in signature (Ljavax/xml/stream/XMLStreamReader;)
04-23 02:20:33.268: W/dalvikvm(632): VFY: unable to find class referenced in signature (Ljavax/xml/stream/XMLEventReader;)
04-23 02:20:33.268: I/dalvikvm(632): Could not find method javax.xml.stream.XMLStreamReader.getEventType, referenced from method org.apache.xerces.impl.xs.traversers.XSDHandler.getSchemaDocument
04-23 02:20:33.268: W/dalvikvm(632): VFY: unable to resolve interface method 570: Ljavax/xml/stream/XMLStreamReader;.getEventType ()I
04-23 02:20:33.268: I/dalvikvm(632): Could not find method javax.xml.stream.XMLEventReader.peek, referenced from method org.apache.xerces.impl.xs.traversers.XSDHandler.getSchemaDocument
04-23 02:20:33.278: W/dalvikvm(632): VFY: unable to resolve interface method 555: Ljavax/xml/stream/XMLEventReader;.peek ()Ljavax/xml/stream/events/XMLEvent;
04-23 02:20:33.278: W/dalvikvm(632): VFY: unable to resolve exception class 176 (Ljavax/xml/stream/XMLStreamException;)
04-23 02:20:33.278: W/dalvikvm(632): VFY: unable to find exception handler at addr 0x82
04-23 02:20:33.278: W/dalvikvm(632): VFY:  rejected Lorg/apache/xerces/impl/xs/traversers/XSDHandler;.getSchemaDocument (Ljava/lang/String;Lorg/apache/xerces/util/StAXInputSource;ZSLorg/w3c/dom/Element;)Lorg/w3c/dom/Element;
04-23 02:20:33.278: W/dalvikvm(632): VFY:  rejecting opcode 0x0d at 0x0082
04-23 02:20:33.278: W/dalvikvm(632): VFY:  rejected Lorg/apache/xerces/impl/xs/traversers/XSDHandler;.getSchemaDocument (Ljava/lang/String;Lorg/apache/xerces/util/StAXInputSource;ZSLorg/w3c/dom/Element;)Lorg/w3c/dom/Element;
04-23 02:20:33.278: W/dalvikvm(632): Verifier rejected class Lorg/apache/xerces/impl/xs/traversers/XSDHandler;
04-23 02:20:33.278: W/dalvikvm(632): threadid=1: thread exiting with uncaught exception (group=0x409c01f8)
04-23 02:20:33.328: E/AndroidRuntime(632): FATAL EXCEPTION: main
04-23 02:20:33.328: E/AndroidRuntime(632): java.lang.VerifyError: org/apache/xerces/impl/xs/traversers/XSDHandler
04-23 02:20:33.328: E/AndroidRuntime(632): 	at org.apache.xerces.impl.xs.XMLSchemaLoader.<init>(Unknown Source)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at org.apache.xerces.impl.xs.XMLSchemaLoader.<init>(Unknown Source)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at org.apache.xerces.jaxp.validation.XMLSchemaFactory.<init>(Unknown Source)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at java.lang.Class.newInstanceImpl(Native Method)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at java.lang.Class.newInstance(Class.java:1319)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at javax.xml.validation.SchemaFactory.newInstance(SchemaFactory.java:216)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at com.example.android.skeletonapp.XercesRunner.go(XercesRunner.java:24)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at com.example.android.skeletonapp.SkeletonActivity$2.onClick(SkeletonActivity.java:135)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.view.View.performClick(View.java:3511)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.view.View$PerformClick.run(View.java:14105)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.os.Handler.handleCallback(Handler.java:605)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.os.Handler.dispatchMessage(Handler.java:92)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.os.Looper.loop(Looper.java:137)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at android.app.ActivityThread.main(ActivityThread.java:4424)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at java.lang.reflect.Method.invokeNative(Native Method)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at java.lang.reflect.Method.invoke(Method.java:511)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at com.android.internal.os.ZygoteInit$MethodAndArgsCaller.run(ZygoteInit.java:784)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:551)
04-23 02:20:33.328: E/AndroidRuntime(632): 	at dalvik.system.NativeStart.main(Native Method)
04-23 02:20:33.998: I/dalvikvm(632): threadid=3: reacting to signal 3
04-23 02:20:34.018: I/dalvikvm(632): Wrote stack traces to '/data/anr/traces.txt'

```