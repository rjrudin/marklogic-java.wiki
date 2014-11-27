ml-gradle provides several tasks in the com.marklogic.gradle.task.security packaging for managing security resources - users, roles, and amps. No support exists yet for creating many of these via, for example, a single XML file; that support is planned for the future. Instead, these tasks are used by declaring new tasks in your build file that have a type of one of these tasks.

For example, you can create a user:

    `task createUser(type: com.marklogic.gradle.task.security.CreateUserTask) {`
      `username = "sample-user"`
      `userDescription = "This is a sample user"`
      `password = "password"`
      `roleNames = ["rest-admin", "rest-writer"]`
    `}`

And you can create a role:

`task createRole(type: com.marklogic.gradle.task.security.CreateRoleTask) {`
  `roleName = "sample-role"`
  `roleDescription = "This is a sample role that extends a couple pre-defined roles"`
  `roleNames = ["rest-writer", "rest-reader"]`
`}`

Note that both of these tasks must prefix their "description" property with "user" and "role" so as to avoid conflicting with the built-in "description" property on a Gradle task. 