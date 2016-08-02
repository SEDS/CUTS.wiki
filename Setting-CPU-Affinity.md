# Core Binding Strategies

CUTS allows developers to bind task that handles events to different cores on
in a multi-core environment. For example, it is possible to bind the threads
in a single component to one or more cores. It is also possible to bind specific
ports is a component to one or more cores. In the latter example, it is also possible
...

## Collocation Group

Currently, CUTS supports setting the CPU affinity for Collocation Groups, which will impact the Locality Manager it represents and the components that are associated with the group.

The property to use to set the CPU affinity for an item is a SimpleProperty of type String, named "CPUAffinity". The value should be a comma-separated list of the CPUs you would like the associated item to be able to run on. Valid CPU numbers start at 0, e.g. if you had a 64-core machine and you wanted something to run on the first and last cores, the value of CPUAffinity would be "0,63".

To set the CPU affinity for a Locality Manager, add a CPUAffinity property to the DeploymentProperties aspect of your DeploymentPlan and connect it to the CollocationGroup. 

## Ports
