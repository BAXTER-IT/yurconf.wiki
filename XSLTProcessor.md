# Declaration

You declare the processor in your descriptor as following:
```
<processor class="org.yurconf.processor.impl.XSLTProcessor" type="hello">
  <parameter name="stylesheet">hello.xsl</parameter>
</processor>
```

You may declare multiple XSLTProcessors within the same package, just ensure they have different `type` attributes.

As you know, in order to transform you need two sources: the stylesheet and the input.

# XSL Source

A `stylesheet` parameter specifies the root XSL to be used for transformation. The parameter value can be any valid URL. You can use [Yurconf URL](Yurconf URI Resolver) here.
If you specify the relative path as the value, it is resolved from this configuration processor package root.

# XML Source

Processor implementation prepares the complex input document for transformation. This document includes different data. A Document is created as an object, and it can be represented as following:
```
<configuration-source xmlns="http://yurconf.org">
  <request productId="..." componentId="..." type="..." base="...">
    <variant id="..." />
    <variant id="..." />
    ...
    <parameter id="...">...</parameter>
    <parameter id="...">...</parameter>
    ...
  </request>
</configuration-source>
```

As you would recognize the `\<variant>` and `\<parameter>` elements are optional and their presense is controlled explicitely by client request.

Most interesting point here is the `base` attribute. This is a URL to the root of product configuration repository. Stylesheet may load files from the repository using the Yurconf URI syntax. 

In addition to this input, the processor also sets three transformation parameters:
- configurationProductId
- configurationVersion
- configurationComponentId

Please also check the helper stylesheets provided by `org.yurconf.base` processor package.