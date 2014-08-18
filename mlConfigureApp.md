The purpose of this task is to use the Client REST API to "configure" an installed application (the term "configure" was chosen based on the /v1/config URI path) by loading files from one or more directories. This task is implemented by ConfigureAppTask.groovy, and it's registered by MarkLogicPlugin. This work of loading modules is handled by the RestApiConfigurer class found in the ml-java module. See the page "How modules are loaded" for more information. 

By default, this task looks in the src/main/xqy directory for modules to load via the MarkLogic Service Extension REST API. This can be customized in the build.gradle file by modifying the "configPaths" property in "mlAppConfig" (an instance of AppConfig added by MarkLogicPlugin). For example, a project may have both application modules and test modules that need to be loaded for testing purposes. The build.gradle for such a project would have the following script:

    ext {
      mlAppConfig {
        configPaths = ["src/main/xqy", "src/test/xqy"]
      }
    }

