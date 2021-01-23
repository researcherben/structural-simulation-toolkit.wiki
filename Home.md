The purpose of SST is to provide a framework for discrete event simulation (DES). 

See [a list of resources](https://github.com/researcherben/structural-simulation-toolkit/wiki/A-curated-list-of-SST-resources) for SST

# suggested aspects to include in SST documentation

Do not assume novices understand DES. Provide links to references. 
* https://en.wikipedia.org/wiki/Discrete-event_simulation
   * https://www.southampton.ac.uk/~mb1a10/sim/Discrete_Event.pdf
* https://en.wikipedia.org/wiki/DEVS
   * "Formal Framework for Discrete-Event Simulation" https://hal.archives-ouvertes.fr/hal-01562929/document
* "Practical Process Simulation: Using Object-Oriented Techniques and C++" by Jose M. Garrido (Artech House, 1999)
* "Theory Of Modeling And Simulation" by Bernard P. Zeigler, Alexandre Muzy, and Ermesto Kofman. 3rd Ed. Academic Press, 2018.

Domains that share the DES label but are not in scope for SST because they feature person-in-the-loop: [hospital simulations](https://www.ncbi.nlm.nih.gov/books/NBK293948/) and military training in aviation.

## Alternative DES frameworks and how SST is different

SST as a framework for DES simulators is not focused on a specific problem or domain. Also, SST supports distributed computation using MPI.

Other DES software:
* Python - https://en.wikipedia.org/wiki/SimPy and https://www.researchgate.net/publication/322949363_Discrete_Event_Simulation_It's_Easy_with_SimPy
* R - https://rdrr.io/cran/simmer/
* https://www.nsnam.org/docs/models/html/distributed.html

See also https://en.wikipedia.org/wiki/List_of_discrete_event_simulation_software

## SST-specific capabilities to include in documentation
* how to run SST inside container (Docker, Singularity). _Available in this repo_
* how to use MPI with SST. _Available in this repo_
* how to integrate Python functions with C++. _In progress in this repo_

## DES-specific jargon vs SST-specific jargon

DES-specific jargon
* A "referent" is the thing being simulated.


SST-specific jargon
* components are connected to other components via links
* components are connected to a link via a port
* composition of components and links is implemented in a "project driver file"
* a "project driver file" is a Python file that specifies the links and components used in a simulation
* Messages transmitted among components in SST are labeled as "events". 
* events are transmitted between components via links 
* each component in SST is assigned a clock rate.  On each clock tick, the clock event handler is called.

The components can exchange messages every clock step, and execute an action as appropriate

## Suggested tutorials for discrete event simulation (DES)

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
