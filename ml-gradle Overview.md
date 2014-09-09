What is Gradle?
===============

Gradle is a standard build tool that is used for building and deploying primarily Java applications, but it can be used for any codebase. The full user guide for Gradle is available at http://www.gradle.org/docs/current/userguide/userguide.html. 

This Wiki assumes a general understanding of the following topics.

- [General Understanding of Gradle](http://www.gradle.org/docs/current/userguide/tutorial_using_tasks.html "")
- Understands the MarkLogic Package API
- Understands adding MarkLogic REST API Extensions

ml-gradle
=========
MarkLogic's integration with Gradle is provided via the ml-gradle plugin. This [gradle plugin ](http://www.gradle.org/plugins "") provides an automated way to make HTTP calls to the MarkLogic REST API services, particularly the [packaging API](http://docs.marklogic.com/REST/packaging ""). If you are unfamiliar with these set of MarkLogic REST interfaces, then refer to the MarkLogic documentation.

Using ml-gradle
---------------
The ml-gradle plugin is included in a Gradle build file - build.gradle - via the following code:

    buildscript {
      repositories {
        mavenCentral()
        maven {url "http://developer.marklogic.com/maven2/"}
        maven {url "http://rjrudin.github.io/marklogic-java/releases"}
      }
      
      dependencies {
        classpath "com.marklogic:ml-gradle:0.3"
      }
    }
    
    apply plugin: 'ml-gradle'

This script tells Gradle to use the repositories listed above for resolving dependencies for the build script itself, and the one dependency is the ml-gradle plugin.

Applying the ml-gradle plugin results in the following occuring:

1. Several tasks are registered in the Gradle project, each with "ml" as the prefix. You can run _gradle tasks_ to see a list of them. Each of these tasks has a page in this notebook to explain it further.
1. A gradle object instance of ManageConfig is added to the Gradle project under the key "mlManageConfig". This can be modified via an ext block in your build.gradle file (example below). ManageConfig provides properties for connecting to a MarkLogic REST API along with some paths for finding package files. 
1. A gradle object instance of AppConfig is added to the Gradle project under the key "mlAppConfig". This object provides properties for the host and ports of the servers that are created. This config can differ from what's provided in ManageConfig - for example, you may have one username/password for connecting to the Manage REST API, and then another userame/password for connecting to the Client REST API.

The ManageConfig and AppConfig objects can be configured via a Gradle ext block as shown below:

    ext {
      mlUsername = "admin"
      mlPassword = "admin"

      mlAppConfig {
        name = "changeme"
        host = "localhost"
        restPort = 8210
        xdbcPort = 8211
      }
    
      mlManageConfig {
        host = "localhost"
        httpServerFilePath = "build/merged-http-server.xml"
      }
    }
