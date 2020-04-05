## The Main Algorithm
The Data Computation or Simulation of a Compartment Model is an iterative process (see Algorithm 3). The first task is to initialize each compartment with its starting value. Then the model is simulated step by step. The
compartment values of step si
, the parameters and the equations are used
to compute the compartment values for step si+1. The compartment values
for s0 are the initial values. To do the computation correctly all compartments have to be computed for the current step before the current values
are updated.

[[images/Algorithm 3.png]]

**Steps and Runs:** The value STEPS means the number of iterations. So a
simulation with n steps has n + 1 values in each compartment at the end.
This process of n iterations is called a run.
In a computation with multiple runs the initial values are always the same.

**Deterministic and Stochastic Computation:** The main algorithm is the
same for both types of simulation. They only differ insofar as the type of
parameter they use. The choice of the parameter type is done in the model
building process.
For a stochastic parameter a random number generator is needed. The
random numbers have to follow a normal distribution. Visual Flow uses
Colt for this purpose. Colt is an open source java library for scientific computing. It was developed at the CERN labs in Geneva [col].

**Precision:** The precision requires the results to be rounded somewhere.
This is done at each step. The nextvalue = currentvalue + delta is rounded
to the defined number of digits.

## Data Analysis
The data analyses are the second last task in the processing pipeline. They
are done after the computation of the last run. Visual Flow only performs
analyses for multi run computations.
### Mean Value
The mean value computes a data line that indicates the mean development
of all the runs

x¯ =
1
n
n
∑
i=1
xi
