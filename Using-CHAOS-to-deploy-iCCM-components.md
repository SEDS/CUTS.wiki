== Introduction

CHAOS is a framework that allows you to deploy heterogenous component-based distributed systems. CHAOS allows developers to select a different distributed middleware for each port of a component without the need to change the application logic. 

== Usage

CHAOS is designed to work with existing iCCM projects. Doing so, however, requires minimal changes to avoid symbol clashes. The changes pertain to any project needed to compile a component servant as CHAOS is not concerned with the component's implementation.

1. Using the [HelloWorld example](https://github.com/SEDS/CUTS/tree/master/examples/iccm/HelloWorld/chaos), we copied all the files from [iCCM TAO](https://github.com/SEDS/CUTS/tree/master/examples/iccm/HelloWorld/tao) example to the `tao` directory. 

2. Next, we removed all projects that are not related to compiling the component servants, including the component implementation projects.

3. We then add `TAO_` prefix to each project name and artifact definition (i.e., sharedname, libs, etc.) in the `tao` directory. This ensures we do not have any symbol clashes when CHAOS dynamically loads the library.

4. We then generate the workspace and compile the project. If done correctly, then the `/libs` directory will have the component implementation, chaos component servant, and the component servant for tao, or any other architecture you want to deploy with CHAOS.

 
