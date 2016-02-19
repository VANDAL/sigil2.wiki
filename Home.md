Welcome to the Sigil2 wiki!
Sigil2 comes from Drexel University's **VLSI & Architecture Lab**, headed by **Dr. Baris Taskin** and in collaboration with **Dr. Mark Hempstead**.

The goal of Sigil2 is modular application analysis.  It was formed from the need to support multiple projects that study application traces, aimed at data-driven architecture design. This has included early hardware acceleration co-design \[[1]\], as well as uncore design space exploration with multi-threaded workloads \[[2]\].   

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
Application libraries and paradigms listed as unsupported are being looked at, currently. Priority is based on user and research interest. 
 
| Thread Library  | Support          |
| --------------- | ---------------- |
| pthread         | partial support  |
| openMP          | partial support  |
| MPI             | unsupported      |
| cilk plus       | unsupported      |
| OpenCL          | unsupported      |
| CUDA            | unsupported      |

[1]: http://dpac.ece.drexel.edu/current-research-projects/sigil/
[2]: http://ece.drexel.edu/faculty/taskin/wiki/vlsilab/index.php/SynchroTrace
[Valgrind]: http://valgrind.org/
[DynamoRIO]: https://github.com/DynamoRIO/dynamorio
[Contech]: http://dl.acm.org/citation.cfm?id=2776893
[GPU Ocelot]: http://gpuocelot.gatech.edu/