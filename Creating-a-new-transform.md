You can easily create - i.e. stub out - a new REST API transform via the following command:

gradle mlCreateTransform -PtransformName=sample -PtransformType=xsl

where transformType defaults to "xqy" and can be either "xqy" or "xsl". 

This will create the following file in your project:

1. src/main/xqy/transforms/sample.xqy