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

Why use ml-gradle?
=========
ml-gradle is a good fit for you and/or your team if:

1. You're using MarkLogic
1. You're already using Gradle, or you're using Ant or Maven and are interested in shifting to Gradle (there are many comparisons of these tools on the Internet; I'll just say I recommend making this shift)
1. You're a Java development team that can utilize a lot of the Java-focused features of Gradle

Really, from a high level, if you're using MarkLogic and Java, then ml-gradle is probably a good fit for you. And if you're not using one of those, then ml-gradle is probably not a good fit for you - I recommend instead starting with the [Roxy deployer](https://github.com/marklogic/roxy) for managing how you configure MarkLogic and deploy applications to it. 

Getting started with ml-gradle
---------------
The best way to get started is to clone this repository and examine the build.gradle file in the sample-project directory. This is intended to show all the different features of ml-gradle, with comments explaining each one. 

To deploy the sample-project application, just do the following (assuming you've cloned the repository already):

1. cd sample-project
1. gradle mlDeploy
