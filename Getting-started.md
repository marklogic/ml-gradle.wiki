# Getting started with ml-gradle

To get started using ml-gradle, you should first [install Gradle](https://gradle.org/install), as ml-gradle is a Gradle plugin. 

Next, if you've never used Gradle, consider at least skimming through some of the following Gradle docs to get a little familiar with it:

- [Gradle overview](https://docs.gradle.org/3.4.1/userguide/overview.html)
- [Using Gradle from the command line](https://docs.gradle.org/3.4.1/userguide/tutorial_gradle_command_line.html)
- [Gradle build script basics](https://docs.gradle.org/3.4.1/userguide/tutorial_using_tasks.html)
- [How to write custom Gradle tasks](https://guides.gradle.org/writing-gradle-tasks/)

## Starting a new Gradle project with ml-gradle

To start a new project, Gradle provides an [init plugin](https://docs.gradle.org/3.4.1/userguide/build_init_plugin.html) that can stub out a variety of projects. But for this tutorial, we're going to start from scratch. 

First, let's make a new directory for our MarkLogic-based application (equivalent to a "project") and cd into it:

    mkdir myapp
    cd myapp

Next, use your favorite text editor to create a file named **build.gradle** with the following Groovy ([why Groovy?](https://docs.gradle.org/3.4.1/userguide/overview.html#sec:why_groovy)) code in it (spaces/tabs/newlines do not matter, you can format this however you wish, but what's below is customary for Groovy code):

    plugins { 
      id "com.marklogic.ml-gradle" version "2.6.0"
    }


