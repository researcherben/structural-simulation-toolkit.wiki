# Origin of SST

SST started out a graduate school project for the original author. He needed a simulator, but he found that existing simulators were specialized one-off efforts and were not interoperable.

The original SST project was simulation of processing and memory using a frontend-backend design. The scope of the simulation expanded to include networking, with the target architecture being a Cray XMT. SST was serial and not generic. The scale of simulation was limited. 

A second developer advocated for a more generalized approach (e.g., networking support). To better re-use the existing simulator code and parallelize the code, the design of SST was transitioned from a frontend-backend design to a framework. 

The push for new features came from scope creep -- "what else can we use this simulator for?"

### SST 2.0

A significant change occurred when 1 year of funding for 3 people was secured. This enabled a rewrite of the codebase to SST 2.0 from scratch. This enabled the separation of sst-core and sst-elements. 

Parallel simulation capability was added in SST 2.0. Multiple prototypes were created to explore how threading and MPI should work. The MPI version was actually slower than the serial version, but the trade-off was that the MPI could be parallelized so the speed could be recouped (as well as better scalability). 

Initially SST 2.0 supported checkpoint restart capability. This was removed in later versions because it was unused.

SST 2.0 initially used the Boost MPI library. While this was good for performance, it made SST beholden to external changes. The lesson learned was that dependencies should be intentionally picked for strategic reasons. In that decision, factor in the cost of maintenance associated with internal code. If possible, make external dependencies optional. 

The SST simulator lifecycle evolved from 3 stages to 4 and then 5. 

Another lesson learned was that expectations about C++ need to be made explicit. Decide which platforms are supported. What is the essential baseline?

Talking with other teams facilitated more robust interfaces. External users force stability of interfaces. 

### input mechanism

Prior to Python specification of the component-link graph, SST used XML files. That was IO bound. The XML interface was found to be inadequate, so an SST developer introduced Python as an input specification. That initial effort required a rewrite by another developer. 

### origin of sst-elements and sst-core
There is a Sandia National Lab in [Albuquerque, New Mexico](https://www.sandia.gov/locations/visiting_albuquerque/index.html) and a Sandia National Lab in [Livermore, California](https://www.sandia.gov/locations/livermore_california.html). 

[sst-elements](https://github.com/sstsimulator/sst-elements) is from Sandia@New Mexico and [sst-macro](https://github.com/sstsimulator/sst-macro) is from Sandia@California. 

sst-macro was originally called [ArchSim](https://ieeexplore.ieee.org/document/5949414). The [sst-core](https://github.com/sstsimulator/sst-core) was merged for the two projects.