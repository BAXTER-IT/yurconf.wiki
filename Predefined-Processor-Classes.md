# Overview

Predefined Processor classes are provided by Yurconf Server explicitly.
Any custom configuration processor may rely on existence of these implementation classes.

# XSLT Transformation

You may implement the stylesheet which transforms the combination of input request and configuration repository into something else :) - really. It is difficult to explain the power of XSLT with few sentences.

The implementation class is `org.yurconf.processor.impl.XSLTProcessor`, which requires a `stylesheet` parameter.

See [XSLTProcessor](processors/XSLTProcessor) for detailed description.

# Original File

If your repository contains a static file that can be interpreted by component as complete configuration and you do not have any plans of modifying that file you may deliver it 'as is' to the client.
That should be very rare case, I assume, as you want the power of Yurconf transformations, right?

Well, if static file is your case, then use class `org.yurconf.processor.impl.AsIsProcessor`. The file to be returned is specified by `file` request parameter.

See more details on [AsIsProcessor](processors/AsIsProcessor).

# Bunch of Files

It is possible to get the set of files (a whole directory) from the configuration repo.

If that is accidentally your case, use `org.yurconf.processor.impl.DirectoryProcessor` with request parameter `dir`.

Detailed description of the processor here [DirectoryProcessor](processors/DirectoryProcessor).

# TODO 
...more standard processor can be added here