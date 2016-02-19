## Valgrind
Sigil2 receives Valgrind events via a Valgrind tool, *Sigrind*. Sigrind is a modified version of Callgrind, making use of Callgrind's instrumentation infrastructure, and also its ability to detect function entries and exists. Cleanup of unused Callgrind functionality is on-going, however it does not affect Sigrind or Sigil2 functionality.

#### User Options to Sigrind

#### Application Support 
 
| Thread Library  | Support          |
| --------------- | ---------------- |
| pthread         | partial support  |
| openMP          | partial support  |
| MPI             | unsupported      |
| cilk plus       | unsupported      |
| OpenCL          | unsupported      |
| CUDA            | unsupported      |