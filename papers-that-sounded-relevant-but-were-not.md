These DES lecture notes from "Foundations and Methods of stochastic simulation" are too academic and too high-level. 
http://users.iems.northwestern.edu/~nelsonb/IEMS435/Chapter1-2-3.pdf  
Chapter 9: Simulation for Research   
http://users.iems.northwestern.edu/~nelsonb/IEMS435/Chapter9.pdf



"The role of process abstraction in simulation"   
Fishwick, 1988  
https://ieeexplore.ieee.org/document/87052  
notes:  
Results building on Fishwick's 1986 PhD dissertation, a Lisp program that can dynamically alter the simulation fidelity.  
Range of fidelity is Petri nets to 3D animated scenes.


"Compositional modeling: finding the right model for the job"  
B. Falkenhainer, Kenneth D. Forbus  1991  
notes: focused on a query system that returns a model of the minimum fidelity to address the question.Probably motivated by limited compute power.   
Software written in Lisp  


"Parallel discrete event simulation"  
Fujimoto, 1990  
https://dl.acm.org/doi/10.1145/84537.84545  
notes: a good summary of the design choices/constraints facing developers of parallel DES. Not applicable to SST users and developers since the design choices have already been made and implemented in SST. 


"Graphs of models"  
Addanki et al, 1991  
https://www.sciencedirect.com/science/article/abs/pii/0004370291901106  
notes:  
scope = "systems that contain multiple models of physical phenomena"  
"a paradigm that can switch models when the current model is inadequate requires four abilities:  
(1) the ability to detect conflicts with experimental results,  
(2) the ability to determine which parameters to change in order to alleviate conflicts,  
(3) the ability to represent how changes in assumptions affect these parameters, and  
(4) the ability to use this knowledge in selecting the next model."  

"Each node in the graph is a model of domain knowledge."
"each edge specifies the effects of changing assumptions"

"Graph of models" is an expansion on   
["Reasoning About Assumptions in Graphs of Models"](https://www.qrg.northwestern.edu/papers/Files/qr-workshops/QR89/Addanki_1989_Reasoning_About_Assumptions.pdf)  
Sanjaya Addanki, Roberto Cremonini, J. Scott Penberthy 1989