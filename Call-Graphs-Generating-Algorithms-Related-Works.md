[1]
Graham, Susan L., Peter B. Kessler, and Marshall K. Mckusick. "Gprof: A call graph execution profiler." ACM Sigplan Notices. Vol. 17. No. 6. ACM, 1982.

@inproceedings{graham1982gprof,
  title={Gprof: A call graph execution profiler},
  author={Graham, Susan L and Kessler, Peter B and Mckusick, Marshall K},
  booktitle={ACM Sigplan Notices},
  volume={17},
  number={6},
  pages={120--126},
  year={1982},
  organization={ACM}
}

This article is about gprof, a tool that is used to measure the time-weights of functions and execution calls.  In this paper specifically, the authors discuss that there are two ways to create a call graph, statically and dynamically, and then they show that they implement a way to make sure that all functions and execution calls are accounted for by actually displaying all them on screen in a list format.  These calls in the list formats also have their time-weights.  Dynamically creating the call graph with this gprof tool only includes routines and arcs that are traversed by the profiled execution of the program.
The type of algorithm that the gprof tool uses is a topological numbering algorithm.  This algorithm ensures that the graph goes from the highest numbered nodes to the lowest number nodes.


[2]
Burke, Michael G., et al. "The Jalapeno dynamic optimizing compiler for Java." Proceedings of the ACM 1999 conference on Java Grande. ACM, 1999.

@inproceedings{burke1999jalapeno,
  title={The Jalapeno dynamic optimizing compiler for Java},
  author={Burke, Michael G and Choi, Jong-Deok and Fink, Stephen and Grove, David and Hind, Michael and Sarkar, Vivek and Serrano, Mauricio J and Sreedhar, Vugranam C and Srinivasan, Harini and Whaley, John},
  booktitle={Proceedings of the ACM 1999 conference on Java Grande},
  pages={129--141},
  year={1999},
  organization={ACM}
}

This article is about a new Virtual Machine that is used to optimize a Java compiler.  The interesting thing about the authors in this article is that they use a reverse topological order in order to process the methods in their call graphs.  For every method, they calculate the registers that the method uses in between procedures, which in turn is back propagated to the callers.


[3]
Joshi, Jyoti, Brendan Cleary, and Chris Exton. "Application of helix cone tree visualizations to dynamic call graph illustration." (2004).

@article{joshi2004application,
  title={Application of helix cone tree visualizations to dynamic call graph illustration},
  author={Joshi, Jyoti and Cleary, Brendan and Exton, Chris},
  year={2004}
}

This article showcases a tool that creates 3D dynamic call graphs for programs that are written in Java.  In order to achieve this, the authors of the paper used helix coned trees as a base to create the call graph.  These graphs are computed from the trace that contains the details about the runtime execution of the Java programs.  The 3D aspect of the call graph shows full range of all of the executions that took place when executing the Java program.  The paper emphasizes the limitations that are placed on 2D models that are usually used to implement call graphs.


[4]
Eichinger, Frank, Victor Pankratius, and Klemens Böhm. "Data mining for defects in multicore applications: an entropy‐based call‐graph technique." Concurrency and Computation: Practice and Experience 26.1 (2014): 1-20.

@article{eichinger2014data,
  title={Data mining for defects in multicore applications: an entropy-based call-graph technique},
  author={Eichinger, Frank and Pankratius, Victor and B{\"o}hm, Klemens},
  journal={Concurrency and Computation: Practice and Experience},
  volume={26},
  number={1},
  pages={1--20},
  year={2014},
  publisher={Wiley Online Library}
}

This paper discusses a technique to find defects in multithreaded programs by using dynamic call graphs to detect those defects.  The authors also discuss various different techniques used to create these call graphs.  For example, the reduced call graph representations compacts the call graph, leaving redundant method calls and methods out.  But in contrast, the unreduced call graph representations shows more details on threads and what methods that each of these threads call.  The technique used in this paper, however, is different from the named techniques that the authors say have pitfalls.  Their technique for creating the call graphs merges all of the nodes into one single node, but only when those nodes refer to the same method.  In this technique, they also include additional information in the edge weights.  The authors also mention about a tracing functionality in order to search through the methods and method calls.