This task is implemented by UpdateHttpServerTask.groovy, and it is registered by MarkLogicPlugin. 

This task is useful for when you want to modify the HTTP server that's created when mlInstallApp creates a new REST API server. Some common reasons for modifying it:

1. You want to specify a different rewriter or error handler
1. You want to specify a default user

Unlike mlUpdateContentDatabases, which you may run somewhat frequently as you're making changes to your database configuration, you probably will not this task directly very often. Instead, it's more likely that you'll include this in the "doLast" block of a "deploy task". That's because you can't control the HTTP server configuration when mlInstallApp is creating a REST API server, and thus, you'll need to modify it after you've installed. 

For example, if you wish to provide a custom rewriter, a typical deploy task would have the following process:

1. Use InstallAppTask to install the application.
1. Use InstallAssetTask to load the custom rewriter into the modules database.
1. Use this task to update the HTTP server package (note that the rewriter must be in the modules database before you do this; otherwise, the REST API will throw an error).

The Gradle script for this process would look like this:

    task deploy (type: com.marklogic.gradle.task.manage.InstallAppTask) {
      doLast {
        tasks.installRewriter.execute()
        tasks.mlUpdateHttpServers.execute()
        tasks.mlConfigureApp.execute()
      }
    }

This task looks for the HTTP server package file based on the value of the "httpServerFilePath" property in ManageConfig. If you're using mlMergeHttpServerPackages, you may want to set this to a file in the build directory so that the merged file is not version-controlled:

    ext {
      mlManageConfig {
        httpServerFilePath = "build/merged-http-server.xml"
      }
    }