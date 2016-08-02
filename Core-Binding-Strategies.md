This document details the different core binding strategies supported in CUTS.
CUTS can bind tasks responsible for handling events to different cores in 
a multi-core environment. For example, it is possible to bind the threads
in a single component to one or more cores. It is also possible to bind specific
ports is a component to one or more cores. In the latter example, it is also 
possible configure the number of threads responsible for handling events received
on the port. Each strategy is designed to allow developers maximal control and
configuration of how components behave and perform.

## Process/Container

### Purpose

Core binding at the process/container level binds all components deployed to
a collocation group to the same set of cores. In terms of implementation
details, the collocation group core bindings have side-effects on the Locality 
Manager in DAnCE.
 
### Usage

1. In the PICML deployment model, switch to the `DeploymentProperties` aspect.
2. Attach a `SimpleProperty` model element of type `String` to the `CollocationGroup` of interest. 
3. Set the name of the `SimpleProperty` to `CPUAffinity`.
4. Set the value of the property to a comma-separated list of the CPUs where
the CPU numbers start at 0. For example, valid values for the list of a 64-core
machine is [0,63]. A list of 0,4,7 will bind the `CollocationGroup` to core0, core4, 
and core7, respectively.

## Port

### Purpose

Core binding at the port level binds an individual input port in a component to 
a single core, or a set of cores. This functionality is not inherently supported
in component-based design because an event is typically handled by the same thread
as it passes through the different levels of the middleware as it makes it way to 
the application-level. The benefit of port-level binding is it allows
system designers to segment component traffic so that its input ports have dedicated
resources for processing events. For example, if a single port on a component is
known to receive a large number of events when compared to its other ports, then
a reasonable design decision is to dedicate the port its own processing resources.

### Usage

1. In the `ComponentAssembly` model, switch to the `AssemblyProperties` aspect.
2. Attach a `SimpleProperty` model element of type `String` directly to the `Component` of interest. 
3. Set the name of the `SimpleProperty` to `CUTS.PortConfig`.
4. Set the value of the property to file path (see below for details on the file's content).

### CUTS.PortConfig File

This file defines how to configure each input port in a component. If a port does not 
have a configuration, it then uses the default configuration as specified in the
file. If no default is present in the file, it will use the default configuration for the architecture. The format of
the file is similar to a Java properties file where each line defines a 
configuration value.

```
# default configuration
@default.thread_count=[N]
@default.cores=[comma-separated list]

# port configuration
[name].thread_count=N
[name].cores=[comma-separated list]
```
