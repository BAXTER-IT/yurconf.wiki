# Root element \<descriptor>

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

# Processors block 

All individual processors, which are part of the package are listed inside the `\<processors>...\</processors>` wrapper element. This one consists of one or more elements, like:
```
<processor class="org.yurconf.processor.impl.XSLTProcessor" type="hello">
  <parameter name="stylesheet">hello.xsl</parameter>
</processor>
```
The `\<processor>` element has two mandatory attributes:
- `class` the implementation class of processor. This may be a class provided by current processor's JAR or by other processor's JAR. You may check the [list of Predefined Processor Classes](Predefined Processor Classes)
- `type` is configuration type that is part of configuration request. See [this page](Query via REST Interface). The attribute should be unique withing the package. 

Some processor may require the additional parameters. These are specified by nested `\<parameter>` elements. 

# Upgrades

Yurconf Server provides the possibility to automatically upgrade your configuration to new versions.

TODO add detailed description of this sample:
```
<upgrades>
        <from version="1.0" toVersion="2.0">
            <add file="new/file.xml" />
            <add file="inis/*.ini" />
            <remove file="old.xml" />
            <move file="old/input.xml" to="new/input2.xml" />
            <move file="old/input.xml" to="new" />
            <move regexp="regexp" to="regexp" />
        </from>
        <from version="2.0" toVersion="2.1">
            <transform file="input.xml" stylesheet="upgrade_input_2.0_2.1.xsl" />
            <transform regexp="input(\([^\)]+\))?\.xml" stylesheet="upgrade_input_2.0_2.1.xsl" />
            <transform stylesheet="rename-in-jms.xsl" />
        </from>
        <from version="2.1" toVersion="3.0">

        </from>
        <from version="2.0" toVersion="3.0">

        </from>
    </upgrades>
```

Note, that automatical upgrade is switched off by default.

If Yurconf Server detects that configuration respository is different version than the Configuration Processor  extects it will warn in the log. If the upgrade is switched on the server will try to upgrade the configuration files according to the upgrade rules.