See the writeup on [[Merging database packages]] - this is nearly identical, except for the following:

1. This is implemented by MergeHttpServerPackagesTask
1. The default HTTP package file is "default-http-server.xml"
1. The XSL is "http-server-transform.xml"

You can configure the server package files to be used like this:

    ext {
      mlAppConfig {
        httpServerPackageFilePaths = ["package1.xml", "package2.xml"]
      }
    }

One other note - if you intend to customize your HTTP server, you'll almost always needs to ensure that "mlUpdateHttpServers" is invoked as part of your deployment process. The REST API for creating REST API servers doesn't allow for a package file to be specified. Thus, you'll normally have the following sequence:

1. Create a REST API server
1. Create a merged HTTP server package file (via this task)
1. Upload the merged package file and re-install your MarkLogic package (via mlUpdateHttpServers)

Adding mlUpdateHttpServers to mlDeploy can be done via the mlPostDeploy hook:

    mlPostDeploy.dependsOn mlUpdateHttpServers
