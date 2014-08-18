The purpose of this task is to take each of the dependencies declared in the "mlRestApi" configuration and unzip them to build directories that are then included in the list of directories configured by "mlConfigureApp". This task is implemented by PrepareRestApiDependenciesTask.groovy and is registered under "mlPrepareRestApiDependencies" by MarkLogicPlugin.

This task is very handy when you have dependencies on packages that contain XQuery code that is intended to be installed via the REST API, just like the XQuery code in your project. You typically won't run this task directly (though you're free to do so; it doesn't actually install anything, it just prepares the dependencies for installation). This task is usually executed via mlConfigureApp, which depends on it. Note that if you don't have any mlRestApi dependencies declared, then this task won't do anything.

One thing to be aware of - since mlConfigureApp expects to find directories to configure in the "configPaths" list property of "mlAppConfig", this task will add directories to that list. 

Here's a sample of an mlRestApi dependency:

    dependencies {
      mlRestApi "com.marklogic:sample:1.0"
    }