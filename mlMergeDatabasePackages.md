This task is implemented by MergeDatabasePackagesTask.groovy, and it is registered by MarkLogicPlugin. 

The purpose of this task is to merge two or more database package files together. This provides an easy way of sharing package files and avoiding duplication between them. 

This task requires a list of file paths to be provided. It then uses "default-content-database.xml" as a starting point, and then uses "content-database-transform.xsl" to merge in each of the packages at the given file paths. Since this task is registered by MarkLogicPlugin, you can configure it in the following manner:

    mlMergeDatabasePackages.mergePackageFilePaths = ["src/main/xqy/packages/content-database.xml", "src/test/xqy/packages/content-database.xml"]

This task will produce the merged build file at the location specified within ManageConfig for contentDatabaseFilePath. It's often useful to store the merged build file in your /build directory, since that's not version-controlled. So you'd have the following config in your build.gradle file:

    ext {
      mlManageConfig {
        contentDatabaseFilePath = "build/merged-content-database.xml"
      }
    }
    
You typically won't invoke this task directly - that's because all it does is produce a merged file. Instead, you'll want other tasks to depend on this task - e.g. any tasks that will install the database package. By default, MarkLogicPlugin makes mlUpdateContentDatabase and mlInstallApp depend on this task. If you have a "deploy" task, you'll want it to depend on this as well, and so you'll have the following in your build.gradle file:

    deploy.dependsOn mlMergeDatabasePackages

Modifying the XSL file
------------------
The XSL file - content-database-transform.xsl - is not 100% complete. Feel free to enhance it - it currently lives in the ml-gradle project, though it would make sense for it to move into ml-java. A test case exists for it, so if you do enhance it, enhance the test as well. 