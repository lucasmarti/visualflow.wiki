# Introduction
In this Chapter the Visual Flow Model Language (VFML) will be introduced. It is designed to allow users to implement compartment models as
described in Chapter 1 in a simple and intuitive way. This way restrictions
from the underlaying grammar are reduced to what is absolutely necessary.
Each model is written in its own ASCII text file. The model is line oriented;
each line begins with a keyword indicating the type of instruction. To increase the readability of a file comment lines can be added.
A model file can be divide into two parts: the first describes the simulation settings and consists of seven compulsory lines (Model, Version, Output,
Runs, Steps, Precision, Type). The second part describes the model. It consists of three types of lines (Parameter, Compartment, Delta) that can occure
multiple times.
# The Language in Detail (A programming Tutorial)
In this section the VFML is specified in detail. This is done by implementing two simulation of the Simple SIR Model described in Appendix B. The
following subsections walk through the different parts of the model source
file and explain the meaning and syntax of each line.
## Simple SIR Model
The input, the Simple SIR Model, consists of three Parameters (µ, β, δ),
three Compartments (S, I,R), and the corresponding equations:
•
dS
dt = µ(S + I + R) − βIS − µS
•
dI
dt = βIS − µI − δI
14
•
dR
dT = δI − µR
## Simulation 1
In the first simulation, the model will be computed in a deterministic mode.
The computation will go over 40 steps, with a precision of 1.0. The compartments are initialized with S=1000, I=1 and R=0. The parameters are set to
µ = 0.01, β = 0.001 and δ = 0.1.
## Simulation 2
The second simulation is a stochastic one. It will be computed 1000 times,
with normal distributed parameters. δ has a standard deviation of 0.005,
the other parameters are constant.
## MODEL line
This is the first line we write in the source file. It allows us to give a name
to the model. The name is put into ’ ” ’ and can contain everything but ’ ” ’.
The sample model is called ”Simple SIR Model”, so we write:
• MODEL="Simple SIR Model"
## VERSION line
The version line offers the possibility to distinguish between different versions of a model. It has no influence on the computation. We call the version ”det simula 1” (and ”stoch simula 1” in simulation 2).
• VERSION="det simula 1"
3.2.6 OUTPUT line
Next we have to specify a filename where the results of the simulation are
saved. The filename is entered without extension. Visual Flow will add
the extensions .xsl, .head and .data automatically. The files are put in the
directory my results/ - existing files are overwritten without warning! We
call the file ”sir det” (and ”sir stoch” in simulation 2).
• OUTPUT="sir det"
## TYPE line
This line is to select the type of simulation. Visual Flow offers two possibilities: deterministic or stochastic. The selection is made by either typing
”Constant” or ”Normal”.
15
Constant: In this case parameters will always return the same value. Each
run or simulation produces exactly the same result. So the run variable can
simply be set to 1. In simulation 1 we write:
• TYPE=Constant
Normal: When we want to make a stochastic computation (simulation 2)
we select this option.
• TYPE=Normal
Note: When selecting the Normal type, parameters with no STD extension
have a default standard deviation of 0.
## PRECISION line
This line allows you to set the precision of the computations. For models
with small numbers in the compartments, it makes sense to set the precision to 1.0. This way you don’t have to deal with fractions of dogs. In
simulations 1 and 2 this variable is set to 1.0:
• PRECISION=1.0
Other possibilities are (0.1, 0.01, 0.001, ...)
## STEPS line
This line fixes the duration of your simulation. In both simulations the
model is computed for 40 steps. This produces 41 values (40 computed and
the initial value) per compartment at the end. To do this we type:
• STEPS=40
Note: steps is an integer value >0.
## RUNS line
When simulating the model in the stochastic mode it is interesting to run
the simulation several times. This way you get different possible developments that can be analyzed. In simulation 1 we have 1 run, in simulation 2
we have 1000. therefor, in simulation 2 we write:
• RUNS=1000
16
## PARAMETER line(s)
This is one of the lines that can occur multiple times. In our example we
have three parameters. In simulation 1 we write:
• PARAMETER mu=0.001
• PARAMETER beta=0.1
• PARAMETER delta=0.3
In simulation 2 δ has a standard deviation of 0.005. So we write:
• PARAMETER mu=0.01 STD=0
• PARAMETER beta=0.001 STD=0
• PARAMETER delta=0.1 STD=0.005
Note: The type in simulation 2 has to be ”Normal”.
## COMPARTMENT line(s)
In this type of line we can declare compartments and their initial values.
For our simulations we write:
• COMPARTMENT s=1000
• COMPARTMENT i=1
• COMPARTMENT r=0
Note: compartment names and parameter names have to begin with a
lower case character.
## DELTA line(s)
This is the last type of line we write in a source file. Parameters and compartments that occur in an equation have to be declared beforehand. Each
equation is written in a line, where ”DELTA x” stands for dx
dt .
• DELTA s=mu*(s+i+r)-delta*i*s-mu*s
• DELTA i=beta*i*s-mu*i-delta*i
• DELTA r=delta*s-mu*r
17
## Mathematical Expressions
As we can see in the examples in Section 3.2.13, mathematical expressions
can be entered in a logical way. An expression is composed of:
• Identifiers: (Parameters and Compartments)
• Arithmetic Operations: (+, −, ∗,/)
• Logarithms: LOG(x,y), where x and y are Identifiers or Numbers
• Exponentials: EXP(x), where x is an Identifier or a Number
• Powers: POW(x,y), where x and y are Identifiers or Numbers
• Parantheses: ’(’ and’)’

