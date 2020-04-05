This Chapter describes the first four steps or components of the Processing
Pipeline illustrated in Figure 2.2. Their task is to translate the model source
code into an executable object. The Lexical Analyzer, the Syntax Analyzer
and the Semantic Analyzer verify if the model source code belongs to the
language and if the semantic is correct. When these conditions are fulfilled,
the source code can be transformed into an object.
There are two ways to do this.
Interpreter An interpreter is a program whose action is guided by the
source code (PHP, Perl). It interprets the code in its own language.
Compiler A compiler is a program that translates the source code in assambler or bytecode (C, Fortran) . This binary code is executed by the operating system.
5.1 Lexical Analyzer
A lexical analyzer is a program that takes a sequence of characters as input
and produces as output a list of symbols, the Tokens. This list is forwarded
as input for the Syntax Analyzer. In Visual Flow the Lexical Analyzer is
called by the ModelProcessing class. It is given the name of a file as argument from which it reads the sequence of characters.
A Token has two fields; a Payload and a Token Type. The payload is the
sequence of characters that was read, the token type is a category to which
the token belongs. The Tokens are used by the Syntax Analyzer. A complete list of all Token Types occurring in the Visual Flow Model Language
(VFML) can be found in Table D.1. For each Token Type the table gives
either the unique sequence of characters or a finite state machine that describes
22
all the possible sequences of characters that are accepted by the Token Type.
When the lexical analyzer encounters a sequence of characters that does
not match with any type of tokens, it throws a ParseException indicating the
current line. Another source for ParseException could be a file handling
error. In the case of success, the list of tokens is returned.
5.2 Syntax Analyzer
The Syntax Analyzer is the second part in the parsing process. It is a program that decides whether a sequence of tokens (the input) is part of the
given language or not. Therefore it needs a description, the grammar, of
the language. In the case of programming languages the syntax is often described by a context-free grammar. Context-free grammars are formal grammars where every production rule is of the form:
A → w
where A is a non-terminal and w is a word of non-terminals and/or terminals. The terminals of the VFML can be found in Table D.1.
5.2.1 VFML Grammar in Backus-Naur Form
The most common notation used to express a context-free grammar is the
Backus-Naur Form (BNF). Table D.2 lists all the production rules used to
express the VFML Grammar.
5.2.2 Derivation Algorithm
A sequence of terminals (tokens) is part of the given language when it can
be derived from the starting non-terminal. (see Algorithm 1) It is possible
Algorithm 1 derivation
current sequence = starting non-termial
repeat
find a non-terminal X in the current sequence
find a production in the grammar with X on the left of the form X → α
create a new current sequence in which α replaces X
until current sequence contains no non-terminals
for a given sequence of terminals to be derived in different ways. This
depends on the non-terminal that is chosen to be replaced. A derivation is a
leftmost one, if the leftmost non-terminal always is chosen to be replaced. A
derivation is a rightmost one, if the rightmost non-terminal always is chosen
to be replaced.
23
To express the left associativity of the operations − and / correctly, the
production rules E → E − T and T → T/F have to be used. They are
called left recursive.
The derivation of a grammar with left recursive productions is fast when it
is rightmost.
Top Down vs Button Up Parsing
There are two approaches to build the parse tree for a sequence of nonterminals. A Top Down Parsing algorithm begins with the starting nonterminal and moves down to the input sequence. A Button Up Parsing algorithm begins with the input sequence and applies the production rules in
order to obtain the starting non-terminal. Button Up algorithms are faster
in general, Top Down algorithms, however, are less complicated to implement. The implemented syntax analyzer uses a recursive top down algorithm.
5.3 Semantic Analyzer
The Semantic Analyzer is situated between the Syntax Analyzer and the
Model Builder in the parsing pipeline. It verifies the semantic correctness
of the input sequence.
The implemented Semantic Analyzer makes the following checks:
• Parameters and compartments are in the same namespace. Therefore
each parameter and compartment has its own unique name.
• Each parameter and compartment has to be declared and initialized
before it is used.
• There is an equation (DELTA line) for each compartment.
• The model, version, output, type, runs, steps and precision lines exist and
are unique.
• There is at least one compartment defined.
5.4 Model Builder and Model Object
Once the three preceding analysis are successful the input sequence is considered correct and meaningful. Now there has to be a way to extract the
information and to build a model object that reflects the compartments, parameters and equations. This model object is then used to compute the data
and conduct further analyses.
24
5.4.1 Method 1: The javac way (Compiler)
The idea is to walk through the input sequence iteratively and to translate
each token into a corresponding snippet of java code. These snippets are
placed in a prepared Model.java file to complete and adapt the class. The
complete Model.java file is then compiled into a Model.class file using the
javac compiler. The last step is to load the class during runtime dynamically.
Advantages
• When computing the model, the equations are written in bytecode,
therefore the computation is fast.
• There is no need to build a parse tree. The tokens of the equations are
translated one by one.
Disadvantages
• The use of javac at runtime presupposes the java compiler to be installed. Besides the classpath and path environment variables have
to be set correctly. This makes the method user unfriendly and susceptible to errors.
• The use of computer written source files in combination with existing
code is unflexible and not elegant.
• Writing, compiling and loading the files is time consuming.
5.4.2 Method 2: The interpreter way
This method uses an existing model object and instantiates it with the corresponding values. The only part where it is a little bit difficult are the
equations. Here the logic used by the Syntax Analyzer can be reused to
build the parse tree.
5.4.3 Model
A model object has fields to store the name, the version, the outputfile
name, the number of runs, the number of steps, the precision and the type.
As well it has a list of compartents, a list of parameters and a list of equations.
25
5.4.4 Equation
An equation is composed of a destination compartment and a tree of Computable objects. They represent the right side of the differential equation.
The process of translating an equation from a list of tokens to an executable
object is illustrated in Equation 5.1, Figure 5.1 and Algorithm 2. The equation is first translated in a parse tree using the production rules from the
Syntax Analyzer. Then each node of the tree is replaced by an Object. In
this way an equation can be computed by a post-order traversal of the tree.
gamma = 13 ∗ (−beta) + a
b
(5.1)
=
gamma +
*
13
beta
POW
- a b
Figure 5.1: Parse Tree of Equation 5.1
Algorithm 2 build equation tree
Compartment gamma, a, b
Equation e
Plus plus
...
e.setDest(gamma)
e.setExpresssion(plus)
plus.s1 = times
plus.s2 = pow
...
26
Chapter 6
Data Computation and