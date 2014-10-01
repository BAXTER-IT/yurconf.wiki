Here we describe the Yurconf URI that can be used for specifying and resolving different resources on Yurconf server at runtime.

The Yurconf Server can be said as an engine running multiple configuration processors. Every processor is supposed to serve its own product configurations. However, there could be configurations that are common for different products. This way we want some configuration processors to reuse classes or files which are provided by other processors. 

There is one explicit configuration processor included into the Yurconf Server, all the rest have to be plugged. See [Installing Yurconf](Installing Yurconf) on how to install processors.


The id of that explicit processor is _org.yurconf.base_.

There are two ways to access shared resources: via a ClassLoader and as URI sources.

Please see [Processors ClassLoaded](Processors ClassLoaded) and  [Yurconf URI Resolver](Yurconf URI Resolver) for more details.