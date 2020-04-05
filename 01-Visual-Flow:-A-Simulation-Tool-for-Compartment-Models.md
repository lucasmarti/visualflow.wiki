 # Compartment Models
A compartment model consists of compartments (represented as boxes)
and flows (represented as arrows). A compartment contains an amount
of something at a given time tx. In Figure 1.1, compartment U, for example,
represents the number of susceptible sheep. At the beginning of a simulation (t0) each compartment is initialized with a certain amount. This
amount changes during the simulation depending on the arrows connected
to the box.
There are two kinds of arrows. Incoming and outgoing. Incoming arrows
represent flows towards the compartment and outgoing arrows represent
flows leaving the compartment. So the changing of a compartments value
is the sum of all incoming arrows minus the sum of all outgoing arrows.

[[images/Figure 1.1.png]]>

Or,

[[images/Equation 1.1.png]]

As we can see in Figure 1.1 the flows depend on parameters and the compartments’ current values. Notice that the flows only depend on the models’
current state. The evolution of the model does not keep track of the past
but only the present! This is important for the mathematical formulation
and the computation of the model.
So when simulating a model we can evolve from a state si
to state si+1 by
computing for each compartment A, dA
dt and then adding this amount to the
current amount of A. This is called a simulation step. A simulation consists
of n steps. Notice that each compartment logs the values of the past steps
in a history.

# Mathematical Representation
Instead of using boxes and arrows we can formulate a compartment model
in a mathematical way. Thus it is helpful to have a clear definition of the
terms used and to define the scope of compartment models described in
this thesis.
### Definition 1 
A Compartment Model consists of a Set of Compartments C, a
Set of Equations E and a Set of Parameters P. C and E have at least one element.
Exactly one equation belongs to each compartment.
### Definition 2 
A Compartment has a name, a current value and a list of past
values. At the beginning the current value is the initial value.
### Definition 3 
An Equation is a expression of the form dX
dt = m where X is the
name of a compartment and m is a mathematical expression formed of: +, -, *, /,
exponentials, log, (, ), numbers, compartments and parameters.
### Definition 4 
A Parameter has a name and a value. There are constant and normal distributed parameters. Normal distributed parameters have a second value,
the standard deviation.

## Simulation
A Simulation is the process of computing a compartment model a certain
number of times. Depending on the type of parameter we can differentiate
between two kind of simulations: a _deterministic_ and a _stochastic_.

### Stochastic Simulation

In a stochastic simulation, however, the parameters don’t return the same
value all the time. They return a random value following a Normal Distribution (see Figure 1.2). So when a parameter p is initialized with 1.5 it may
return 1.44, 1.6, 1,56 or 1.52.
This allows a more realistic simulation for certain phenomenons. For example, the mean mortality rate of a population of sheep may be 3% per
year. But in an extremely cold winter it may rise up to 5%. When using
deterministic parameters we don’t pay attention to such phenomena.

[[images/Figure 1.2.png]]>

### Multiple Runs
A model can be computed multiple times (runs). When using stochastic
parameters the result differs each time. So when computing the model
multiple times (>100) with stochastic parameters a set of pseudo random
observations can be ”produced”. From this set you can then compute an
estimation of the mean value, the standard deviation and a 95% confidence
bound.

### Precision
A simulation can be computed with integer values. This is useful for small
populations to avoid fractions of individuals. For other simulations the
precision can be set to 0.1, 0.01, etc.

# Parameter Optimization
Parameter Optimization is a function that is often required when working
with models. The idea is to search for parameters in order to minimize or
maximize a given function. In the case of compartment model this may
be a function that measures the fit of a set of computed data to field data.
Although powerful numerical methods exist[PTVF93], it is still a very complex task that requires a competent knowledge of the field.