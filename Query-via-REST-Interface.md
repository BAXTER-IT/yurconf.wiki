Configuration is requested from the Yurconf Server via a REST-like protocol.
Client sends the HTTP request and receives the HTTP response with result.

General form of request:
```
<yurconf-rest>/<productId>/<componentId>[/<variants>]/<type>[?<params>]
```
where

**< yurconf-rest >** is base URL of Yurconf REST interface. For example, `http://my.yurconf.com:4040/rest`

**< productId >** is component product identifier. A Product may consist of multiple components which stay in the same software domain, thus may share similar configurations. An example of productId can be `com.baxter.pe`.
Yurconf server will delegate configuration request to a Configuration Processor registered for this product.

**< componentId >** is particular component identifier, like `price-engine-broadcast`. The Configuration Processor typically uses this identifier to choose the cobfiguration bits from different confguration sources. Only the bits relevant to the specified component should participate in returned configuration result.

**< variants >** is an optional list of comma-separated configuration variants. See [Configuration Variants description](https://github.com/BAXTER-IT/yurconf/wiki/Configuration-Variants) for more details.

**< type >**

**< params >**

