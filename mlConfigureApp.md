The purpose of this task is to use the Client REST API to "configure" an installed application (the term "configure" was chosen based on the /v1/config URI path) by loading files from one or more directories.  

By default, this task looks in the src/main/xqy directory for modules to load via the MarkLogic Service Extension REST API. This can be customized in the build.gradle file by modifying the "configPaths" property in "mlAppConfig" (an instance of AppConfig added by MarkLogicPlugin). For example, the /obp project also has XQuery modules in the src/test/xqy directory. The build.gradle for that project has the following script to handle this scenario:

    ext {
      mlAppConfig {
        configPaths = ["src/main/xqy", "src/test/xqy"]
      }
    }

This task is implemented by ConfigureAppTask.groovy, and it's registered by MarkLogicPlugin. 

This work is handled by the RestApiConfigurer class found in the ml-java module. See the page "Understanding how modules are loaded" for more information. 



