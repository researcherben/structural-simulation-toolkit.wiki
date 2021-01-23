These do not exist for SST yet unless stated otherwise

Aggregation of examples that could be implemented using SST
* traffic signals, e.g., stop light
  * _why_: simple concepts in DES
  * _resources_: https://ieeexplore.ieee.org/document/6632548
* Dining Philosophers 
  * _why_: contention and concurrency
  * _resources_: https://www.mathworks.com/help/simevents/ug/dining-philosophers-problem.html
* buses, bus stops, routes, passengers. More generically, traffic flow
  * _why_: effects on schedule delay due to contention of limited resources (buses, road lanes, bus seats)
  * _resources_: https://www.google.com/search?q=bus+route+discrete+event+simulation
* elevators; carwash
  * _resources_: 
    * https://www.mathworks.com/videos/understanding-discrete-event-simulation-part-1-what-is-discrete-event-simulation--1494873178760.html
    * https://github.com/lpsmodsim/examples/tree/master/carWash
    * SimPy has a set of tutorials including carwash; see https://simpy.readthedocs.io/en/latest/examples/index.html
* Omnet has a tic-toc demo that builds in complexity; see https://docs.omnetpp.org/tutorials/tictoc/
* Assemblies of components. Example: cars on roads within a neighborhood, cars on roads between neighborhoods, cars on roads between cities and between states. 
  * _why_: introduce abstractions, ability to alter fidelity by swapping out a subgraph of component/links for a single component.
  * _example_: https://github.com/sstsimulator/sst-tutorials/blob/master/exercises/ex9/utils.py