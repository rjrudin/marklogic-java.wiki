The mlDeploy task combines several tasks together to perform a typical deployment process. Those tasks are:

* mlDeleteModuleTimestampsFile - gets rid of the properties file that keeps track of when modules were last loaded
* mlInstallPackages - installs the application packages
* mlLoadModules - loads all of the modules

It is common for a project to add a doLast block to this task to perform additional processing after the application has been installed. 

For example, if you're using a custom HTTP server package, it won't be applied in the above process - you'll need to call mlUpdateHttpServers. And as part of adding that package, you may want to set a default user. That user needs to exist already, so you'll need the user first. Here's an example of how that config could look (note that the create/remove user stuff will disappear once ML8 is released, as the ML8 Manage API will allow for creating these via XML/JSON files):

`mlDeploy.doLast {`
  `tasks.removeUser.execute()`
  `tasks.createUser.execute()`
  `tasks.mlUpdateHttpServers.execute()`
`}`

`task removeUser(type: com.marklogic.gradle.task.security.RemoveUsersTask) {`
  `usernames = ["sample-user"]`
`}`

`task createUser(type: com.marklogic.gradle.task.security.CreateUserTask) {`
  `username = "sample-user"`
  `description = "Just a sample of creating a new user"`
  `password = "password"`
  `roleNames = ["rest-admin"]`
`}`