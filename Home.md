Welcome to the Sigil2 wiki!
Sigil2 comes from Drexel University's *VLSI & Architecture Lab*, headed by **Dr. Baris Taskin** and in collaboration with Tufts University's **Dr. Mark Hempstead**.

The goal of Sigil2 is modular application analysis.  It was formed from the need to support multiple projects that study application traces, aimed at data-driven architecture design. This has included early hardware accelerator co-design \[[1]\], as well as uncore design space exploration with multi-threaded workloads \[[2]\]\[[3]\].   

Sigil2 is not interested in instrumenting the behavior of an application, but instead aims to classify events in the application and present those events for further analysis. In this way, Sigil2 does not require that each researcher have an in depth understanding of the binary instrumentation tools. Instead the users only require a basic knowledge of programming (Sigil2 is written in C++ except when it needs to interface with instrumentation tools).

This wiki is a starting point for users interested in developing analysis tools with Sigil2, and for users interested in extending Sigil2 support.

### Available Instrumentation Frontends
| BI tool         | Version Support  |
| --------------- | ---------------- |
| [Valgrind]      | 3.11.0           |
| [DynamoRIO]     | planned          |
| [Contech]       | planned          |
| [GPU Ocelot]    | exploratory      |


### Application Support
Application libraries and paradigms are supported on a per-frontend basis. See the wiki page for each instrumentation frontend.

### Why call it: Sigil2?
The initial incarnation of [Sigil](https://github.com/snilakan/Sigil) was developed by **Dr. Siddharth Nilakantan** for his research into software-hardware co-design \[[1]\]. He named it after Sigil, [a city in Planescape: Torment](http://torment.wikia.com/wiki/Sigil).  He also pronounced it "sih-gull". The current maintainer and developer of Sigil2, [Michael Lui](https://github.com/mdlui), has kept the name and pronunciation for historical purposes. However, all of the underlying code and infrastructure has been rewritten and enhanced.


 *** 
  
  
\[[1]\]S.  Nilakantan and M.  Hempstead, "*Platform-independent analysis of function-level communication in workloads*", 2013 IEEE International Symposium on Workload Characterization (IISWC), pp. 196 - 206, 2013.

\[[2]\]S.  Nilakantan, K.  Sangaiah, A.  More, G.  Salvadory, B.  Taskin and M.  Hempstead, "*Synchrotrace: synchronization-aware architecture-agnostic traces for light-weight multicore simulation*", 2015 IEEE International Symposium on Performance Analysis of Systems and Software (ISPASS), pp. 278 - 287, 2015.

\[[3]\]K.  Sangaiah, M.  Hempstead and B.  Taskin, "*Uncore RPD: Rapid design space exploration of the uncore via regression modeling*", 2015 IEEE/ACM International Conference on Computer-Aided Design (ICCAD), pp. 365 - 372, 2015.

[1]: http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6704685
[2]: http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=7095813
[3]: http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=7372593
[Valgrind]: http://valgrind.org/
[DynamoRIO]: http://www.dynamorio.org/
[Contech]: http://bprail.github.io/contech/
[GPU Ocelot]: http://gpuocelot.gatech.edu/