ml-gradle deploys and configures applications via the endpoints defined by the [MarkLogic Management REST API](http://docs.marklogic.com/REST/management). The payloads it sends to these endpoints are defined by the files you create under `src/main/ml-config` (the default configuration directory). 

Each of the sub-folders of `src/main/ml-config` maps to a configurable item in the manage API. If you need an example of what one of these files looks like, you can see the list of fields in the [Management REST API docs](http://docs.marklogic.com/REST/management). Simply browse to the appropriate item's properties (GET) link. For example, [here is the link for databases](http://docs.marklogic.com/REST/GET/manage/v2/databases/%5Bid-or-name%5D/properties). Simply scroll down to the Usage section at the end for a list of all the properties.

If you prefer to see a real example, you can ask MarkLogic to return the format to you by accessing the Management API directly from your browser. Simply navigate to [http://localhost:8002/manage/v2](http://localhost:8002/manage/v2) and start browsing down to the item in question. Then click on the link that says related-view : properties. Next click on the alternative formats : json link to view the json format.

## Using tokens in payload files

The contents of resource payloads often need to be altered based on the deployment environment. By default, ml-gradle registers several tokens that can be used in any payload - [those tokens are defined within ml-app-deployer](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/command/DefaultTokenReplacer.java#L14). 

You can also add your own tokens via the "customTokens" Map<String, String> that's available on the [mlAppConfig object](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/AppConfig.java). Example:

    ext {
      customTokens.put("%%MY_TOKEN%%", "someValue")
      customTokens.put("ANOTHER_TOKEN", someGradleProperty)
    }

Note that you don't need to use the "%%" prefix and suffix - tokens can be any string. ml-gradle just uses "%%" to make it more obvious that tokens are in fact tokens.

Also see [this Wiki page in ml-app-deployer](https://github.com/marklogic-community/ml-app-deployer/wiki/Commands-and-tokens).