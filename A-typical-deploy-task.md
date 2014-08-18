The "mlInstallApp" and "mlConfigureApp" tasks can be combined into a single "deploy" task. At a high-level, the term "deploy" means:

1. Install app servers, databases, and forests in MarkLogic using the REST API.
1. Configure the application using the REST API, where "configure" typically involves loading modules, search options, transforms, and resource extensions. 

In addition, an application may need to perform some steps before configuring the application, such as creating users or modifying the HTTP server package for the REST API server. 

Because the deploy task almost always starts with installing the application, the deploy task is usually an instance of InstallAppTask. See the page on "mlInstallApp" for information on how an application is installed.

What happens next is dependent on the application. The "what happens next" is usually defined in a Gradle doLast block on the task. This often will involve executing one or more tasks explicitly (something that the Gradle team has said is not officially supported, which is odd). And this will usually involve invoking "mlConfigureApp" (see the page for that task for more information).

One common pattern is to use the doLast block in the deploy task to install a custom rewriter, and then call "mlUpdateHttpServers" to apply a custom HTTP server package that uses that rewriter. This is an easy way of overriding how a REST API rewriter normally works. Here's an example of that script:

    task deploy (type: com.marklogic.gradle.task.manage.InstallAppTask) {
      doLast {
        tasks.installRewriter.execute()
        tasks.mlUpdateHttpServers.execute()
        tasks.mlConfigureApp.execute()
      }
    }
    
    task installRewriter (type: com.marklogic.gradle.task.client.service.InstallAssetTask) {
      assetPath = "src/main/xqy/ext/sample/rest-api/rewriter.xqy"
      urlPath = "sample/rest-api/rewriter.xqy"
      requestContentType = "application/xquery"
    }

Other use cases for the doLast block are:

1. Creating and removing users, amps, roles, etc. (all of these things should be doable via the REST API in ML 8)
1. Calling REST resources to perform additional processing, presumably based on modules that have been installed already