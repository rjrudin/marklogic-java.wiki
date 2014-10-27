This is implemented by UninstallAppTask.groovy, and it's registered by MarkLogicPlugin.

This task uses the XDBC server installed by InstallPackagesTask to execute an XQuery statement that removes all of the app servers, databases, and forests installed by InstallPackagesTask. To make this all work, this task first assigns all of the app servers to the Documents database, thus allowing the underlying databases and forests to be deleted. App servers are also deleted last so that the server restart doesn't occur until the very end. 

Very important!
------------------
This task currently has an intermittent bug - the forest backing the content database is not always removed. If this happens, you won't be able to run mlInstallPackages or deploy - both will fail because the forest already exists. You'll have to manually delete this using the admin UI. 