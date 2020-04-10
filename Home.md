Welcome to the Visual Flow Project

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c5/Covid-19-curves-graphic-social-v3.gif/800px-Covid-19-curves-graphic-social-v3.gif)

## Introduction
In the current COVID-19 Pandemic, epidemiologist worldwide are working on making predictions about the future development of the number of covid-infected people. 
To do this, they develop mathematical models such as the [SIR Model](https://github.com/lucasmarti/visualflow/wiki/The-Simple-SIR-Model) .

These models are then comupted using appropriate simulation tools.

## What is Visual Flow
Visual Flow is a software tool to compute such [compartment models](https://github.com/lucasmarti/visualflow/wiki/Compartment-Models) in deterministic
and stochastic modes. Models can be described in a intuitive and
user friendly [language](https://github.com/lucasmarti/visualflow/wiki/Model-Language) through a interactive, graphical Editor. Results are
stored in an Excel readable Format or can directly be visualized in Line
Graphs. In the stochastic mode Visual Flow performs analysis for mean
value, and variance and computes the 95% confidence interval for the mean
value.

## The Model Editor
Compartment Models such as SIR can be implemented with the _[Visual Flow Model Language](https://github.com/lucasmarti/visualflow/wiki/Model-Language)_.
[[images/Compartment Model Editor3.png]]
## Graphical visualization of an infectious desease
[[images/SIR_Graph1.png]]
## Comparing the number of infected individuals with different infection rates
[[images/Comparing_R0_Graphic.png]]

## Motivation form Visual Flow 1.0
Visual Flow was developed in 2006 as part of a Master thesis by Lucas Marti. It is the outcome of a collaboration of the Insitute of Computer Science
at the University of Neuchâtel and the Swiss Tropical Institute in Basel. PH
Dr. Jakob Zinsstag described in [ZRO+05] a model of animal-to-human brucellosis
transmission in Mongolia he developed. This model, a compartment
model, describes the transmission and propagation of brucellosis, an epidemic,
in sheep and cattle populations and its transmission to humans. On
the basis of this model and statistical data from Mongolia, deterministic
simulations were made. They allowed to analyze different vaccination scenarios
and to make predictions on the future development of this epidemic.
For the simulation of these kinds of models different software solutions existed. They worked fine for deterministic simulations but none of them was
able to do a stochastic simulation. An other weak spot of these software solutions
was that they couldn’t compute with integer values.

## Goals of the Project
The first version of Visual Flow was developed in 2006 as a Java desktop application. The goal of this project is to transform Visual Flow into a modern web application.

### Tasks
* Develop a modern Web User Interface (Model Editor, Graph Visualization)
* Develop a REST API for the Model Computation Engine
* Develop a new persistence model (the current is single user and file system based)
* Find a hosting
