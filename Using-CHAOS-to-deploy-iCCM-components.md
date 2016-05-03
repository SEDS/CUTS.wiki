## Introduction

CHAOS is a framework that allows you to deploy heterogenous component-based distributed systems. CHAOS allows developers to select a different distributed middleware for each port of a component without the need to change the application logic. 

## Usage

CHAOS is designed to work with existing iCCM projects. Doing so, however, requires minimal changes to avoid symbol clashes. The changes pertain to any project needed to compile a component servant as CHAOS is not concerned with the component's implementation.

1. Using the [HelloWorld example](https://github.com/SEDS/CUTS/tree/master/examples/iccm/HelloWorld/chaos), we copied all the files from [iCCM TAO](https://github.com/SEDS/CUTS/tree/master/examples/iccm/HelloWorld/tao) example to the `tao` directory. 

2. Next, we removed all projects that are not related to compiling the component servants, including the component implementation projects.

3. We then add `TAO_` prefix to each project name and artifact definition (i.e., sharedname, libs, etc.) in the `tao` directory. This ensures we do not have any symbol clashes when CHAOS dynamically loads the library.

4. We then generate the workspace and compile the project. If done correctly, then the `./libs` directory will have the component implementation, chaos component servant, and the component servant for tao, or any other architecture you want to deploy with CHAOS.

## Deployment Setup

The CHAOS servant expects the component instance to define a property named `CHAOSServantConfig`. This is not to be mistaken with an component attribute because they will appear the same way in the generated deployment file. If you are using CoSMIC, just attach a `Property` to the component instance with the name `CHAOSServantConfig`. The value of the property is the file that details the servants configuration.

### The CHAOS Servant Configuration

The CHAOS servant configuration is a file that defines what distributed middleware to use for a given port. The implementation for each port is taken from the servants we generated for the steps above. The format of the servant configuration is as follows:

```
servants:
  servant [alias] [module]:[entryPoint]

ports:
  port [consumes|emits|publishes] [chaosPortName] => [alias].[aliasPortName]
```

where:

* **alias:** Alias name for the distributed middleware-specific servant
* **module:** Shared library that contains the distributed middleware-specific servant
* **entryPoint:** Factory method for creating the distributed middleware-specific servant
* **chaosPortName:** Name of port on chaos component being mapped
* **aliasPortName:** Name of port on distributed middleware-specific servant being mapped

Here is an [example CHAOS servant configuration](https://github.com/SEDS/CUTS/blob/master/examples/iccm/HelloWorld/chaos/descriptors/HelloReceiver.cdf) from the HelloWord example:

```
servants:
  servant TaoHelloReceiver TAO_HelloWorld_Components_svnt:create_HelloReceiver_Servant

ports:
  port consumes greeting_ospl => TaoHelloReceiver.greeting
  port consumes greeting_ndds => TaoHelloReceiver.greeting
  port consumes greeting_tcpip => TaoHelloReceiver.greeting
```

In this example, each port in the CHAOS servant is mapped to the same port/technology in TAO. This is possible because the TAO servant only defines a single port that is of the same type of event. In reality, you want to map to the same port.

## Executing a CHAOS Deployment

You execute a CHAOS deployment the same way you execute a traditional iCCM deployment using the CHAOS locality configuration defined in `$CUTS_ROOT/bin/handlers`.