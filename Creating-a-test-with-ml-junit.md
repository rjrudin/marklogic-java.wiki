The easiest way to get started writing tests with ml-junit is to write one that uses some of the out-of-the-box endpoints provided by a MarkLogic REST API instance. In fact, we'll use the MarkLogic Java API - specifically, a DatabaseClient instance - to load documents and then run searches against them. You can [check the MarkLogic docs](http://docs.marklogic.com/guide/rest-dev/intro#id_97899) for help with setting up a basic REST API instance.

For this sample, I'll assume you have MarkLogic deployed on localhost and your REST API server port is 8010. I'll also assume a username/password combo of admin/admin. 

TODO - will update this to reference sample-project, where we can have actual JUnit tests that show how things work instead of just writing about it. 