_**Introduction:**_

* In Jenkins, a pipeline is a collection of events or jobs which are interlinked with one another in a sequence.
* It is a combination of plugins that support the integration and implementation of continuous delivery pipelines using Jenkins.
* In other words, a Jenkins Pipeline is a collection of jobs or events that brings the software from version control into the hands of the end users by using automation tools. It is used to incorporate continuous delivery in our software development workflow.

_**Why we need Jenkins pipeline**_

* Jenkins pipeline is implemented as a code which allows multiple users to edit and execute the pipeline process.
* Pipelines are robust. So if your server undergoes an unforeseen restart, the pipeline will be automatically resumed.
* You can pause the pipeline process and make it wait to resume until there is an input from the user.
* Jenkins Pipelines support big projects. You can run multiple jobs, and even use pipelines in a loop.

_**Jenkins Pipeline Concepts**_	
					
`**Pipeline**`-----The pipeline is a set of instructions given in the form of code for continuous delivery and consists of instructions needed for the entire build process.

`**Node**`----- The machine on which Jenkins runs is called a node. A node block is mainly used in scripted pipeline syntax.

`**Stage**`----- A stage block contains a series of steps in a pipeline. That is, the build, test, and deploy processes all come together in a stage. Generally, a stage block is used to visualize the Jenkins pipeline process.

_**Where we have used:**_

We have used Jenkins pipeline for the below process

* [ CBO server build pipeline](https://github.com/ganeshjarugu/Ganesht/wiki/Test-jenkins)

* Migration pipeline

* New store build pipeline

* DR pipeline

* Rollback
