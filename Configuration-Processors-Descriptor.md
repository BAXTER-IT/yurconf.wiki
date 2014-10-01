# Root element <descriptor>

The root element of configuration processor descriptor is:
```
<descriptor xmlns="http://yurconf.org/descriptor" 
  productId="org.yurconf.demo"
  version="1.0"
  root="processor/">
  ...
</descriptor>
```

The element defines a package for product which is identified by `org.yurconf.demo`. Note, this must be a unique identifier. Yurconf Server will not handle two processor package JARs for same productId.

Processor packages are versioned. Different versions may provide different processors. There are no exact conventions to change a processor package version. Only processors vendor decides what is content of a particular version. The vendor, however, may provide an upgrade instructions in processors descriptor that may help to update configuration repository from one version to another.
When client application makes a configuration request it may specify the version in parameters list. This way the newer application may ensure that it will not be given the old configuration. A `version` parameter specifies the minimal required version. Yurconf will respond with an error if it cannot find the processor of this or newer version. But it is responsibility of processors vendor to implement backward compatibility for configurations, e.g. when current processor is 2.0 and client requested 1.0.

Last attribute in this element is `root`, which defines the path within a processor's JAR file with processor resources. In the sample above, the JAR file contains a directory called `processor`, which may contain, for example, the XSL files. Other processors may refer to those files as:
```
<xsl:import href="yurconf://@org.yurconf.demo/hello.xsl" />
```
This import will technically resolve to the file `processor/hello.xsl` from the demo processor JAR archive.