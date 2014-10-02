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
<descriptor xmlns="http://yurconf.org/descriptor" 
    productId="org.yurconf.base" 
    version="1.0" 
    root="../processor/"
    viewer="my-custom-viewer.xsl">
```

The root of JAR content is considered as processor resources root if not otherwise specified in descriptor file as `root` attribute. In the example above the JAR file contains a directory `processor/` that may list some XSLs or other resources which will be accessible for other processors. Note, that attribute must be a path which is relative to this descriptor or it should be an absolute path where the root is JAR root.

If you want to hide the processor resources from being used by others, you may point that attribute to the empty or nonexisting path within a JAR file. But your processors may still access other resources in this archive using the typical Java way.

The last attribute `viewer` specifies a special stylesheet to be used on processors overview page on Yurconf Server. An XSLTProcessor will be created by the framework. More details on [Processor Viewer page](Processor Viewer).

# Using Maven

In order to minimize the effort of packaging the processor you may be organized as a maven project and inherit lot of project configuration from the parent:
```
<parent>
  <groupId>org.yurconf</groupId>
  <artifactId>yurconf-processor-parent</artifactId>
  <version>2.0</version>
</parent>
```

This describes the behavior of different maven plugins.

In addition to declaring the parent the POM file has to enable the packager plugin. The minimal POM code might look like:
```
<build>
  ...
  <plugins>
    ...
    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>rpm-maven-plugin</artifactId>
    </plugin>
    ...
  </plugins>
  ...
</build>
```
Parent pom defines the necessary executions for this plugin which actually perform the packaging. 
You may also consider enabling the plugin in a profile (as it is done in parent pom).

# Examples

You can always refer to some real examples of configuration processor projects at:
- https://github.com/BAXTER-IT/yurconf/tree/master/processor-parent/demo
- TODO add more 'standard' processors
