Yurconf URI has following form:

`yurconf:[//[[repo@]<productId>]][<path>]`

## Samples of Repository Resource URI

If you need to get a file from repository that belongs to a particular processor you can do like following in your XSL:

`<xsl:variable name="log" select="document('yurconf://org.yurconf.log/log.xml')/node()" />`

This typically resolves to a file `$REPOSITORY/org/yurconf/log/log.xml`.

In case you need the file by absolute (in repository) path:

`<xsl:variable name="topology" select="document('yurconf:/topology.xml')/node()" />`

If you need a file from repository of your current processor, you do a relative path:

`<xsl:variable name="input" select="document('yurconf:input.xml')/node()" />`

or a file withing a subdirectory:

`<xsl:variable name="other_input" select="document('yurconf:./subdir/deep/input.xml')/node()" />`


## Samples of Processor Resource URI

In order to import an XSL from other processor into your own stylesheet you can use the reference:

`<xsl:import href="yurconf://processor@org.yurconf.log/log.xsl" />`

this will resolve to a resource named _/log.xsl_ from processor _org.yurconf.log_

You may also refer to the resources within a subdirectories:

`<xsl:import href="yurconf://processor@org.yurconf.base/incl/repo.xsl" />`

Note, that URI always points to the source processor.