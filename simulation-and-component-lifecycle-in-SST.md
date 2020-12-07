# simulation lifecycle

1. Birth
   * Create graph of components using Python configuration file
   * Partition graph and assign components to MPI ranks
   * Instantiate components
   * Connect components via links
   * Initialize components using their init() functions
   * Setup components using their setup() functions
1. Life
   * Send events
   * Manage clock and event handlers
1. Death
   * Finalize components using their finish() functions
   * Output statistics
   * Cleanup simulation, delete components

Description from [slide 19](https://www.osti.gov/servlets/purl/1506211)

# component lifecycle in SST

1. Pre-construction: define and partition components
1. Construction: call component constructors and parse parameters
1. initialize
   * Components send “init” events to each other over links. Discover neighbors, negotiate parameters, initialize data structures, etc.
   * Multiple rounds of communication until no more “init” events are sent
1. setup
   * Each component does its final setup and schedules initial events
1. run
   * Actual simulation (time begins)
   * Continues until a set time, or all components agree to finish
1. finalize
   * Simulation complete
   * Write statistics, free memory

from [slide 20](https://www.osti.gov/servlets/purl/1506211)