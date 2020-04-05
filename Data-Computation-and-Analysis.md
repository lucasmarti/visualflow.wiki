## The Main Algorithm
The Data Computation or Simulation of a Compartment Model is an iterative process (see Algorithm 3). The first task is to initialize each compartment with its starting value. Then the model is simulated step by step. The
compartment values of step si
, the parameters and the equations are used
to compute the compartment values for step si+1. The compartment values
for s0 are the initial values. To do the computation correctly all compartments have to be computed for the current step before the current values
are updated.

[[images/Algorithm 3.png]]