# Origin of SST

SST started out a graduate school project for the original author. He needed a simulator, but he found that existing simulators were specialized one-off efforts and were not interoperable.

The initial goal of the original SST project was a framework for simulation of processing and memory. The scope of the framework grew to simulate MPI and networking, with the target architecture being a Cray XMT. SST was serial and not generic. The scale of simulation was limited. The push for new features came from scope creep.

### SST 2.0

A significant change occurred when 1 year of funding for 3 people was secured. This enabled a rewrite of the codebase to SST 2.0 from scratch. This enabled the separation of sst-core and sst-elements. 

Parallel simulation capability was added in SST 2.0. Multiple prototypes were created to explore how threading and MPI should work. 

Initially SST 2.0 supported checkpoint restart capability. This was removed in later versions because it was unused.

SST 2.0 initially used the Boost MPI library. While this was good for performance, it made SST beholden to external changes. The lesson learned was that dependencies should be intentionally picked for strategic reasons. In that decision, factor in the cost of maintenance associated with internal code. If possible, make external dependencies optional. 

Another lesson learned was that expectations about C++ need to be made explicit. Decide which platforms are supported. What is the essential baseline?

Talking with other teams facilitated more robust interfaces. 


# origin of sst-elements and sst-core
There is a Sandia National Lab in [Albuquerque, New Mexico](https://www.sandia.gov/locations/visiting_albuquerque/index.html) and a Sandia National Lab in [Livermore, California](https://www.sandia.gov/locations/livermore_california.html). 

[sst-elements](https://github.com/sstsimulator/sst-elements) is from Sandia@New Mexico and [sst-macro](https://github.com/sstsimulator/sst-macro) is from Sandia@California. 

sst-macro was originally called [ArchSim](https://ieeexplore.ieee.org/document/5949414). The [sst-core](https://github.com/sstsimulator/sst-core) was merged for the two projects.

# input mechanism

prior to Python specification of the component-link graph, SST used XML files. That was IO bound