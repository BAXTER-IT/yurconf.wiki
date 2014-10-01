# Approach

Configuration is requested from the Yurconf Server via a REST-like protocol.
Client sends the HTTP request and receives the HTTP response with result.

The idea is that every component knows what it is. By other words, the component knows that it is a Broadcast  (component) of PriceEngine (product). Does not matter where this information comes from, from the hardcoded values in code or from the resource file (see [Client API](https://github.com/BAXTER-IT/yurconf/wiki/Client-API)).
When the application needs a configuration is sends a request to Yurconf Server, like:
> Hi! I am a Broadcast from PriceEngine. Would you give me my logging configuration please?

Or it can be something like:
> Hi! I am an Monitoring Desktop from SystemTools. What is my JVM startup options?

So, you got the idea, the application introduces itself and just asks what kind of configuration it wants. The configuration processor that serves the product knows how to serve different components from the product, thus it will collect all necessary bits of configuration source and represent it in form suitable for component.

General form of request:
```
<yurconf-rest>/<productId>/<componentId>[/<variants>]/<type>[?<params>]
```
where

**< yurconf-rest >** is base URL of Yurconf REST interface. For example, `http://my.yurconf.com:4040/rest`

**< productId >** is component product identifier. A Product may consist of multiple components which stay in the same software domain, thus may share similar configurations. An example of productId can be `com.baxter.pe`.
Yurconf server will delegate configuration request to a Configuration Processor registered for this product.

**< componentId >** is particular component identifier, like `price-engine-broadcast`. The Configuration Processor typically uses this identifier to choose the cobfiguration bits from different confguration sources. Only the bits relevant to the specified component should participate in returned configuration result.

**< variants >** is an optional list of comma-separated configuration variants. See [Configuration Variants description](https://github.com/BAXTER-IT/yurconf/wiki/Configuration-Variants) for more details. This can be just a single variant, like `debug` or it can be a list of identifiers `HA,himem,test`.

**< type >** represents the configuration type. That is exactly the identifier of configuration processor that is provided for product, for example, `log` or `messaging` or even `verySpecificConfigurationForMyOwnProduct`.

**< params >** these may provide more technical or business details to configuration request. Each particular configuraton processor may declare the list of parameters it supports. You have to check the particular Configuration Processor documentation for a list of supported parameters.

# Examples

http://localhost:4040/rest/com.baxter.pe/price-engine-broadcast/log4j
http://localhost:4040/rest/com.baxter.pe/price-engine-broadcast/hispeed/logback
http://localhost:4040/rest/com.baxter.pe/price-engine-dbserver/jvm?osfamily=unix
