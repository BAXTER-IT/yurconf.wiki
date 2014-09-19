Yurconf URI has following form:

`yurconf://[[repo@]<productId>][<path>]`

## Samples of Processor Resource URI

In order to import an XSL from other processor into your own stylesheet you can use the reference:

`<xsl:import href="yurconf://org.yurconf.log/log.xsl" />`

this will resolve to a resource named _/log.xsl_ from processor _org.yurconf.log_

You may also refer to the resources within a subdirectories:

`<xsl:import href="yurconf://org.yurconf.base/incl/repo.xsl" />`

## Samples of Repository Resource URI

If you need to get a file from repository that belongs to a particular processor you can do like following in your XSL:

`<xsl:variable name="log" select="document('yurconf://repo@org.yurconf.log/log.xml')/node()" />`

This typically resolves to a file `$REPOSITORY/org/yurconf/log/log.xml`.

In case you need the file by absolute (in repository) path:

`<xsl:variable name="topology" select="document('yurconf:///topology.xml')/node()" />`
