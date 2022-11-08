ml-gradle and its underlying libraries - ml-javaclient-util and ml-app-deployer - provide support for creating an app server with a certificate template and then, in the case of a REST API server, loading modules via an SSL connection with that server.

Note that "SSL" is a misleading term these days, as the TLS protocol is widely used as a replacement for SSL. But "SSL" is still used throughout Java, particularly the SSLContext that is used to create a secure connection using either SSL or TLS. 

The [ssl-project example project](https://github.com/marklogic-community/ml-gradle/tree/master/examples/ssl-project) shows an example of how this works - here are the moving parts:

- A [certificate template config file](https://github.com/marklogic-community/ml-gradle/tree/master/examples/ssl-project/src/main/ml-config/security/certificate-templates) defines the template configuration.
- The [REST API server file](https://github.com/marklogic-community/ml-gradle/blob/master/examples/ssl-project/src/main/ml-config/servers/rest-api-server.json) includes a reference to the SSL certificate template (see [[Referring to a resource by its ID]] for how this ID reference works).
- The [build.gradle](https://github.com/marklogic-community/ml-gradle/blob/master/examples/ssl-project/build.gradle) file adds an instance of GenerateTemporaryCertificateCommand to the mlDeploy task. This temporary certificate is then used by the REST API server (the management API offers other options for generating real certificates). Without generating this certificate, the REST API server won't be able to accept HTTP or HTTPS connections.
- [gradle.properties](https://github.com/marklogic-community/ml-gradle/blob/master/examples/ssl-project/gradle.properties) includes mlSimpleSsl=true. This tells ml-gradle to use a very basic SSLContext and SSLHostnameVerifier (basic in that they do no validation) when loading modules into a REST API server.

Note that if you've enabled SSL on the App-Services server (which defaults to port 8000), you'll also need to add `mlAppServicesSimpleSsl=true` for a "trust everything" approach. 

## Selecting the SSLContext protocol

Starting in 3.16.0, the default protocol is TLSv1.2. You can override this by setting the mlSimpleSsl and/or mlAppServicesSimpleSsl properties to any value besides "true" or "false". 

## Using your JVM's default keystore

Starting in 3.17.0, you can set mlRestUseDefaultKeystore=true and mlAppServicesUseDefaultKeystore=true so that your JVM's default keystore is used for trusting certificates (as opposed to the "trust everything" approach employed by mlSimpleSsl and mlAppServicesSimpleSsl). See the [[Property Reference]] for additional properties that you can configure when using this approach. 

## Customizing the SSL objects

Instead of using mlSimpleSsl, you can always configure your own SSLContext and SSLHostnameVerifier. The [AppConfig](https://github.com/marklogic-community/ml-app-deployer/blob/master/src/main/java/com/marklogic/appdeployer/AppConfig.java) instance that is stored under the key "mlAppConfig" by ml-gradle has properties named "restSslContext" and "restSslHostnameVerifier" for these objects. You can set these to anything in your build.gradle file - here's a pseudocode example:

    ext {
      def mySSLContext = write any Groovy code you want to create your own SSLContext
      def mySSLHostnameVerifier = write any Groovy code you want to create your own SSLHostnameVerifier
      def myTrustManager = write any Groovy code you want to create your own X509TrustManager

      mlAppConfig.restSslContext = mySSLContext
      mlAppConfig.restSslHostnameVerifier = mySSLHostnameVerifier
      mlAppConfig.restTrustManager = myTrustManager // Only supported starting in ml-gradle 3.8.3
    }

Note that SSLHostnameVerifier is a [MarkLogic Java Client class](http://docs.marklogic.com/javadoc/client/com/marklogic/client/DatabaseClientFactory.SSLHostnameVerifier.html). It includes a few built-in implementations that may suffice for you. 

As of version 3.0.0, you can also manually configure the SSL components for a connection to the App-Services server:

    ext {
      mlAppConfig.appServicesSslContext = mySSLContext
      mlAppConfig.appServicesSslHostnameVerifier = mlSSLHostnameVerifier
      mlAppConfig.appServicesTrustManager = myTrustManager // Only supported starting in ml-gradle 3.8.3
    }