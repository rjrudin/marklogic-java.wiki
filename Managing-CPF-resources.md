ml-gradle provides [several tasks](https://github.com/rjrudin/marklogic-java/tree/master/ml-gradle/src/main/groovy/com/marklogic/gradle/task/cpf) for managing CPF resources. These tasks allow you to perform the steps necessary for utilizing CPF:

1. Creating a domain
1. Creating a domain configuration
1. Inserting a pipeline

Let's first look at setting up CPF to support MarkLogic Alerting. We first need to [create a domain](http://docs.marklogic.com/dom:create) for documents that may generate alerts. Let's do that for the "sample" collection:

    task createRevisionDomain(type: com.marklogic.gradle.task.cpf.CreateDomainTask) {
      domainName = "sample"
      domainDescription = "The sample collection"
      scope = "collection"
      scopeUri = "revision"
    }

Next, we need to [create a domain configuration](http://docs.marklogic.com/dom:configuration-create). We'll use our sample domain as the default domain:

    task createRevisionDomainConfiguration(type: com.marklogic.gradle.task.cpf.CreateDomainConfigurationTask) {
      restartUser = mlAppConfig.username
      defaultDomainName = "sample"
    }

Note that in this case, we reuse the username defined in mlAppConfig. You can of course customize this to be any MarkLogic username. Also, this task sets a couple default properties. It assumes that the evaluation context is a modules database named after the mlAppConfig.name property - e.g. if the name of your application is "myapp", then it assumes the modules database is "myapp-modules". It also sets default permissions 
