This Chapter describes the first four steps or components of the Processing
Pipeline illustrated in Figure 2.2. Their task is to translate the model source
code into an executable object. The Lexical Analyzer, the Syntax Analyzer
and the Semantic Analyzer verify if the model source code belongs to the
language and if the semantic is correct. When these conditions are fulfilled,
the source code can be transformed into an object.
There are two ways to do this.

* **Interpreter** An interpreter is a program whose action is guided by the
source code (PHP, Perl). It interprets the code in its own language.
* **Compiler** A compiler is a program that translates the source code in assambler or bytecode (C, Fortran) . This binary code is executed by the operating system.

## Lexical Analyzer
A lexical analyzer is a program that takes a sequence of characters as input
and produces as output a list of symbols, the Tokens. This list is forwarded
as input for the Syntax Analyzer. In Visual Flow the Lexical Analyzer is
called by the ModelProcessing class. It is given the name of a file as argument from which it reads the sequence of characters.
A Token has two fields; a _Payload_ and a _Token Type_. The payload is the
sequence of characters that was read, the token type is a category to which
the token belongs. The Tokens are used by the Syntax Analyzer. A complete list of all Token Types occurring in the Visual Flow Model Language
(VFML) can be found in Table D.1. For each Token Type the table gives
either the _unique sequence of characters_ or a _finite state machine_ that describes all the possible sequences of characters that are accepted by the Token Type.
When the lexical analyzer encounters a sequence of characters that does
not match with any type of tokens, it throws a ParseException indicating the
current line. Another source for ParseException could be a file handling
error. In the case of success, the list of tokens is returned.

## Syntax Analyzer
The Syntax Analyzer is the second part in the parsing process. It is a program that decides whether a sequence of tokens (the input) is part of the
given language or not. Therefore it needs a description, the **grammar**, of
the language. In the case of programming languages the syntax is often described by a _context-free grammar_. Context-free grammars are formal grammars where every production rule is of the form:

A → w

where A is a non-terminal and w is a word of non-terminals and/or terminals. The terminals of the VFML can be found in Table D.1.

## VFML Grammar in Backus-Naur Form
The most common notation used to express a context-free grammar is the
Backus-Naur Form (BNF). Table D.2 lists all the production rules used to
express the VFML Grammar.

## Derivation Algorithm
A sequence of terminals (tokens) is part of the given language when it can
be derived from the starting non-terminal. (see _Algorithm 1_) It is possible
for a given sequence of terminals to be derived in different ways. This
depends on the non-terminal that is chosen to be replaced. A derivation is a
leftmost one, if the leftmost non-terminal always is chosen to be replaced. A
derivation is a rightmost one, if the rightmost non-terminal always is chosen
to be replaced.

### Algorithm 1
```
current sequence = starting non-termial
repeat
   find a non-terminal X in the current sequence
   find a production in the grammar with X on the left of the form X → α
   create a new current sequence in which α replaces X
until current sequence contains no non-terminals
```
To express the left associativity of the operations − and / correctly, the
production rules E → E − T and T → T/F have to be used. They are
called _left recursive_.
The derivation of a grammar with left recursive productions is fast when it
is _rightmost_.

### Top Down vs Bottom Up Parsing
There are two approaches to build the parse tree for a sequence of nonterminals. A _Top Down Parsing_ algorithm begins with the starting nonterminal and moves down to the input sequence. A _Bottom Up Parsing_ algorithm begins with the input sequence and applies the production rules in
order to obtain the starting non-terminal. Bottom Up algorithms are faster
in general, Top Down algorithms, however, are less complicated to implement. The implemented syntax analyzer uses a _recursive top down algorithm_.

## Semantic Analyzer
The Semantic Analyzer is situated between the Syntax Analyzer and the
Model Builder in the parsing pipeline. It verifies the semantic correctness
of the input sequence.

The implemented Semantic Analyzer makes the following checks:
* Parameters and compartments are in the same namespace. Therefore
each parameter and compartment has its own unique name.
* Each parameter and compartment has to be declared and initialized
before it is used.
* There is an equation (DELTA line) for each compartment.
* The model, version, output, type, runs, steps and precision lines exist and
are unique.
* There is at least one compartment defined.

