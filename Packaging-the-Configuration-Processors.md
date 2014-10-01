# Overview

Configuration Processors Package is a basic unit of Yurconf Server. The Yurconf Server is an engine to serve the configurations. The Configuration Processors are the extensions to Yurconf Server. 

Each Configuration Processor is supposed to serve a particular configuration type for a specific product. See [Query via REST Interface](Query via REST Interface).

The Configuration Packages related to the same product are grouped together in a Package. The Package is a regular JAR file, that conforms to some rules. Configuration Processors Package can be distributed in any format (RPM,DEB,TAR.GZ,JAR see [Installing Yurconf](Installing Yurconf)), but at the final point the package JAR appears in Yurconf Server classpath.

> TODO we will allow more complex processors as ZIP archives that contain the processors JAR and possibly other dependencies or references.

# JAR Package view

Configuration Processors JAR is a regular JAR. That is, it may contain classes and resources.

Important is that archive should contain an entry `META-INF/yurconf.processor.xml`. It is said a processors descriptor file. This descriptor should conform to the [Configuration Processors Descriptor](Configuration Processors Descriptor) schema, which is available here [descriptor.xsd](https://github.com/BAXTER-IT/yurconf/blob/master/processor/src/main/resources/org/yurconf/processor/desc/descriptor.xsd).

Descriptor's root element looks like:
```
<descriptor xmlns="http://yurconf.org/descriptor" version="1.0" productId="org.yurconf.base" root="processor/">
```

The root of JAR content is considered as processor resources root if not otherwise specified in descriptor file as `root` attribute. In the example above the JAR file contains a directory `processor/` that may list some XSLs or other resources which will be accessible for other processors.

If you want to hide the processor resources from being used by others, you may point that attribute to the empty or nonexisting path within a JAR file. But your processors may still access other resources in this archive using the typical Java way.

# Using Maven

# Examples

