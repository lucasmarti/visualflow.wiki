The process of simulating compartment models can be divided into three
consecutive parts. The first part is the model edition process. It is a userinteraction intensive process that ends with a model source file. The second
part is the model processing. It can be split into a number of consecutive
sub processes like model parsing, model simulation and post-simulation computations. It takes a model source file as input and returns three output files
(*.xls, *.data and *.head). The third part is the post-processing or data visualization. It envelops a large area of activities like publications, further
analyzes or visualizations.
The Visual Flow architecture follows this idea by splitting up the program
into three independent sub-programs (see Figure 2.1).
