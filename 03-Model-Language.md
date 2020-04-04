3.1 Introduction
In this Chapter the Visual Flow Model Language (VFML) will be introduced. It is designed to allow users to implement compartment models as
described in Chapter 1 in a simple and intuitive way. This way restrictions
from the underlaying grammar are reduced to what is absolutely necessary.
Each model is written in its own ASCII text file. The model is line oriented;
each line begins with a keyword indicating the type of instruction. To increase the readability of a file comment lines can be added.
A model file can be divide into two parts: the first describes the simulation settings and consists of seven compulsory lines (Model, Version, Output,
Runs, Steps, Precision, Type). The second part describes the model. It consists of three types of lines (Parameter, Compartment, Delta) that can occure
multiple times.
3.2 The Language in Detail (A programming Tutorial)
In this section the VFML is specified in detail. This is done by implementing two simulation of the Simple SIR Model described in Appendix B. The
following subsections walk through the different parts of the model source
file and explain the meaning and syntax of each line.
