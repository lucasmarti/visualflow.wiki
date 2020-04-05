The process of simulating compartment models can be divided into three
consecutive parts. The first part is the model edition process. It is a userinteraction intensive process that ends with a model source file. The second
part is the model processing. It can be split into a number of consecutive
sub processes like model parsing, model simulation and post-simulation computations. It takes a model source file as input and returns three output files
(*.xls, *.data and *.head). The third part is the post-processing or data visualization. It envelops a large area of activities like publications, further
analyzes or visualizations.
The Visual Flow architecture follows this idea by splitting up the program
into three independent sub-programs (see Figure 2.1).

[[images/Figure 2.1.png]]

# Model Editor
The model editor is a augmented ASCII text editor that provides macros
to facilitate the implementation of compartment models. Details about the
compartment model language and the implementation of the model editor
can be found in Chapter 3 and Chapter 4. The Model Editor also serves as
the root process for the entire program. It provides user interfaces to execute the model processing pipeline or to start the data visualization component.
# Model Processing Pipeline
The model processing pipeline (see Figure 2.2) takes a model source file as
input and returns three output files (*.xls, *.data and *.head). First the input
sequence passes the Lexical, the Syntax and the Semantic Analyzer. These
components verify the correctness of the model and throw a ParseException
in case of an error.
If the input sequence is correct a model object is built and computed (simulated). Then the resulting data is analyzed (mean value, etc.) and at the end
of the processing pipeline the computed data and the results of the analyses
are written in the output files.
# Post-processing
## Third-party software
Many third-party tools exist to work with the resulting data. To facilitate
the use of these tools, the resulting data is saved in a Excel readable format.
For details on the output file formats see Section 6.3.
## Graph Viewer
Visual Flow has an integrated Graph Viewer. It uses the *.head and *.data
files to visualize the computed data in Line Graphs. Data from different
simulations can be combined results from analyses in a single graphic. For
details see Chapter 7 or Figure 7.
# Interfaces
The interfaces between the components are the model source files and the
three result files *.data, *.xls and *.head. This simplifies the implementation
of additional components like a parameter optimization tool or additional
post-processing tools.

[[images/Figure 2.2.png]]
