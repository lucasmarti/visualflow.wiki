# Introduction
## Compartment Models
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

