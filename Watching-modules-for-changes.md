In the sample-project module, the Gradle file has a "watch" task that uses JavaExec to invoke the ConfigurationFilesWatcher program. This program simply runs an infinite loop, and on each iteration, it calls "configure" on RestApiConfigurer on each directory that's passed in to it. See the page "How modules are loaded" for more information. 

This task is useful for when you want to make changes and quickly test them, and you're not running a JUnit test to do so. Examples of this include - making changes to web pages that call REST endpoints, or manually testing a REST endpoint via a browser or curl. This task checks for modified files every second, so once you've created/modified a file, it's guaranteed to be loaded within less than 2 seconds. 

Below is an example of how this task can be configured. Note how it uses mlAppConfig properties (the instance of AppConfig added to the Gradle project by MarkLogicPlugin) to avoid duplication of configuration:

    task watch (type: JavaExec, dependsOn: 'classes') {
      main = 'com.marklogic.client.configurer.ml7.ConfigurationFilesWatcher'
      classpath = sourceSets.main.runtimeClasspath
      args 'src/main/xqy', mlHost, mlAppConfig.restPort, mlAppConfig.username, mlAppConfig.password
    }

