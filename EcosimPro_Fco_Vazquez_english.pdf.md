# Introduction to Modelling and Simulation with EcosimPro

Francisco Vázquez • Jorge Jiménez • Juan Garrido • Antonio Belmonte

# Introduction to Modelling and Simulation with EcosimPro

![](images/ba480bae28a4e92c8751cf6a692c81cc4ad76a02cfd920ec6f6405511dab893b.jpg)

# Introduction to Modelling and Simulation with EcosimPro

Francisco Vázquez

Jorge Jiménez

Juan Garrido

Antonio Belmonte

Universidad de Córdoba

Área de Ingeniería de sistemas y Automática

Prentice Hall

is an imprint of

PEARSON

Francisco Vázquez, Jorge Jiménez, Juan Garrido & Antonio Belmont  
Introduction to Modelling and Simulation with EcosimPro

This book was written under contract to Empresarios Agrupados Internacional S.A., a private company which owns EcosimPro, a tool for modelling dynamic systems.

This book was prepared by a Research team (PRINIA, TEP226) belonging to the University of Cordoba, Spain.

All rights reserved. No part of this book may be reproduced or transmitted in any form by any means, Electronic, mechanical, photocopying, recording, or otherwise, without the prior written permission of the publisher.

Todoos delsrechoshreservados.

Queda probibida, salvo exception prevista en la ley, qualier forma de reproduccion, distribuion, comunacion publica y transformacion de esta obra sin contear con autorizacion de los titules de propidad intelectual. La infracion de los derechos mentionados peut ser constitutiva de delito contra la propidad intelectual (arts. 270 y sgs. Codigo Penal).

De esta ediciones:

© 2010 PEARSON EDUCACION, S.A.

Ribera del Loira, 28

28042 Madrid (Espana)

ISBN:978-84-8322-682-7

Deposito Legal: M. 20.788-2010

Equipo editorial:

Editor: Jesús Domínguez

Tecnico editorial: Susana Canedo

Equipo de produccion:

Director: Jose A. Clares

Tecnico: Tini Cardoso

Cubierta: Equipo de diseño de Pearson Educacion, S.A.

Comisión: COPIBOOK, S.L.

Impreso por: Lavel, S.A.

Note sobre enlaces a páginas web ajenas: Este libro pueda incluir enlaces a sitios web gestionados por terceros y ajenos a PEARSON EDUCACION, S.A. que se incluyen solo con finalidad informativa. PEARSON EDUCACION, S.A. no asume ningún tipo de responsabilidad por los días y perjuicios derivados del uso de los datos personales que pueda hacer un tercero encargado del mantenimiento de las páginas web ajenas a PEARSON EDUCACION, S.A. y delFunciamento, accesibility o mantenimiento de los situos web no gestionados por PEARSON EDUCACION, S.A. Las referencias se proportionscen en el estado en que se encontrartran en el momento de publicacion sin garantias, expresas o implicitas, sobre la informacion que se proportionscione enellas.

# Contents

# FOREWORD IX

# ACKNOWLEDGMENTS. XI

# CHAPTER 1 EcosimPro and Object Oriented Languages 1

1.1 Introduction 1   
1.2 Models: How to Build Them and Types. 7   
1.3 Object Oriented Modelling Languages 11

1.3.1 Some Concepts of Object Oriented Modelling 13

1.4 How to Download EcosimPro 20

# CHAPTER 2 First Steps with EcosimPro 21

2.1 First Order System 21   
2.2 Parabolic Shot. 35   
2.3 Van Der Pol Oscillator 43   
2.4 Bouncing Ball. 47   
2.5 Mechanical System 52   
2.6 Heater 57   
2.7 Cyclists. 60   
2.8 Population Dynamics. 64   
2.9Tank. 66   
2.10 Diode. 74

# CHAPTER 3 Construction of Libraries 79

3.1 Introduction 79   
3.2 Creation of an Electrical Library 79

3.2.1 Analysis 80   
3.2.2 Creation of terminals: Port Class 82   
3.2.3 Creation of the MY_ELECTRIC_LIB Library 83   
3.2.4 Creation of the Components 84   
3.2.5 Resistance Component 85   
3.2.6 Capacitor and Inductor Components 87

3.2.7 Power Supply Component 88   
3.2.8 Constant Power Supply Component 90   
3.2.9 Ground Component 91   
3.2.10 Refinement of the Components 91   
3.2.11 Building a Circuit from the Components 94   
3.2.12 How to Associate Icons to Components 97   
3.2.13 Graphical Construction of a Circuit 102   
3.2.14 Control of Versions of the Library 106

3.3 Creation of a Mechanical Library 107

3.3.1 Analysis of Components 107   
3.3.2 Implementation in Ecosimpro 108   
3.3.3 Design of Icons for the Mechanical Library. 113   
3.3.4 Simulation of a Simple Harmonic Motion 113   
3.3.5 Simulation of Viscous Friction 114

# CHAPTER 4 EcosimPro Libraries 115

4.1 Introduction 115   
4.2 Initial Configuration of the Environment 116   
4.3 Control Library. 119

4.3.1 Ports and Components 119   
4.3.2 Examples 119

4.4 Mechanical Library 146

4.4.1 Ports and Components 146   
4.4.2 Examples 147

4.5 Thermal Library 159

4.5.1 Ports and Components 159   
4.5.2 Example 160

4.6 Electrical Library. 163

4.6.1 Ports and Components 163   
4.6.2 Examples 164

# CHAPTER 5 Mathematical Handling. 173

5.1 Handling of Equations in Ecosimpro 173

5.1.1 Automatic Generation of Equations 173   
5.2 Assignment of Causality 183   
5.2.1 Preliminary Example 183   
5.2.2 Assignment of Causality In Ecosimpro 186

5.3 Algebraic Loops 193

5.3.1 Linear Loops 193   
5.3.2 Non-Linear Loops. 195   
5.3.3Selection ofTearing Variables. 196

5.4 Singular Systems 199

5.4.1 Index of a System 200   
5.4.2 Pantelides' Algorithm 200   
5.4.3 High-Index Systems 203   
5.4.4 Example of a Pendulum Using Cartesian Coordinates. 205

5.5 Handling of Events 211   
5.6 Numerical Methods 213

5.6.1 Solving Linear Systems: LU Method 214   
5.6.2 Solving Non-Linear Systems: Newton Method 216

5.7 Integration Methods in Ecosimpro 219

5.7.1 Runge-Kutta Methods 220   
5.7.2 DASSL Method 225

# CHAPTER 6 Connection with Other Software 227

6.1 Introduction 227   
6.2 Deck Applications 227   
6.3 Connection with $\mathrm{C + + }$ 232   
6.4 Connection with Microsoft Excel 238   
6.5 Connection with Microsoft Visual Basic 240   
6.6 Connection with MATLAB/SIMULINK. 247

# Glossary 253

# References 255

# Index 257

![](images/3d7ac4af251ed20220a4ef72e5eb9791962084a4e9e75a34731f7d8b42799561.jpg)

# Foreword

All of us who have contributed to developing EcosimPro are pleased to see an introductory book published on the use of this simulation tool. When we were approached with the chance of collaborating on the book, we did not hesitate, since we believe it can be of help to many who are interested in the world of simulation but cannot find suitable literature which deals quite so specifically with this fascinating subject.

There is no longer any question of how useful simulation is in designing and developing new engineering products. In many disciplines, it has become fundamental for improving designs, for shortening development and testing times and, of course, for reducing costs. Fields such as aerospace, automotive, process, energy, etc., have been using simulation techniques for many years, and nowadays they are basic tools for any new design.

The discipline of continuous and discrete simulation has evolved remarkably in recent years; we now have access to versatile, powerful tools that were unthinkable only a few years ago. Systems can now be modelled to a very high degree of detail using these tools, which, coupled with the increased power of today's computers, makes it possible to create "virtual designs" of products and systems prior to their manufacture. Different design alternatives can be considered, and the most suitable subsequently selected — a significant advance over prior practice.

EcosimPro is part of the area of 1D simulation tools; i.e., it is suitable for modelling systems in which the geometry has been simplified and the components exchange flows in 1D (e.g., a fluid, an electric current, a mechanical torque, a chemical mix, a control signal, etc.). It can be used to model any kind of system that can be represented by differential-algebraic equations (DAEs) and discrete events.

EcosimPro is what is known as a non-causal modelling tool, which means that when components are modelled, the modeller is not prompted to write equations with the order in which the variables are calculated (as required in imperative programming languages such as FORTRAN or C); instead, declarative programming is used. The tool symbolically transforms the equations so that they fit the use of the model. In other words, the same model serves for a whole host of simulation studies.

The book presented here is based on class notes prepared by lecturer Francisco Vázquez and his colleagues at the Universidad de Córdoba in Spain and used to teach their students simulation over the past few years. We believe it is a good book for use at universities teaching this discipline, and also as an introductory book on the use of EcosimPro in the business world.

It is important to note that not all users of EcosimPro need to have the same level of knowledge of the tool, since this may vary depending on how the tool is to be used. Level 1 users need broad knowledge in the language of modelling and the discipline they work in; Level 2 users, however, model new components based on robust pre-existing libraries. Level 3 users, on the other hand, use closed mathematical models and make multiple types of calculations (steady calculations, transients, optimization studies, etc.). Lastly, Level 4 users require no knowledge of EcosimPro at all: they run the models in other environments like Excel®, Matlab®, etc, and do not even need to have EcosimPro installed on their computers.

We recommend downloading the free version of EcosimPro and the examples developed in the book from our website (www.ecosimpro.com) so that students or any other interested parties can follow along in detail and make their own modifications to the models. This will undoubtedly prove invaluable to understanding the wealth of possibilities that continuous-discrete simulation offers.

We trust this book will be of use to everyone interested in the world of simulation, and that it will help people to use it effectively in their work, their studies, etc.

PEDRO COBAS HERRERO, EcosimPro Development Team Leader Empresarios Agrupados Internacional, S.A. Madrid, March 2010

# Acknowledgments

The authors wish to thank Empresarios Agrupados S.A. for their support in creating this book. In particular, we would like to express our gratitude to the following people for their work in revising this book: Pedro Cobas, Angel Barrasa, Fernando Carbonero, Almudena Rueda, Fernando Rodriguez-Lucas, Juan Carlos Arroyo, Bernardo de Blas, Antonio Rivero and Cristina Fernandez, and the translators who have prepared the English version: Gillian Hodges, John Nelson and Grant Bracey.

FRANCISCO VAZQUEZ,

Head of the PRINIA Team

of the Universidad de Córdoba

# EcosimPro and Object Oriented Languages

![](images/1f925f41f256772a783de3e1e262340d353a431cd1c0de360f50154fc81c09c0.jpg)

![](images/77e8d6c519978eaab40819fe4455dfcbe97922d88215dcf85d3caa106f6814d4.jpg)

# Introduction

This book provides a series of examples on how to model and simulate systems employing Object-Oriented Modelling (OOM) methodology using EcosimPro. The concept of system has multiple meanings, but it is used in the context of this book to denote an object or a collection of objects whose properties are going to be studied in order to use it for the analysis, design and control, or the modeller's understanding of it, etc. With this wide-ranging definition, most objects or collections of objects around us would be systems: a population of individuals that compete for food, a bouncing ball, an electric circuit, a heat exchanger, two coupled tanks, etc.

Most system properties can only be inferred by means of experimentation, which will also provide answers to questions about their dynamic and static behaviour. The above definition of a system leads to that of the term "experiment":

An experiment is the process of extracting data from a system by excitation of its inputs.

Therefore, experimenting with a system consists of applying a set of external conditions at its inputs and observing the reaction on its outputs. However, for a variety of reasons, it is not always possible to carry out experiments with real systems, so other techniques must be found. Modelling is one of them, understood to be the study of

the internal mechanisms of systems obtained with the use of physical laws, and their relations. So we can define a model as:

One model (M) for one system (S) and one experiment (E) is all that E can be applied to in order to obtain answers from S.

The above definition does not mean that a model must necessarily be encoded in a computer, although that is how the models will generally be illustrated in this book.

On the other hand, simulation is the process of learning how a physical system behaves based on observing the conduct of a model that represents it. Bearing in mind the foregoing definitions, it may be said that:

A simulation is an experiment (E) carried out on a model (M).

As before, this definition does not mean that the simulation must necessarily be run on a computer (examples of this are a wind tunnel or a wooden mock-up of a boat), although these simulations (the mathematical simulations) will be the only subset to be addressed from now on. The separation that exists between the concepts of simulation and modelling must remain clear despite being treated by laymen as if they were a single concept. Simulation is an inexpensive and safe way of experimenting with a system, but the results depend on the usefulness of the model; that is to say, on its validity range, which indicates the set of experiments for which the model is useful. EcosimPro makes perfect use of this separation of concepts, as will be seen further on.

The use of modelling and simulation techniques can be justified to check and optimise the design of a system prior to construction, to help prevent costly design errors, to guarantee safety, to increase quality, to reduce the cost of the product, etc. Day-to-day examples of areas of application are:

- Technical and engineering: design of cars, design of aircraft, communications, energy, chemical processes, production processes, control, robotics, CAD, CAM, fault diagnosis, electronics, etc.   
- Science: biological processes, cell growth, nervous system, evolution of medications in the organism, propagation and control of illnesses, physics of the atmosphere, astronomy, hydrodynamics, etc.   
- Humanities and social sciences: economics, food and agriculture, natural resources, banking, politics, population dynamics, learning processes, migratory movements, human behaviour, etc.

A characterisation of simulation confidence can be represented by a kind of rainbow (by Karplus) such as the one in Figure 1.1, which shows several system modelling and simulation applications. The darker areas indicate the most difficult systems to model. Other areas of knowledge that are not represented—such as thermology, hydraulics, pneumatics, etc.—would fall between the mechanical and chemical systems.

The following chapters will describe some examples of modelling and simulation with systems from the different fields illustrated in the rainbow. Examples are selected logically from the right-hand side of the rainbow.

![](images/a634fa4433ae27917d2f70a56f813597f5a8eb88969bf614841b6f953450312e.jpg)  
Figure 1.1 Rainbow developed by Karplus.

Some situations in which modelling and simulation are very useful tools for solving problems in science and engineering are listed below:

- The physical system is not available. Simulation is carried out to determine whether a designed system should be built. This application is widely used in engineering: design of electronic circuits, motors, structures, etc.

![](images/25302de5ad6f38ffb18aa70339835ae4f56e481b52467824666b78a5a9314fdb.jpg)  
Figure 1.2 Chaotic circuit with Chua diode, simulated with EcosimPro.

- The experiment may be dangerous-as, for example, those carried out in piloting new aircraft designs, etc.

Dangerous dynamics (photos courtesy of es.wikipedia.org).

![](images/a03c3bd6fca4c66112b9910373bbfb7e6d4ac95ae0bbca5ede0e62d0f53fe84b.jpg)  
Figure 1.3

![](images/fb2c1e3ffe727257a7fa0985d430f4f884f25e93a1371a3784d8ff36dd2004b1.jpg)  
Wastewater treatment plant. La Golondrina (Cordova, Spain).

- The cost of experimenting is very high, whether because of the high cost of measuring equipment, or simply because the system cannot be detained, as in the case of power plants, water treatment plants, biological processes, etc.

Figure 1.4

Figure 1.5   
![](images/00ba33e4e8aeb304f0a8a9db36b05001163388d5786aaa3769a3485ca7477172.jpg)  
Model of La Golondrina wastewater treatment plant (Cordova, Spain) built with EcosimPro.

![](images/77a4b4a2525d5b039e9872c358c4beeb89874a123ff039efd920fd16f68cbd52.jpg)

- The time constants of the system are incompatible with those of the experimenter. Simulation can accelerate (astronomical process) or delay (explosions) the experiments as appropriate.

![](images/9103f8d71549e198502be1d29c6652415cd393cde8bbe675c076b7355b07dfe3.jpg)

Figure 1.6   
![](images/68154d71a0fabe14beb4c01f790d35dd471dfdff85229d51a0356d065ed1b195.jpg)  
Very fast dynamics (combustions) or very slow (astronomical dynamics). Photos courtesy of es.wikipedia.org.

- The control variables, state variables or parameters of the system might not be accessible. In such cases, simulation gives modellers access to all the variables taken into account by the model, even beyond the range allowed by the physical system.   
- Other reasons may be the suppression of disturbances (which are inevitable in real systems), the suppression of second order effects such as non-linearities, etc. In such cases, simulations can isolate the particular effects and provide a better understanding of the system.

An example of the modelling of real systems in EcosimPro is the simulation of the SMART-1 spacecraft, the first European spacecraft using Electric Primary Propulsion (EPS). The following image contains a sketch of the real components that make up this process: thruster, power processing unit, pressure regulation panel and Xenon tank.

Figure 1.7   
![](images/70e96bba0ca3419afecefc94660f0a663c86577cf740a2489d76e1fc18d9859d.jpg)  
Main components of the SMART-1 electric propulsion system.

This system is represented in EcosimPro as follows:

EPS simulation software which includes the functional model of the pressure regulation unit and other components in EcosimPro.

![](images/988fad678e29ba1ca0051dca7853b585f0af124a855bb2e0f84289f8e71182dc.jpg)  
Figure 1.8

The following plot shows the events and behaviour of the system:

Results of the SMART-1 simulation.

![](images/7dce83c4a730e516eeb8af0a1b0ab3a12bfc1d4e6d6ac5648e7f207b2f9b4dec.jpg)  
Figure 1.9

# 1.2

# Types of models

Much of this book talks about how to use EcosimPro to build models of real physical systems. But before a model can be built, modellers must examine the two sources of knowledge about system properties. One is the compilation of expert guidance and literature on the area in question. The other is the system itself. Observing the system and experimenting with it constitutes the basis of all the descriptions of its properties. There are therefore two basic and somewhat different principles for building models:

- Physical modelling: This consists in breaking the system down into subsystems with known properties. For technical systems, modellers use the natural laws that describe them, obtained from experience and from literature on the area in question, often having to introduce hypotheses that simplify them. The fundamental characteristics of models obtained this way are their wide validity range, the possibility of incorporating the basic operating mechanisms, the difficulty in obtaining them, and the need of experience and knowledge of the systems under study. Most of the examples in the following chapters are based on this source of obtaining models.

- Identification: The other basic principle consists in using system observations to be able to set the properties of the models to those of the system. It is generally used to complement the previous method. Among the general characteristics are the following: linear models are normally generated, prior hypotheses are not made, the internal mechanisms of the system are not taken into account and they are based only on experimental input-output data (the system is considered to be a black box).

Figure 1.10   
![](images/f2dfef3df85745f47a3b65988835f672016d95d673dd84c0d33c7e6168d5ee25.jpg)  
Identification of a heat exchanger.

Different criteria can be established when classifying the different types of mathematical models. However, for the purposes of this book, the most useful classification criterion is that which distinguishes the following four categories:

1) Continuous time models: Figure 1.11 illustrates how a variable changes over time in a continuous time model.

Response of a model in continuous time.

Figure 1.11   
![](images/a6047d678519a3eca666a520376dd44139a590f3290702c389dd2ec45969bbc6.jpg)  
Continuous time models are characterised so that at finite time intervals, the values of state variables change infinite times.

In this way, models of this type are represented by sets of differential equations. From among the continuous time models, two different categories can be distinguished:

- Concentrated parameter models. They are described by ordinary differential equations (ODEs), generally with the expression

$$
x ^ {\prime} = f (x, u, t) \tag {1.1}
$$

and with the special case for linear systems

$$
x ^ {\prime} = A x + B u \tag {1.2}
$$

and also by means of differential algebraic equations (DAEs)

$$
f (x, x ^ {\prime}, u, t) = 0 \tag {1.3}
$$

$$
g (x, u, t) = 0
$$

- Distributed parameter models. They are described by partial differential equations (PDEs), such as the diffusion equation

$$
\frac {\partial u}{\partial t} = \sigma \cdot \frac {\partial^ {2} u}{\partial x ^ {2}} \tag {1.4}
$$

2) Discrete time models: Figure 1.12 illustrates the path exhibited by a discrete time model.

Figure 1.12   
![](images/3fb12bae2c75f6282fc8b2361027ad6a6614f7f1f9d55f25a7b907ad8010704b.jpg)  
Response of a discrete time model.

Discrete time models are characterised so that the variables can only change at determinate instants of time.

In these models, therefore, the time axis is descretised. They are commonly represented by differential equations (DE), at least when discretisation is equally spaced, such as the following:

$$
x _ {k + 1} = f \left(x _ {k}, u _ {k}, t _ {k}\right) \tag {1.5}
$$

Discrete time models are often used in engineering, particularly in computer controlled systems. If a computer is used in a control loop, the loop cannot be completed in a continuous manner because generation of the control signals requires a certain time. In this way the time axis is discretised, normally at equally spaced intervals. If this method is used to control a system that is itself continuous (which is normally the case), it is referred to as sampled-data control systems.

Discrete time models may also be discretised versions of continuous systems. This is a fairly common fact. For example, if the time axis of a model is discretised into the state variables space in Equation (1.1) with a discretisation interval $\Delta t$ , the state derivative will be:

$$
\frac {x _ {k + 1} - x _ {k}}{t} \approx f \left(x _ {k}, u _ {k}, t _ {k}\right)
$$

or also

$$
x _ {k + 1} = x _ {k} + \Delta t \times f \left(x _ {k}, u _ {k}, t _ {k}\right) \tag {1.6}
$$

which gives a discrete model. In fact, when a computer is used to simulate a continuous model, the time axis really must be discretised to prevent the problem of the aforementioned infinite changes.

3) Qualitative models: These are in reality discrete models, although discretisation of the time axis is not necessarily equally spaced. Figure 1.13 illustrates a path followed by a model of this category.

Response of a qualitative model.

![](images/4d8b37478d733b4b83c629fc0a1c3130d01edb6a1b5b058be823cfe845961500.jpg)  
Figure 1.13

4) Models of discrete events: In these, both the time axis and the state axis are continuous, but they differ from the continuous time models in that only one finite number of changes can occur. The following figure illustrates a typical path.

Response of a discrete events model.

![](images/7c014c78b86254c0343c3cb4e0ec87c87e5c724a3a15969512223087d351efd8.jpg)  
Figure 1.14

This type includes models of check-out queues in department stores, particular manufacturing processes, the arrival of cars at a toll, etc. These types of models require a large dose of statistical mathematics.

The chapters below will describe hybrid models that include mixed behaviours, as they include a continuous part and a discrete part and, furthermore, their variables can change as a result of certain events.

# 1.3

# Object Oriented Modelling Languages

Simulation languages have evolved from the emulation of analogue calculators towards digital simulation which began with the numerical solution of sets of differential equations (ODE), such as those in Equation (1.1). Most numerical integration algorithms were designed to solve this type of state variable problem.

It was subsequently recognised that the same equation could reappear in different state equations and that it would be more efficient from a computational point of view to reassign these expressions to auxiliary variables (algebraic). In this way, state variable models took on a new form:

$$
x ^ {\prime} = f (x, z, u, t) \tag {1.7}
$$

$$
z = g (x, z, u, t)
$$

where $z$ is the set of auxiliary variables that involved a further restriction. This set is called DAE, defined in the previous section.

Furthermore, some languages were equipped with "equation sorters" which enabled the user to specify the set of equations in an arbitrary sequence. This gave way to development of simulation environments that tried to include a kind of "intelligence" so as not to have to write the model with a set of equations with the causality assigned beforehand, and so that the equations would be as similar as possible to the natural approach to the problem. And so the paradigm of Object Oriented Modelling (OOM) emerged. As will be seen in Chapter 5, this methodology was supported by progress in different fields: the symbolic handling of equations, the numerical solution of DAEs and, naturally, in the development of object oriented programming languages.

Object Oriented Modelling (OOM) is a relatively recent concept, emerging practically in the 1990s. The advantages to using this methodology in classic programming for solving problems of medium and high complexity are sufficiently demonstrated, as subsequent chapters will explain, although the examples presented here are in this case of very low complexity. Attention will be given to their common characteristics, featured in the latest in object oriented programming—EcosimPro, developed by Empresarios Agrupados Internacional S.A.

Object oriented environments present certain characteristics of their own, due to the new philosophy of work summarised below with the help of Figure 1.15.

In the first place, OOM has inherited characteristics typical of object oriented programming (OOP) languages on which they are based, so a new outlook has been imposed on the creation of models with a syntax that enables them to be more structured, more flexible, to be based on the principles of parametrisation, reuse, instantiation, encapsulation, etc. This new syntax is addressed in detail in Chapter 2, where it will have an impact on points that differentiate these types of environments from the rest.

![](images/7bfacf24c9f59e78960572b0c6653e679212109d3cbcf034b5aec1e942f8d27a.jpg)  
Figure 1.15 Block diagram of the OOM process.

Once the model has been written using new components from text libraries, graphics libraries, inheriting properties from others already implemented or from any of the possibilities addressed in the aforementioned point, a set of equations must be obtained which represents the dynamics of the system. Chapter 2 describes the creation of basic models (components), Chapter 3 the creation of component libraries, and Chapter 4 the use of existing libraries.

Once these equations have been obtained, they must be arranged sequentially, since this is how any simulation environment works. Therefore, the modeller must determine what order the different equations are established in, which unknown variables will be solved from each one, how the possible algebraic loops are solved, etc. All this subject is reviewed in Chapter 5 on the handling of the model from its extraction from the syntax of the modelling language to its preparation for execution with simulation software (EcosimPro includes it in the actual OOM environment). This is referred to as partition.

The above will generally be a set of ordinary differential equations, together with a series of algebraic equations which involve restrictions and relations between variables. These require the special mathematical simulation methods which will be seen throughout Chapter 5. Using these methods, each of these experiments will be executed with the model obtained in the previous steps.

All these sections into which the task of modelling and simulations in an OOM environment are broken down are not independent. It will therefore be clarified how each one must solve typical problems and also "prepare the ground" for solving problems in subsequent phases.

Object oriented modelling and simulation provide sufficient characteristics to increase complexity (encapsulation), facilitate the reuse of models (inheritance and aggregation), and enable independent models to be created that are easy to maintain. Modular construction enables bottom-up system modelling; in other words, programming the most basic components first, to form a basis upon which other, more complex ones can then be developed. The basic component libraries can be put together to create ever more complex components combining two methods:

- Extension by inheritance, based on existing components.   
- Instantiating and connection of existing components.

These ideas are used to create components that represent a complete system. The intermediate components can also be simulated. This greatly reduces maintenance and development times.

# 1.3.1 Some Concepts of Object Oriented Modelling

One of the objectives of modelling is to encapsulate complexity. It consists in separating the external aspects of objects—which other objects can access—from the internal details of their implementation that remain hidden from the rest. For example, an engineer can model a problem that consists in hundreds of equations. Although the model functions perfectly, it will probably be difficult to follow and understand and impossible to reuse to solve similar problems. Object oriented modelling (OOM) makes the modeller's task easier, thanks to its capability to abstract and encapsulate data and behaviours. Its main elements are the components and the libraries. They encapsulate all the elements involved in a particular discipline and can be used by other libraries. The following is some of the general terminology used for the components.

A class or component (both are commonly used expressions in the syntax of the different OOM languages) is a theoretical description of a structure and behaviour of a physical component. Its dynamic equations (where applicable) and discrete events (where applicable) are included in this description. The parameters, ports and data constitute the public, visible part of a component. The local variables, their internal topology, the initialisation, and the continuous and discrete part constitute the private part of a component. This private part can be accessed from an experiment, but not from another component.

An object is an instantiation of a component. It is characterised by a unique name (there cannot be two instances with the same name in the same field), by some attributes (parameters, ports and variables) and by a behaviour.

An abstract component is one that has no real meaning and is used only to include a set of variables, equations and discrete events which can be inherited by others. Abstract components offer the advantage of simplifying child components using an already verified code. They are generally components that do not have direct instances, whereas their descendants do.

The interface of a component can be done by means of ports, construction parameters and data. These elements are visible from outside, thus reinforcing the idea of encapsulation and favouring the reuse of components. The components are connected through their ports. The definition of a port includes the connection variables and their behaviours and restrictions when they exist. The system is able to automatically insert different connection equations so that the user does not have to worry about them. To add a new component, modellers need only concern themselves about the internal behaviour of the components, but not the connection equations.

Inheritance is what gives object oriented modelling languages their capability to share interfaces and behaviours. In all fields of simulation, when many components are developed, most share a fair part of their dynamic behaviour. OOM languages can combine common data and equations in some parent components which will be inherited by the child components. This enables libraries to be created based on parent components with a certain degree of increasing complexity. A new component—the child—will be based on and include the data and dynamic behaviour of the parent. Different typical examples will be given in the following chapters.

Inheritance is a mechanism of sharing information between components (or classes) by means of specialisation. A component $C1$ can be defined as a child of component $C2$ , saying that $C2$ is a supercomponent of $C1$ . The component $C1$ inherits all the attributes defined in its supercomponent and can therefore be considered as a refinement or specialisation of the general concept defined in its supercomponent, to which new characteristics (e.g. new equations) typical of the supercomponent are added.

Generally, OOM languages consider that if the values of the attributes of a component enter into conflict with the inheritors of its supercomponent, the local values prevail in the component. This property is a form of parametrisation, since it means modifying some of the properties to adapt the model to its different applications. To facilitate this mechanism, some environments have so-called virtual equations which can be modified by the subcomponent without conflicts.

When a component can only have one supercomponent, it is referred to as simple inheritance. If components can inherit from more than one, this is called multiple inheritance. Most OOM languages cater to the latter; i.e., a component can inherit data and behaviours from one or more parents, designed and debugged beforehand. This capability lets new components be created by reusing parts from others created previously.

Polymorphism is a concept closely linked to the reuse of models. Polymorphic models are those that have interfaces with equivalent structures; furthermore, they also have the same degrees of freedom which means they can be used in the same context and interchanged without having to alter the rest of the system. Degrees of freedom are understood to be the difference between the number of internal variables of the model and the number of equations. Polymorphic models frequently have the same common supercomponent: that in which the interface is defined.

Aggregation is a strong form of association in which the object is formed by components. In OOM languages, all the modelling elements are components (or classes). As described above, a component can inherit from another or others and it can have multiple instances or copies of others internally. This fact reinforces the reuse characteristic since it enables components to be created on the basis of others that have already been developed. This paradigm is applied iteratively without limits. This aggregation of internal instances may hide the complexity of a final component from other components that have already been checked.

Abstraction consists in focussing on the essential aspects inherent to an entity and ignoring its accidental properties. In the development of a model, this means focussing on its characteristics, what it is and what it does, before deciding how it should be implemented. Abstraction is a way of dealing with the problem of complexity of large systems by making it possible for different specialists to work independently on different parts of the system model without having to know all the details about the rest of it. One way to facilitate abstraction is to differentiate, in each part of the model, between the interface and the internal description.

Libraries are the basic elements with which OOM languages organise the information they handle. The basic purpose of a library is to store a set of interrelated elements. EcosimPro includes different basic libraries that can be modified by the user. The power of an environment lies in the number and quality of its libraries. In addition to keeping the modelling task well organised, libraries provide the modelling environment with other services such as:

- Checking for obsolete elements (components, ports, data,...) that must be recom-piled.

- Encapsulating elements, enabling different libraries to contain elements with the same name.

Figure 1.17 illustrates a sample showing the sketch of a hydroelectric power plant modelled with EcosimPro based on the prior modelling of its individual elements.

This is how, in the initial phase, the individual elements must be modelled and validated (i.e., compare their validity range with the real system) until components are developed. As the next chapter shows, these components can be modelled based on their constitutive equations or on their behaviour curves. The latter were used to model this particular case, based on the performance curves obtained experimentally.

![](images/7ac7a747ff978251e78bcf295b95bbc9ffb7477afe803d3097ab7183b5286d32.jpg)  
Figure 1.16

Photographs of hydroelectric power plants in the Guadalquivir basin (Spain).

EcosimPro diagram of the complete power plant.

Figure 1.17   
![](images/1bebfae10911d7c08af3b48f4c386944a7e96436b33e773fd2cc032bdbc85cee.jpg)  
Schematic of a combined cycle power plant.

Another example of the use of libraries that demonstrates the multidisciplinary nature of EcosimPro is the modelling of a combined cycle power plant. This basically consists of four elements: a gas turbine, a heat recovery steam generator, a steam turbine and the control structure.

![](images/abc1ea097d6f816039e1bbab89eb2b5bf25fd52cf7cf254a0af502ed4449a185.jpg)  
Figure 1.18

The following figures show the change in system flows and pressures.

![](images/43ffd4cb91e9b810d033000c16f632a5d59bdd95cc4b5801e8369bf224fcf7d4.jpg)  
Figure 1.19

Change in system flows.

![](images/8358e5b7e61a52368979aee760369cd56812d6e648c181f1bd01f76b56d42400.jpg)  
Figure 1.21, Figure 1.22 and Figure 1.23 illustrate other examples of aggregation. The first contains a photograph and the EcosimPro sketch of a Kaplan turbine used in these types of hydroelectric power plants.

Figure 1.20

Change in system pressures.

Figure 1.22 illustrates the previously created and validated Kaplan turbine component, to which its control elements have been added.

All these elements can be grouped in a single component in order to simplify the subsequent model of the complete plant. This new component symbol, illustrated in the figure below, keeps specific characteristics hidden and keeps as connection interfaces those necessary for the complete configuration; in this case, these are the reservoir elevation and the Kaplan unit inlet and outlet flows.

Change in system pressures.

![](images/1a33e48e5a94c4c885472eb94a77216aaf3b2b76da6697fc9fa4745a71152d71.jpg)  
Figure 1.21

Figure 1.22   
![](images/e2c74f709d99df80d356b8e91aac3e9c29136e91090f50b275c73c7ecdf8115c.jpg)  
Kaplan turbine and its control elements.

Figure 1.23   
![](images/b23fe4d40c3c47804be3a364193f42a4661e562bd39fab94a361ef67d95f4028.jpg)  
Kaplan unit.

![](images/ee5d52791d531e0b14bbec02c478aa22a98d7ee88256d7fa922e3ef4ca6208d0.jpg)

A final example that also corresponds to a real system is the modelling of an Environmental Control and Life Support Systems (ECLSS) library.

Multiple processes are used in ECLSS library: fluid flow, heat transfer, chemical reactions, electro-chemical, biological, etc. As a result, EcosimPro is designed as a multidisciplinary and flexible tool that can be easily adapted to simulate very different kinds of processes and systems.

Figure 1.24   
![](images/936c8d922e58e8fe904268efd0c839c67f9ab9d66ca12358cc282e373f574710.jpg)  
EcosimPro Model of the Attached Pressurized Module (APM) Cabin Loop, one of the major elements of the Columbus.

Object oriented modelling languages must provide sentences that allow both worlds to be modelled: the continuous and the discrete. With continuous modelling, the user expresses the physical model concrete mathematical equations. These equations can be algebraic or differential with respect to time. They must be processed and sorted so that the final model performs an optimum calculation of the unknown variables of the system. To do this, the OOM languages resort to numerous preprocessing algorithms which include checking the system peculiarities, selecting the boundary conditions and detecting whether or not it is a high index problem. In addition to discovering these problems, the equation preprocessing must try to solve them itself. Simulation environments occasionally ask modellers for a certain amount of help to solve some of the problems detected. All these characteristics will be described in the chapters that follow.

But not only must they permit continuous formulation, any physical model built with continuous equations will at some point have a discrete behaviour. For example, a ball bouncing on the floor can be simulated with dynamic equations, but the most important thing is to take into account what happens when it hits the floor and how to handle this event. OOM languages should thus provide tools that deal with this fact. Each type of continuous behaviour is associated with a series of events that are being continuously checked. When one occurs, a series of associated actions is executed. This means that the components are modelled using both modelling methods: continuous and discrete. It should be the job of the tool to ensure that both parts of the model are executed in a coordinated fashion.

Object oriented languages allow three types of sentences: sequential, discrete and continuous; i.e., they allow all the types of models described previously to be built. As will be seen further on, the syntax of EcosimPro allows sections for each of these

types of sentences. Sequential sentences are those that are executed one after the other. Discrete sentences must be in their own section and are executed in the light of certain events. Continuous sentences are those that are repeated at each instant of integration and support most of the preprocessing, such as the sorting of equations, the detection of algebraic loops, etc.

The advantages of OOM methodology therefore seem clear and can be summarised into the following points:

- The modeller encapsulates the data and the behaviour in individual components.   
- A component hides complexity, only making part of its characteristics public.   
- The public interface comprises parameters, ports and data. The local variables, discrete events and equations are private.   
The components can be reused.   
- A component can contain equations that may or may not be inserted in simulation time, depending on the parameters that pass on to the component.   
- The format of an equation is declarative: the algorithms transform them to solve them in the best possible way.

In addition, another consideration can be added to the revolution brought about by the OOM: modelling is non-causal. In other words, when a component is modelled, the causality of the equations is not given. This causality will have to be resolved before reaching the simulation phase. EcosimPro automatically takes care of this. The component libraries can therefore be reused in any situation.

Further emphasis will be placed on all these characteristics in the following chapters. Moreover, Chapter 6 describes how to connect EcosimPro to other tools and programs. In fact, this is one of its main qualities.

![](images/ef1a63ac25ff216a4b673bda75bb2fcae66b67bd90a369e273360c0243685b3f.jpg)

# How to Download EcosimPro

A free version of EcosimPro can be downloaded from the internet. Its only limitation is the number of equations that can be modeled. To obtain this free version of EcosimPro, visit the website www.ecosimpro.com and click on "Download".

You can also download all the examples of this book and play with them.

# First Steps with EcosimPro

Chapter

2

2.1

# First Order System

This first example shows how to use EcosimPro to numerically solve a first order differential equation. To do so, the first step is to create a simple component. Components are the basic elements of any EcosimPro simulation. The power of this modelling and simulation environment lies in its capability to handle complex systems involving either a single component that may have numerous equations, or multiple components that will be connected to form other, larger components. But EcosimPro can also be used as a simple solver of algebraic equations that do not involve any differential equations, as well, of course as a great component that includes all the foregoing cases. Systems involving algebraic and differential equations (ODEs) are called differential algebraic equations (DAEs). EcosimPro is very useful as a solver of DAEs.

From the point of view of system dynamics, and returning to our first example, this equation can be viewed as a system with one input and one output. The dynamics of which is expressed by the following first order differential equation:

$$
y ^ {\prime} + a y = b u \tag {2.1}
$$

where $a$ and $b$ are constant coefficients of the differential equation, $u$ is the input and $y$ is the output of the system.

Before the modeller starts to create the component, he needs a Workspace where he can group the models, libraries, simulations, etc. There are different alternatives: the first

consists in creating a new workspace through File > New Workspace. Another possibility is to use a pre-existing one such as the DEFAULT workspace, which is the most convenient way to start in this example. Going to File > Open Workspace or pressing Ctrl+W will open a window such as the one in Figure 2.1, where the workspace DEFAULT can be chosen. Then click on Ok.

Selection of workspace.

![](images/765e25fea7c7a8de603cf405430d6ba7dda5bd0b69194f7db286a45d231bd73a.jpg)  
Figure 2.1

The libraries contained in this workspace will now appear in the top left of the screen. Libraries are sets of components grouped by their subject, by affinity, or simply by whim. The EcosimPro basic package includes a series of libraries and other, more developed ones can be acquired independently. How to use the components included in these libraries is addressed in detail in Chapter 3 of this book.

Every component must be included in a library. So, to continue with the same component, the modeller once again selects from two alternatives: create a new library through File > New > Library or use an existing one. For the present example, the second option is chosen and a list of available libraries appears. The modeller now selects the library DEFAULT_LIB, which includes examples described in the EcosimPro manuals and featured further on in this book.

Library selection.

![](images/c7c0b896e6a37edd07d5a33d0adb62d5a58e5e5c701e016f3da3cb47e4572ee5.jpg)  
Figure 2.2

Next, the modeller chooses the type of view. The three options are displayed in the drop-down list on the menu bar, as in the figure below.

![](images/0d37d763f0fd99456918ff6b66ba03ec0f9d2c581110617bb08673edd5d5cae0.jpg)  
Figure 2.3 Views.

What are these three views? The first, Code View, is for adding, reading, and modifying the code of developed components. The second, Schematic View, allows the modeller to use a graphics environment to create components by adding other, more basic components. More information on the Schematic View will be provided further on. The last option, the Simulation View, can be accessed once the component has been created, through one of the two options offered by the environment: either from textual components created through Code View, or from graphical components created through Schematic View. In this way, EcosimPro perfectly distinguishes two aspects of the art of simulation: on one hand, the model is created in whatever way is appropriate and, on the other, experiments are run with it; ie, it is simulated.

By choosing the Code View, the modeller can start writing the component code. It can also be accessed by pressing Ctrl+F9. By default, the application starts in Schematic View.

The modeller can now start to build the example system model. First, create the file which will contain the component code. From the main window of EcosimPro, select File > New > Source File, or press Ctrl+N, or click on the New icon on the toolbar. In the Name field, enter a name for the file containing the component code.

![](images/0f4f1f2f5aaec20f8864203926d8e972d8e08775ab1be96f5acc85f7f3897ea8.jpg)  
Figure 2.5 File with the component in EL.

Fig File name window.

Once the library DEFAULT_lib has been selected and the file name (in this case "order1") entered, press Ok to open a dialogue box on the left of the display. This is where to write the component code in EL, the language used by the EcosimPro environment.

Figure 2.5 illustrates the component in EL. The whole code is written between the reserved words COMPONENT and END COMPONENT.

COMPONENT order1 DATA REAL a=1 REAL b=1 DECLS REAL y, u CONTINUOUS $y^{\prime} + a^{*}y = b^{*}u$ END COMPONENT

There are now several different parts between COMPONENT and END COMPONENT.

There is a DATA section for including the data that EcosimPro will handle, such as known quantities, or constant coefficients such as the value of a resistor or the diameter of a pipe. These data must always have a concrete value before starting simulation and a default value must therefore be assigned in its definition. This can be modified by the user before or during simulation. Coefficients $a$ and $b$ have been declared as real and equal to 1 in this section and will therefore not be taken into account as variables to be calculated by EcosimPro.

The model input and output variables $u$ and $y$ appear in the DECLS section of declarative variables, so they are either dynamic variables for the EcosimPro equation solver to calculate, or they are boundary variables the user will have to specify in the experiment.

The differential equation that describes the dynamic behaviour of the first order system is stated in the CONTINUOUS section. It includes all the equations that involve variables which continuously change throughout time. The actual differential equation appears in this case.

It should be pointed out that when writing these types of equations, the modeller need not consider the order in which they are declared or the causality they are assigned: the EL language is ACAUSAL. The mathematical core of EcosimPro will subsequently take charge of that. How it does this is explained in Chapter 5 of the manual, which, though interesting reading, does not have to be read to run a simulation. Suffice to say that EcosimPro suitably rewrites the equations; how it does so need not concern the user. Therefore, in this case the differential equation may have been written in any of the following ways, among others:

$$
y ^ {\prime} = b u - a y \tag {2.2}
$$

$$
b u = \gamma^ {\prime} + a \gamma \tag {2.3}
$$

$$
u = \left(y ^ {\prime} + a y\right) / b \tag {2.4}
$$

$$
b u - \gamma^ {\prime} = a \gamma \tag {2.5}
$$

$$
\gamma = \left(b u - \gamma^ {\prime}\right) / a \tag {2.6}
$$

Before running the simulation, the modeller must instruct EcosimPro to check the syntax of the model created. This is known as compiling the component. To do so, in the bottom left-hand window, just under the libraries, right-click on its name order1.el and select Compile.

If the code is correct and there are no errors, the message "Compilation Ok" will appear in the output messages window at the bottom of the screen. However, if there

![](images/ae5dc3b96d285def0bc9d9bb2e183e4a1d950861fc0d540b3b1fb1c5cf82172e.jpg)

# Figure 2.6

Compiling a component.

are any errors, they will be displayed in the Output messages window indicating the cause. Clicking on an error will automatically move the cursor to the erroneous line so that it can be corrected and compilation can continue.

![](images/924c3008ae1295d09c5c7debb144ebaa29914d0e8e8c77fa94e0942e12e34ce7.jpg)

# Figure 2.7

Output messages window.

Use the Items tab of the bottom left-hand window to check that the component has been added to the library DEFAULT_lib.

![](images/a77f2f4d7fd0c6062268e28e35a8ed6d5d90b122eacf6cb495d6500ef1af4057.jpg)

# Figure 2.8

Items window.

The following is a general view of the screen summarizing what has been seen so far:

![](images/72d700684f7f11e03a7c8eeadf8ec62302cfaa6fa4346805d8300da4303535bf.jpg)  
Figure 2.9   
General view.

The main window is divided into four parts:

1. Libraries included in the workspace, top left.   
2. Component code, top right.   
3. Files included in the library, bottom left.   
4. Output messages window, bottom right.

The bottom left window displays the files contained in the open library. There are four tabs: Files, Items, Partitions and Experiments, as illustrated below.

![](images/cb52a4ab015cff9804998338095c1ddac17808c0990b4fe8c54d891713b2bf78.jpg)  
Figure 2.10   
Display with the tabs Files, Items, Partitions and Experiments.

As mentioned previously, the first tab contains the files that have been created in the library. In it is the file order1.el, which includes the previous component. When compiled in accordance with the previous procedure, the integrity of the model is verified and the component named order1 is generated and appears in the window accessed by

clicking on the Items tab. In the example at hand, it has the same name as the file where it has been saved. However, this is not always the case: the file name and the component name may not necessarily coincide. Furthermore, often several components are created in a single file. When this file is compiled, they will all appear under the Items tab.

The third tab, Partitions, also has one element for each file. The one being created here, order1, is already present. It was mentioned above that EL is an acausal language. The equations have to be re-sorted bearing in mind which variable is to be solved. This is called causality assignment. In addition, the equations need to be sorted so as to obtain an executable model. For example, it is possible to have a model with the following equations which include Newton's Law:

$$
F - m * a = 0
$$

$$
\sin (t) - a = 0
$$

$$
m = 1
$$

Clearly, to execute this model in a simulator, the equations would need to be written like this:

$$
a = \sin (t)
$$

$$
m = 1
$$

$$
F = m * a
$$

so that everything appearing after the equals sign in each equation is calculated beforehand.

A model can have dozens of equations that have been written in an arbitrary order. But to run a simulation, these equations must be in an order that is not arbitrary. All these mathematical operations prior to running the simulation will be addressed in Chapter 5, and they are generally described as "generating the partition". However, there is no need for the modeller to worry: EcosimPro does it automatically.

Coming back to the model, right-click on the Partitions tab and select the option Default Partition. Give the partition a name and click Ok.

Figure 2.11   
![](images/05089d2223f21795f104066103eb534ee891ace1bb3d6ddb08eaa29f14872320.jpg)  
Creation of the Default Partition.

This generates a default mathematical model for the component. Selecting New Partition and right clicking on the option Validate verifies that the partition is correct and an experiment can therefore be created for it.

Validation of the Partition.

![](images/88e130c9560e55021bd642f2706e044bad3a4ae88bb3dff0bdc10095d5a9f03a.jpg)  
Figure 2.12

This operation finishes the modelling task. A model has been created. It is now possible to start running simulations with it by changing to the Experiment tab, right clicking on the experiment item and selecting the Play option.

It can also be done by changing to Simulation View using the menu on the left of the tool bar or by pressing Ctrl+F11.

Go to Simulation View.

![](images/e3bf8d6ba92697a91e5e60a38b551b6b06acd6fd0c2531505672d1712f82e4cf.jpg)  
Figure 2.13

The bottom of the window changes and now only displays the different partitions of each component. To create a new experiment, right-click on the partition order1. default and select New Experiment.

New experiment.

![](images/41d2e82811f5938e50bab85312d34201a264a5b19e67a771b388ba43b08931e6.jpg)  
Figure 2.14

Giving the experiment a name-for example, "exp1"-and clicking Ok creates a default experiment whose code will automatically be displayed in the editing window.

![](images/3eac3928d062e627110c182124ab0a206e4c5739f817693ba83fc90021e36c4b.jpg)  
Figure 2.15

General view of the window after creating the new experiment.

The experiment file commences with EXPERIMENT exp1 ON order1.default which indicates that the file is an experiment called exp1 on the previously created partition order1.default.

Furthermore, it has three clear parts in this case: INIT, BOUNDS and BODY, which are briefly clarified below:

INIT: the variables that EcosimPro identified as state variables and algebraics during the creation of the partition are initialized in this part. The default value is $y = 0$ , but it could be any value the modeller wants.

BOUNDS: when creating the partition, EcosimPro has detected that one of the variables cannot be solved with any equation, and it is not defined in any other way, and it is not a state variable. In this case it characterises it as a boundary variable. As in the previous case the default value is $u = 0$ , but it could be any value the modeller wants even a time dependent function.

BODY: this is the body of the simulation. By default the variable TIME is set to zero, the simulation end time, $TSTOP$ , is 15 time units (e.g. seconds), and the communication interval is 0.1 time units. When these values are defined, the simulation starts with the function INTEG().

Some modifications will be made to the experiment file. Initially $u$ will be made equal to one unit, integration will be 10 seconds, the value of $u$ will be changed to zero and integration will continue up to 15 seconds.

# Figure 2.16

Modification of the experiment file.

```sql
EXPERIMENT expl ON order1.default  
DECLS  
INIT  
-- State variables  
y = 0  
BOUNDS  
-- Set expressions for boundary variables: v = f(t;...)  
u = 1  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 10  
CINT = 0.1  
INTEG()  
u = 0  
TSTOP = 15  
INTEG()  
END EXPERIMENT 
```

Basically, this experiment integrates the model from 0 to 10 seconds with a communication interval of 0.1 seconds. Then, after changing the value of the boundary variable $u$ , integration continues up to second 15. A text file called reportAll containing all the values of the variables during the simulation is also generated.

After saving the experiment, the simulation is run by right clicking on it and selecting the option Simulate in Monitor.

# Figure 2.17

Going to Simulate in Monitor.

![](images/fa9e3af8bd5cceba63964709e4e970ccb46f507a5ee497ac61044884c3f19967.jpg)

The experiment on the model is automatically compiled in $\mathrm{C}++$ and in the event of a fault, an error message will appear. EcosimPro directly generates an executable simulation file. Two things occur: on one hand, several messages appear in the message window indicating the names of the files generated in $\mathrm{C}++$ ; and, on the other—and this is what is interesting—a new window opens: the EcosimPro Monitor.

![](images/5b9499b4de3b0a1b3a01374ac75734afb9737a0d4ee027b685132d33cd9fca1b.jpg)  
Figure 2.18

EcosimPro Monitor display.

As seen in the above figure, the window is initially empty. Add a new graphics window by clicking on the New Plot icon on the toolbar:

![](images/91b83a9f6c935999f077cdf217b9aebc04cd66e2f3620d67d65180b0438e88df.jpg)

Any variable can be selected in the window illustrated in Figure 2.19. In this case the example modeller selects variables $u$ and $y$ , and then clicks on Ok.

![](images/4087fb04c9d3591d4313db7e38f0e6630752b9071d67ad2d024a12ba42057b0c.jpg)  
Figure 2.19

Selection of variables to be plotted.

On the right of the EcosimPro Monitor, a Watch variables window opens to monitor the behaviour of the different variables in simulation execution time. Add the variables $u$ and $\gamma$ by right-clicking in that area and selecting the option Edit Watch.

# Figure 2.20

Edit Watch variables.

![](images/e74e69069aea788a2dd4b8c10aa54c28466dba84a7e5dc9192d07f27c6c2422b.jpg)

In the Select variables to show window, select the variables $u$ and $y$ again and then click on Ok.

# Figure 2.21

Select variables to show.

![](images/209c0095be6e49244839f7974ddbb78edf7a51bb9ef0bd0f38373bf99912c07f.jpg)

Lastly, the modeller runs the simulation by clicking the Play icon on the toolbar. The variables can be seen to change in the graphics window Tab_1, and their numerical values are shown in the window on the right, as illustrated in the following figure:

# Figure 2.22

General view after the simulation.

![](images/4ea944a28f3d16334f1d17710c5da183058cf1cc2afebcf7c06a281e470e4f4e.jpg)

The results of the simulation are saved in a text file called reportAll.rpt, as mentioned previously. To see the results of this experiment, go back to the main EcosimPro screen, and in the bottom left window right-click on exp1 and select the option View Reports. Another window opens. Select the aforementioned file from the list.

![](images/f67e4b909dea8b9c04cd440698e3a9ce41aa8cf80cbd7729a2b8bb2729305a7d.jpg)  
Fig Reports.

Figure 2.23 Going to View Reports.

This file contains the values of all the model variables in each communication interval. It is also compatible with Microsoft Excel.

<table><tr><td colspan="7">Experiment: exp1 Library: DEFAULT_LIB Component: order1 Partition: default
User: Juan Date: 12/04/09 Time: 14:23:40
Library dependency list: DEFAULT_LIB V1.0
Programme &amp; Version: EcosimPro V4.4.0</td></tr><tr><td>LABEL STATUS</td><td>TIME</td><td>a</td><td>b</td><td>u</td><td>y</td><td>y&#x27;</td></tr><tr><td>transient-1</td><td>INTEG_BEGIN</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0 1</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.1</td><td>1</td><td>1</td><td>1</td><td>0.0951631579 0.904836842</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.2</td><td>1</td><td>1</td><td>1</td><td>0.18126926 0.81873074</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.3</td><td>1</td><td>1</td><td>1</td><td>0.259180809 0.740819191</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.4</td><td>1</td><td>1</td><td>1</td><td>0.329678861 0.670321139</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.5</td><td>1</td><td>1</td><td>1</td><td>0.393468478 0.606531522</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.6</td><td>1</td><td>1</td><td>1</td><td>0.451187372 0.548812628</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.7</td><td>1</td><td>1</td><td>1</td><td>0.503413513 0.496586487</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.8</td><td>1</td><td>1</td><td>1</td><td>0.550669827 0.449330173</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>0.9</td><td>1</td><td>1</td><td>1</td><td>0.593429014 0.406570986</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1</td><td>1</td><td>1</td><td>0.632118954 0.367881046</td><td></td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1.1</td><td>1</td><td>1</td><td>1</td><td>0.667127142 0.332872858</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1.2</td><td>1</td><td>1</td><td>1</td><td>0.698804042 0.301195958</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1.3</td><td>1</td><td>1</td><td>1</td><td>0.72746584 0.27253416</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1.4</td><td>1</td><td>1</td><td>1</td><td>0.753400507 0.246599493</td></tr><tr><td>transient-1</td><td>IS_CINT</td><td>1.5</td><td>1</td><td>1</td><td>1</td><td>0.776867322 0.223132678</td></tr></table>

The modeller can also view a file that contains all the simulation events, $\exp 1.log$ . html, selecting the option View Log just under the option View Reports.

In the previous experiment the value of $u$ is changed when integration stops. The modeller may occasionally want to give a boundary variable a changing value as a function of time, such as a sine function, cosine, step pulse, sawtooth, etc. This can be achieved with different EcosimPro functions while configuring the experiments. In the previous example, the boundary variable $u$ may be expressed as if $u$ were equal to one unit plus a negative unit pulse at 10 seconds. Therefore, the BOUNDS section may be modified as illustrated in the following figure, obtaining the same results as before.

# Figure 2.25

Modification of Bounds.

```sql
EXPERIMENT exp2 ON order1.default
DECLS
INIT
-- State variables
y = 0
BOUNDS
-- Set expressions for boundary variables: v = f(t;...) 
u = 1 - step(TIME,10)
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

The same result can also be obtained by modifying the original component, as illustrated in the figure below. When the experiment is generated, the BOUNDS section is seen to be empty since, in this model, the variable $u$ is defined.

# Figure 2.26

Another option for modifying Bounds.

```txt
COMPONENT order1b  
DATA  
REAL a=1  
REAL b=1  
DECLS  
REAL y,u  
CONTINUOUS  
y' + a*y = b*u  
u=1-step(TIME,10)  
END COMPONENT 
```

```txt
EXPERIMENT expl ON order1b.default  
DECLS  
INIT  
-- State variables  
y = 0  
BOUNDNS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

# 2.2

# Parabolic Shot

The next example illustrates how to establish different initial conditions in a simulation with EcosimPro. The example model shall be one that includes the dynamics of projectiles from a canon in the American War of Independence which had the following characteristics:

- Its friction, both on the horizontal and the vertical component of movement, was a force proportional to the product of the modulus of projectile velocity multiplied by its component on each of the axes of movement. The proportionality constant in this friction was $r = 2.3E - 5$ .   
- The mass of the projectile was $m = 1$ kg.   
The velocity was $600~\mathrm{m / s}$

Let us now look at different shot angles.

Before creating the component, the modeller must open a workspace. It can be an already existing one, as in the previous example, or a new one started from scratch, as in the following case. From the menu bar at the top of the screen the modeller selects File > New Workspace and will call it Examples.

Now go to File > New > Library to create a library in the new workspace and call it Libreria.

The modeller enters the example through File > New > Source File and calls it Shot. A file called shot.el appears under the Files tab in the bottom left window as in Figure 2.27 below.

Figure 2.27   
![](images/ec044d89cc2eebfa59d0bcec78ace45e4989c42f370d5dbb2830e70cb65c9fb3.jpg)  
General view of EcosimPro's main screen.

There is also a file called version.el which is directly generated by EcosimPro when starting to define components in a library. This is the mechanism EcosimPro uses to define library versions. It consists of a file with a special structure called #LIBRARY_INFO, which includes information on the library (version, data, author and comments). Such information will appear when generating documentation on the library, reports, etc. Figure 2.28 shows a library version file.

# Figure 2.28

Library version.

C:\EcosimPro\USER_LIBS\LIBRERIA\sources\version.e1 --Define the version，date，author and comments associated to this library #LIBRARY_INFO #VERSION $=$ "0.0" #DATE $=$ "20/2/2008" #AUTHOR $\equiv$ "UCO" #COMMENTS $\equiv$ "Modelling Examples" END #LIBRARY_INFO

Before the new component is entered, thought must be given to the specifications of the problem. The problem is broken down into two: one for each coordinate axis, $x$ and $y$ . Along the $x$ axis the movement equations are described by the following equation:

$$
m \cdot a _ {x} + r \cdot v _ {x} \sqrt {v _ {x} ^ {2} + v _ {\gamma} ^ {2}} = 0 \tag {2.7}
$$

and along the $\gamma$ axis:

$$
m \cdot a _ {\gamma} + r \cdot v _ {\gamma} \sqrt {v _ {x} ^ {2} + v _ {\gamma} ^ {2}} + m g = 0 \tag {2.8}
$$

where $m$ is the mass, $a_{x}$ is the acceleration along the $x$ axis, $a_{y}$ is the acceleration along the $y$ axis, $\nu_{x}$ is the velocity along the $x$ axis, and $\nu_{y}$ is the velocity along the $y$ axis.

They may be written in the file with this syntax:

$\begin{array}{rlr}{\bf m}^{\star}{\bf x}^{\prime \prime} + {\bf r}^{\star}{\bf x}^{\prime}\star \mathrm{sqrt}({\bf x}^{\prime \star 2} + {\bf y}^{\prime \star 2}) & = & 0\\ {\bf m}^{\star}{\bf y}^{\prime \prime} + {\bf r}^{\star}{\bf y}^{\prime}\star \mathrm{sqrt}({\bf x}^{\prime \star 2} + {\bf y}^{\prime \star 2}) & + & {\bf m}^{\star}{\bf g} = 0 \end{array}$ // movement along the x axis // movement along the y axis

Or they may be written like this:

```javascript
ax=x' // acceleration along the x axis  
ay=y' // acceleration along the y axis  
vx=x' // velocity along the x axis  
vy=y' // velocity along the y axis  
m*ax + r*vx*sqrt(vx**2+vy**2) = 0 // movement along the x axis  
m*ay + r*vy*sqrt(vx**2+vy**2) + m*g=0 // movement along the y axis 
```

To illustrate that a file can contain more than one component, both ways shall be used, creating a component for each one and writing them in the file. The first component can be called shot1. The modeller must now add the three existing DATA variables $r$ , $g$ and $m$ , as well as the two DECLS variables $x$ and $y$ . He calls the second component shot2. It has the same DATA variables and six DECLS variables $ax$ , $ay$ , $vx$ , $vy$ , $x$ and $y$ . All variables of both components are REAL. Thus:

```txt
COMPONENT shot1  
DATA  
REAL r=2.3e-5  
REAL m=1  
REAL g=9.81  
DECLS  
REAL x, y  
CONTINUOUS  
m*x' + r*x'*sqrt(x'*2+y'*2) = 0 // Movement on X  
axis  
m*y' + r*y'*sqrt(x'*2+y'*2) + m*g=0 // Movement on Y  
axis  
END COMPONENT  
COMPONENT shot2  
DATA  
REAL r=2.3e-5  
REAL m=1  
REAL g=9.81  
DECLS  
REAL ax, ay, vx, vy, x, y  
CONTINUOUS  
ax=x' // X component of acceleration  
ay=y' // Y component of acceleration  
vx=x' // X component of velocity  
vy=y' // Y component of velocity  
m*ax + r*vx*sqrt(vx'*2+vy'*2) = 0 // Movement on X axis  
m*ay + r*vy*sqrt(vx'*2+vy'*2) + m*g=0 // Movement on Y axis  
END COMPONENT 
```

# Figure 2.29

Two components in the same file.

Next, its integrity must be verified by compiling as in the previous example by selecting the file under the File tab in the bottom left window. This can also be done by pressing F7 or clicking the Compile icon on the toolbar.

![](images/3c418e2cfd8ff5a8823ca90662e2be391cedaa15b7f61dd378df383adae51d31.jpg)

# Figure 2.30

Compile icon on the toolbar.

Compilation Ok appears in the output messages window.

As in the previous example, the modeller goes to the Partition tab, where two new names are shown: shot1 and shot2. The partition is generated by default, but only for the component shot1.

If Simulation View is selected, the new partition appears as shot1.default in the bottom left window. Right-click on it and select the option New Experiment. Call it exp1 and in it write the following code:

# Figure 2.31

Code for the experiment.

```txt
EXPERIMENT expl ON shot1.default
DECLS
    REAL velocity=600
    REAL pi=3.1415
    REAL angle=10
INIT
    -- State variables
    x = 0
    x' = velocity*cos(angle*pi/180)
    y = 0
    y' = velocity*sin(angle*pi/180)
BOUNDNS
BODY
    REPORT_TABLE("reportAll", "*")
    TIME = 0
    TSTOP = 20
    CINT = 0.1
    INTEG()
END EXPERIMENT 
```

Two new variables have been introduced that correspond to the initial velocity of the projectile, as well as the angle of the canon. This is carried out in the DECLS section.

Also included are new initial conditions for the state variables; the initial position as the origin of coordinates $(x = 0, y = 0)$ and the initial velocities along each axis as a function of the angle of the canon and of the velocity of the projectile. This is carried out in the INIT section.

Lastly, the simulation end time $TSTOP = 20$ is all that is added by default to the BODY section.

Click the Simulate icon on the toolbar or press F6. Now a New Plot can be added. Note that, in this example, more interesting than the plot of the variables as a function of time is the spatial plot of the $y$ versus $x$ . The modeller selects variable $x$ as the $x$ axis on the plot by selecting variable $x$ with the mouse so that the complete row is highlighted in blue (taking care not to tick the left-hand check box) and clicking Select on the bottom right. To select the variable to be drawn, in this case $y$ , tick the associated check box to the left and then click Ok.

# Figure 2.32

Selecting variables.

![](images/95bb8b7a61f44fa19d2f33f8e4e938f95970259ad4b84c69f460aba7985e456f.jpg)

Next, click Play and obtain:

![](images/4267b5bfdf6314821689899a686202c8dd7368a67f2f0c5e989a7951b68dce42.jpg)  
Figure 2.34

Figure 2.33

Curve of parabolic shot.

Different angles of shot can be superimposed on the same plot by modifying the BODY section of the experiment in the following way. For security it should be as a new experiment, such as $exp2$ .

```txt
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 20  
CINT = 0.1  
INTEG()  
angle = 30  
RESET()  
TIME = 0  
TSTOP = 60  
INTEG()  
angle = 50  
RESET()  
TIME = 0  
TSTOP = 80  
INTEG()  
END EXPERIMENT 
```

Modification of the experiment code.

What has been added? Two new sets have been included, one for each angle required. So in this case there is the original $10^{\circ}$ angle plus the $30^{\circ}$ and $50^{\circ}$ angles. Each time the angles are changed the modeller must run the command RESET() to reset the state variables. This is necessary so that all the lines in the INIT section are executed again:

$\mathrm{x} = 0$ $\mathbf{X}' =$ velocity $\star$ cos(angle $\star$ pi/180)   
y $= 0$ $\mathrm{Y}' =$ velocity $\star$ sin(angle $\star$ pi/180)

which depend on the angle variable modified in the BODY section.

The time must also be set to zero with the statement $TIME = 0$ . The simulation end times can also be changed; in this case they have been selected as 60 and 80 seconds.

When the simulation is run, the following plot is displayed, superimposing the different shot trajectories.

# Figure 2.35

Superimposed plots of the parabolic shot.

![](images/6bb8f48b64b4cf2d001b21bca4a987d4b8e38d570790f535798d1643e144e5d3.jpg)

This can be achieved more elegantly using the FOR loop in the BODY section. It can be modified as illustrated below.

# Figure 2.36

Modification of the experiment to superimpose plots.

BOUNDS   
BODY   
REPORT_TABLE("reportAll","*") FOR(angle $= 10$ ;angle $<  70$ ;angle $\equiv$ angle $+10$ RESET() TIME $= 0$ TSTOP $= 60$ CINT $= 0.1$ INTEG() END FOR   
END EXPERIMENT

As can be seen, the FOR loop is repeated for angle variable values from 10 to 60. The statements have been rearranged so that each time the experiment enters the FOR loop, first of all the state values are restored to their initial values which, as mentioned above, depend on the value of the angle variable (Figure 2.37).

As the time response of the previous plot shows, something can be improved: the projectile does not stop when it reaches the ground. To improve this, one of the options is to go back to the model and modify it as follows, adding what is called a state event (Figure 2.38).

What has been added? There is a new section called DISCRETE which includes any part of the model that is run only at certain moments of the simulation. When is

Figure 2.38   
![](images/2b41580f5f9166513624ced4019b0956e1a51162fae5fd72249ca45f6affa066.jpg)  
Result of the experiment with superimposed plots.

Figure 2.37

COMPONENT shot3 DATA REAL r=2.3e-5 REAL m=1 REAL g=9.81 DECLS REAL x, y DISCRETE WHEN (y<0) THEN STOP "The projectile reached the floor" END WHEN CONTINUOUS $\mathrm{m}^{*}\mathrm{x}^{\prime \prime} + \mathrm{r}^{*}\mathrm{x}^{\prime \prime}\mathrm{sqrt}(\mathrm{x}^{\prime \prime\ast 2} + \mathrm{y}^{\prime \prime\ast 2}) = 0$ //Movement on X axis $\mathrm{m}^{*}\mathrm{y}^{\prime \prime} + \mathrm{r}^{*}\mathrm{y}^{\prime \prime}\mathrm{sqrt}(\mathrm{x}^{\prime \prime\ast 2} + \mathrm{y}^{\prime \prime\ast 2}) + \mathrm{m}^{*}\mathrm{g} = 0$ //Movement on Y axis END COMPONENT

Component state event.

it run? It can be executed when a state variable crosses zero (state event), when the time has a specific value (time events) which, in turn, may or may not be periodical,... An analysis of this will be given later as and when the models described so require. In this case the WHEN statement has been added. It evaluates a condition and, if fulfilled, executes the part of the code included between WHEN and END WHEN. In this case the STOP statement is executed, which stops the experiment.

If it is compiled, the partition is generated and the experiment is created (Figure 2.39 may be helpful) obtaining the plot illustrated in Figure 2.40 when simulated.

Execution now stops just when the projectile reaches the ground, displaying in the Output messages window the phrase previously entered in the component along with the STOP statement: ie, "the projectile reached the ground".

To link different shots as in the previous cases, it would be ideal to start with the same previous experiment; ie, that in Figure 2.36.

This, however, does not work: the simulation stops when it reaches the first impact; in other words, at the first execution of the STOP statement. Still, this problem can

# Figure 2.39

Experiment for the component state event.

```txt
EXPERIMENT exp1 ON shot3.default
DECLS
REAL velocity=600
REAL pi=3.1416
REAL angle=10
INIT
-- State variables
x = 0
x' = velocity*cos(angle*pi/180)
y = 0
y' = velocity*sin(angle*pi/180)
BOUND
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 120
CINT = 0.1
INTEG()
END EXPERIMENT 
```

Plot of parabolic shot with state event.

![](images/10a1c1e822e9af2763155504bd7417793619bf2d758eae71bd864cde32a99e7f.jpg)  
Figure 2.40

easily be solved as follows. Since the objective is for the next shot to be integrated when impact occurs, care must be taken that when it does, the integration stop time TSTOP is equal to the value of the TIME variable at that instant. The component is modified as follows:

```txt
COMPONENT shot1  
DATA  
REAL r=2.3e-5  
REAL m=1  
REAL g=9.81  
DECLS  
REAL x, y  
DISCRETE  
WHEN (y<0) THEN  
TSTOP=TIME  
END WHEN  
CONTINUOUS  
m*x' + r*x'*sqrt(x'*2+y'*2) = 0 // Movement on X axis  
m*y' + r*y'*sqrt(x'*2+y'*2) + m*g=0 // Movement on Y axis  
END COMPONENT 
```

# Figure 2.41

Code of the parabolic shot component with state event.

This thus obtains the following plot when the previous experiment which included the FOR loop is executed.

![](images/e5c84086ca5c688411362b2926fef629b3e6f9d3a60261f81ac72f6474a1984d.jpg)

# Figure 2.42

Superimposed plots of parabolic shot with state event.

More simulations could be run to calculate which angle produces the maximum range, a classic linear problem, but not so simple in a nonlinear problem such as this. The figure illustrates that this maximum range takes place at a $40^{\circ}$ angle, but it could be refined somewhat more.

# 2.3

# Van Der Pol Oscillator

This example will implement the Van der Pol oscillator, which is a nonlinear system. The Van der Pol equation describes the behaviour of nonlinear electronic circuits such as those used in the first radios. This type of circuit was used in the days of vacuum

tubes. The tubes act like a normal resistor when the current is high and like a 'negative' resistor when the current is low. A circuit of this type therefore favours small oscillations and dampens big oscillations. This type of behaviour is known as relaxation oscillations. The equation that describes this systems is:

$$
x ^ {\prime \prime} - \mu \left(1 - x ^ {2}\right) x ^ {\prime} + x = 0 \tag {2.9}
$$

The constant $\mu$ measures the nonlinearity of the system. When it is equal to 0, the system is a harmonic linear oscillator, and as $\mu$ grows, the nonlinearity of the system increases.

To create this model in the workspace created in the previous exercise, the modeller goes to File > Open Workspace on the menu bar and selects the option EXAMPLES. From the top left window of the workspace he selects LIBRARY, which was also created in the canon exercise.

The new example can be added to this library by going to File > New Source File and calling it, for example, vanderpol. The component can now be created, the syntax of which is illustrated in the following figure:

Figure 2.43

Code of the Van der Pol oscillator component.

```txt
COMPONENT vanderpol  
DATA  
REAL mu=1  
DECLS  
REAL x  
CONTINUOUS  
x'' - mu*(1-x**2)*x' + x = 0  
END COMPONENT 
```

As in the previous examples, the syntax is checked during compilation; select the file under the file tab in the bottom left window, press F7, or click the Compile icon in the toolbar. Compilation Ok will appear in the Output messages window.

Next, following the necessary steps prior to simulation, go to the Partition tab to generate the default partition of the new component which should appear, called vanderpol.

Now change to Simulation View. The new partition vanderpol.default will be displayed in the bottom left window. Right click on it and select the option New Experiment. Call it exp1 and in the INIT section change the initial conditions of the two state variables $x$ and $x'$ to values other than zero; for example, 0.5 and 0.2, as illustrate the Figure 2.44.

Next, click on the Simulate in Monitor icon or press F6. A New Plot will be added illustrating the time evolution of the two system states, which are $x$ and its derivative $x'$ (Figure 2.45).

Click on the icon Play to obtain the plot illustrated in Figure 2.46.

This plot illustrates the time evolution of $x$ and its derivative for a $\mu$ value equal to 1. An alternative way of illustrating the system dynamics is by means of the phase

```sql
EXPERIMENT expl ON vanderpol.default  
DECLS  
INIT  
-- State variables  
x = 0.5  
x' = 0.2  
BOUNDS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

Figure 2.44

Code of the Van der Pol oscillator experiment.

![](images/7eb54825998c994bf52b63e478ffaf6ecda314260e89a8643954ff24be1340d9.jpg)  
Figure 2.45

Selection of Van der Pol oscillator variables.

![](images/9b549365e5df19f550451684aa0485764ce11f676833062882e70066236756bd.jpg)  
Figure 2.46

Time plot graph of the Van der Pol oscillator variables.

space concept. In this case, the phase space is the two-dimensional space formed by the position $x$ an its time derivation. As the system evolves in time, the system describes an orbit in said space. If system behaviour tends towards a fixed steady value, the trajectory in the phase space ends at a point. If system behaviour tends towards a periodic state, the trajectory is no longer a closed orbit called limit cycle.

The system state can be represented at each instant as a point in the phase space. This can be done by adding a New Plot which sets $x$ as the variable along the horizontal axis, and $x'$ as the variable along the vertical axis.

# Figure 2.47

New selection of Van der Pol oscillator variables.

![](images/0ef5c9283a9f138e44da608df18fe8915cc5958dc0d5afd9f584af4677e03544.jpg)

If the model is simulated again, the trajectory resulting in the phase space is as illustrated below, where the system tends towards a limit cycle:

# Figure 2.48

Plot graph of Van der Pol oscillator states.

![](images/83de521d9baf753c64c1f60a76693709c5af439dc6487907dea0ffb027b5124a.jpg)

The next step is to superimpose different trajectories in the state space on the same graph. This can be done by using the FOR loop in the BODY section of the experiment, as in the canon exercise. The experiment code would be as follows:

# Figure 2.49

Modification of the Van der Pol oscillator experiment.

```txt
EXPERIMENT exp1 ON vanderpol.default
DECLS
REAL mu(aux
INIT
-- State variables
x = 0.5
x' = 0.2
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
FOR(mu(aux=0; mu(aux<8 ; mu(aux=mu(aux+2)
    mu=mu(aux
TIME = 0
TSTOP = 100
CINT = 0.1
NEW/Branch("mu = $mu")
INTEG()
RESET()
END FOR
END EXPERIMENT 
```

The simulation time has been increased to 100 seconds $(TSTOP = 100)$ and a real variable has been created mu(aux. This is the variable that it used as an iteration variable in the FOR loop, assigning its value to the model variable mu within the loop. Since a RESET() statement is used at the end of the loop to set a new integration, if the

variable $mu$ (which is a model variable) were used directly as an iteration variable in the FOR loop, its value would be reset to the model default value (here the value is 1) just before a new iteration starts. Therefore, the condition to exit the loop would never be met; ie, it would enter an endless loop, hence the need to use the auxiliary variable $mu\_aux$ , stated in the experiment and whose value is not affected by RESET.

In addition, a new function called NEW/Branch() is used. When there are different curves with the same variable in the same graph, this function enables them to be identified by means of a text string which will appear in the graph legend. In this experiment the text string "mu=$mu" is established as the legend. The notation $mu ensures that in each iteration the numerical value of the variable mu appears to the right of the equals sign.

When the simulation is run, the plot graph shown in Figure 2.50 will appear illustrating the different trajectories superimposed in the state space.

It can be seen that for $\mu$ equals 0, the trajectory in the phase space is an ellipse, as befits a simple harmonic oscillator. For $\mu$ not equal to 0, the orbit becomes deformed but continues to be closed. This means that the system is periodic and the limit cycle is stable.

The system oscillations are very stable for big $\mu$ values. As $\mu$ decreases, so does system stability. When $\mu$ becomes negative, the limit cycle becomes unstable.

![](images/8411bb4b27d05f907152db6c009417aca33862ba94ece89571a30d22f9a13699.jpg)  
Figure 2.50

Superimposed state plots of the Van der Pol oscillator.

# 2.4

# Bouncing Ball

The next example will represent the dynamics of a ball thrown at a given initial velocity and from a given height. This example illustrates how to use events in EcosimPro to detect the moment at which the ball hits the floor. Once this is done, the model will be used to represent the height as a function of time of a ball which, as it falls, bounces on the floor with a restoration coefficient of $r = 0.8$ .

The equation describing the movement of the ball which falls without friction is expressed as follows:

$$
m x ^ {\prime \prime} = - m g
$$

or simply

$$
x ^ {\prime \prime} = - g
$$

where $x$ is the height of the ball with respect to the floor, which would correspond to $x = 0$ .

The impact on the floor can be detected by using the DISCRETE section of previous examples and executing one of the so-called state events. In this case, when this event occurs, the ball velocity sign is made to change so that it stops falling and starts to move upwards. Then, to imitate the velocity losses produced in the bounce, the velocities before and after the impact are made not to be equal in modulus, modified instead by a controlled parameter that can be called "restoration coefficient". In this way the component code would be as follows:

Figure 2.51

Code of the bouncing ball component.

COMPONENT ball DATA REAL g=9.81 "Gravity $(\mathrm{m / s^{\wedge}2})$ REAL k=0.8 "Restitution coefficient"   
DECLS REAL x=10 "High (m)"   
DISCRETE   
-- Event for detecting the collision with floor WHEN $\left(\mathbf{x} <   0\right)$ THEN $\mathbf{x}^{\prime} = -\mathbf{k}\star \mathbf{x}^{\prime}$ END WHEN   
CONTINUOUS $\mathbf{x}^{\prime \prime} = -\mathbf{g}$ END COMPONENT

Several aspects can be seen. The most important occurs in CONTINUOUS section, which includes the movement equation, and in the DISCRETE section, which includes the sign change and ball velocity modulus $(x' = -kx')$ when the event takes place in the same variable x. Furthermore, comments and units have been added to the data (DATA variables). DATA variables will be explained further on.

The modeller compiles the component ball, generates the partition, right clicks on the file ball.partition and selects Simulate in Monitor. The EcosimPro Monitor screen opens and, as in previous examples, a New Plot can be created and the variable $x$ selected. The top of the screen looks like Figure 2.52.

On the right are the different variables involved: the data (DATUM category) highlighted pink and the state variables $x$ and $x'$ (DYNAMIC category) highlighted green. The units included in the previous model are now displayed (in parentheses under Remarks).

![](images/20394c3e400cca7349b758830cb0619d7b06a009a42f4c91bd007d05c5ef681e.jpg)  
Figure 2.52

View of the EcosimPro Monitor screen.

To start simulation, click on the New Integration icon:

![](images/23ec4fcb497786eed27913c8c43f4a360e4ef220b55d7cc7deba71ff885b4863.jpg)  
Figure 2.53

Fast access icon to New Integration.

A new window opens for editing the simulation Stop time and the integration Time step.

![](images/8de21554ab1448f4f62af7c680b639be06472c16fbba8e2ad59623edb51c57b8.jpg)  
Figure 2.54

New Integration window.

This was done in previous examples by modifying an experiment file. This time it will be through windows. Once done, click Ok and a graph like the one below is displayed showing the trajectory of the ball bouncing on the floor:

![](images/49f074c8b93332fc97ad64a2f7cbffd47da2c22921bae1cb1f04ab9e77d98278.jpg)  
Figure 2.55

Time plot graph of the bouncing ball.

The previous graph can now be compared with what would have happened if the restoration coefficient were, for example, 0.9, by the following steps:

1. Reset the simulation by clicking on the icon shown in the figure below.

# Figure 2.56

Fast access icon to Reset Integration.

![](images/ba13b8b112975929c55faf42600a23d86e47a9a33e4a71c99a3b16f4241d111e.jpg)

$2.^{\circ}$ Modify the coefficient value in the Watch variables list.

# Figure 2.57

Modification of Watch variables.

![](images/18b02f814539efef0464851b998d06192d98e7b66e040e8e89376e15754d8e51.jpg)

3. Click the New integration icon again.

The new result is as follows:

# Figure 2.58

Time plot graph of the bouncing ball.

![](images/13f565d3e3a6a50b10c8804fc79e6dd0fdf0f4b7df68e73d4b0f2e9acdd284b5.jpg)

The original simulation can now be repeated with the restoration coefficient at 0.8. Close the previous graph, create a new one, select the variable $x$ and run the simulation again. At the time plot graph of the bouncing ball, click on New integration without clicking first on the Reset icon.

The Current time is 10 because the simulation has not been reset, and the value is the one it had at the end of the previous simulation. Next, change the Stop time variable to 15. The ball continues to bounce from where it left off; in other words, the simulation continues from where it left off. However, there is a small problem: after a few moments, the bounce of the ball is very small, smaller than the actual tolerance of the numerical

![](images/201ea3d3181f7ae0de51ff8eeed34e2560b482304646475cd72a44598742ed28.jpg)  
Figure 2.59

Changing the integration limits.

simulation method of crossing zero which EcosimPro uses. The ball crosses zero but it is not detected so it continues to decrease until the simulation ends because time runs out. This is illustrated in the following figure:

![](images/97ca22ba850f63888319777849b6d51e5e035e82a439a0399e655b384136018f.jpg)  
Figure 2.61

Figure 2.60

Simulation problem.

This can be corrected by modifying the model as follows:

COMPONENT ball DATA REAL g=9.81 "Gravity $(\mathrm{m / s^{\hat{2}}})$ REAL k=0.8 "Restitution coefficient"   
DECLS REAL x=10 "High (m)"   
DISCRETE -- Event to detect the collision with floor WHEN $\left(\mathbf{x} <   0\right)$ THEN $x^{\prime} = -k*x^{\prime}$ END WHEN   
-- Event to end the simulation WHEN $\left(\mathbf{x} <   - 1\mathbf{e} - 6\right)$ THEN PRINT("End of Simulation") TSTOP=TIME END WHEN   
CONTINUOUS $x^{\prime \prime} = -g$ END COMPONENT

Solution to the simulation problem.

The solution is simply to add an end condition so that when the variable $x$ falls below a threshold, the simulation stops. This was used in previous examples. In this way the simulation does not continue and the aforementioned error will not occur.

![](images/72e9b505f14b83c29af9b0a523bea821dcc646f162af31f8683465d08a49fa7d.jpg)

# Mechanical System

The next example uses a basic mechanical system like the one illustrated in the following figure, which could be a simplified model of a suspension. It consists of a mass $m$ , a viscous friction and a spring with nonlinear dynamics.

Mechanical system to be modelled.

![](images/c829736d6940969bdebb040198eeb6c1b8f1edd1d4bbdee82360b6a19acf27bc.jpg)  
Figure 2.62

Taking Newton's laws into account, the dynamics of the system would be described by the following equation:

$$
m \gamma^ {\prime \prime} = F - m g - B \gamma^ {\prime} - F _ {k} \tag {2.10}
$$

The total force on the mass $m$ is equal to the sum of the external forces: the force $(F)$ , the weight $(mg)$ , the force due to the viscous friction $(By')$ , and the force due to the spring $(F_k)$ . A linear viscous friction is considered which opposes the movement with a constant friction coefficient $B$ . However, the force of the spring presents nonlinear dynamics with respect to elongation $y$ .

If elongation is between 0 and $5m$ , the value of the elastic force $F_{k}$ is equal to the elasticity constant $k$ multiplied by the value interpolated to the following table as a function of the displacement $\gamma$ :

Table 2.1 Coefficient to multiply the elasticity constant $k$ versus elongation   

<table><tr><td>γ(m)</td><td>0</td><td>0.5</td><td>1</td><td>1.5</td><td>2</td><td>2.5</td><td>3</td><td>3.5</td><td>4</td><td>4.5</td><td>5</td></tr><tr><td>k coef(y)(m)</td><td>0</td><td>0.13</td><td>0.36</td><td>0.74</td><td>1.01</td><td>1.4</td><td>2.02</td><td>2.76</td><td>3.12</td><td>4.01</td><td>5</td></tr></table>

On the other hand, if elongation is greater than $5m$ , the spring behaves in a linear fashion and the force it exercises is determined according to Hooke's law $(Fk = k y)$ . In the example, where the elastic constant $k$ is $200\mathrm{N / m}$ , the plot of the spring force as a function of displacement $(y)$ would be as illustrated in the following figure:

Figure 2.64   
![](images/49a9e3f4abfa84b05e226593db4dc2140d4a6355e9d0ba3ba44798a89daf28eb.jpg)  
Elastic force $(N)$ elongation $(m)$ ratio.

Figure 2.63

To represent the above table, a TABLE_1D datum is used for one-dimensional tables. With EcosimPro the modeller can also enter data to work with two- (TABLE_2D) and three-dimensional (TABLE_3D) tables. Furthermore, it incorporates different functions for handling tables that can be consulted in the EL Modelling Language Manual, noteworthy among which are the functions of linear and spline interpolation, and functions for reading tables of external files. The model in the example will use linear interpolation with linearInterp1D.

The value of the elastic force of the spring can be determined by using the ZONE statement to implement conditional equations with event detection in the CONTINUOUS block. Thus, the following discontinuous equation can be incorporated into the component dynamics:

$$
F _ {k} = \left\{ \begin{array}{l l} k \cdot \operatorname {t a b l a} (y) & \text {s i} \quad 0 <   \gamma \leqslant 5 \\ k \cdot \gamma & \text {s i} \quad \gamma \geqslant 5 \end{array} \right. \tag {2.11}
$$

The code of the component, called mechanism, looks like this:

```txt
COMPONENT mechanism
DATA
REAL m=10 UNITS "kg"
REAL B=20 UNITS "N·s/m"
REAL k=200 UNITS "N/m"
REAL g=9.81 UNITS "m/s**2"
TABLE_1D Fk_y={0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5}, -- y
{0, 0.13, 0.36, 0.74, 1.01, 1.4, 2.02, 2.76, 3.12, 4.01, 5} --kcoef
DECLS
REAL F UNITS "N"
REAL y UNITS "m"
REAL Fk UNITS "N"
CONTINUOUS
m*y'' = F - m*g -B*y' - Fk
Fk = ZONE (y>0 AND y<=5) linearInterplD(Fk_y,y)*k
OTHERS k*y
END COMPONENT 
```

Mechanical system component code.

The previous component showed how data is entered into a one-dimensional table. Each row is enclosed in brackets and the elements are separated by commas. The first row is for the table indices. A linear interpolation function has been used. This function requires the name of the table to work and the value of the independent variable.

Lastly, the ZONE statement is used to determine, based on a condition that depends on $\gamma$ , what expression (interpolation to the table or Hook's law) must be used to calculate the value of the force of the spring $Fk$ . Even if there are different conditions, all ZONE statements must end with the OTHERS statement which is used if none of the other possibilities is activated.

In addition, a new UNITS statement appears, indicating the units in which each of the model variables is expressed. This ensures that the information is subsequently included in the reports and graphs generated in the simulation. Although this can also be done by indicating the units in brackets under the remarks that describe their nature, it is preferable to use this command since it is possible to create STRING type constants common to different models and use them as units in this statement.

Next, the modeller compiles the component mechanism, generates a partition and creates a new experiment in it. The external force $F$ appears as a boundary variable. The step function, as seen in the first example, is used to assign it a step of 500 at 5 seconds. The initial conditions are left as equal to zero.

Figure 2.65

Mechanical system experiment code.

```txt
EXPERIMENT expl ON mechanism.default  
DECLS  
INIT  
    y = 0  
    y' = 0  
BOUNDSS  
    F = 500*step(TIME,5)  
BODY  
    REPORT_TABLE("reportAll","*")  
    TIME = 0  
    TSTOP = 15  
    CINT = 0.1  
    INTEG()  
END EXPERIMENT 
```

To simulate the model in EcosimPro, click on the corresponding icon or press F6 and select a New Plot, where the variable $\gamma$ can be selected. The plot obtained from the simulation is as follows:

The $y$ displacement units are given along the vertical axis because they were specified in the component model.

In addition to the plots, tables can show the various numeric values at each communication interval of any variables chosen. To do so, merely click on the New Table window icon on the toolbar:

Figure 2.68   
![](images/6a30714c5e9df0b8204e762985271cf00b0a860de94d296c781e70aa8448b638.jpg)  
Mechanical system time response.

Figure 2.66

A window opens listing the variables to be selected from the table. In the example, $F$ , $Fk$ , $\gamma$ , $\gamma'$ and $\gamma''$ are selected. To see the time, check the Show TIME box and click Ok.

<table><tr><td>Name</td><td>Units</td><td>Initial Value</td><td>Type</td><td>Category</td></tr><tr><td>B</td><td>N·s/m</td><td>20</td><td>REAL</td><td>DATUM</td></tr><tr><td>F</td><td>N</td><td>0</td><td>REAL</td><td>BOUNDARY</td></tr><tr><td>Fk</td><td>N</td><td>0</td><td>REAL</td><td>EXPLICIT</td></tr><tr><td>g</td><td>m/s**2</td><td>9.81</td><td>REAL</td><td>DATUM</td></tr><tr><td>k</td><td>N/m</td><td>200</td><td>REAL</td><td>DATUM</td></tr><tr><td>m</td><td>kg</td><td>10</td><td>REAL</td><td>DATUM</td></tr><tr><td>y</td><td>m</td><td>0</td><td>REAL</td><td>DYNAMIC</td></tr><tr><td>y&#x27;</td><td>--</td><td>0</td><td>REAL</td><td>DYNAMIC</td></tr><tr><td>y&quot;</td><td>--</td><td>6.80255273e-317...</td><td>REAL</td><td>DERIVATIVE</td></tr></table>

Figure 2.67

Selection of variables.

Running the simulation again after resetting the experiment generates the following table:

<table><tr><td></td><td>Name</td><td>Status</td><td>Error</td><td>TIME</td><td>F (N)</td><td>Fk (N)</td><td>y (m)</td><td>y&#x27;</td><td>y&quot;</td></tr><tr><td>1</td><td>transient #1</td><td>INTEG_BEGIN</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-3.81</td></tr><tr><td>2</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.1</td><td>0</td><td>-9.03726</td><td>-0.0451863</td><td>-0.8598</td><td>-7.19667</td></tr><tr><td>3</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.2</td><td>0</td><td>-32.3138</td><td>-0.161569</td><td>-1.41047</td><td>-3.75768</td></tr><tr><td>4</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.3</td><td>0</td><td>-63.0986</td><td>-0.315493</td><td>-1.50987</td><td>-0.280389</td></tr><tr><td>5</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.4</td><td>0</td><td>-94.5427</td><td>-0.472714</td><td>-1.48614</td><td>2.61656</td></tr><tr><td>6</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.5</td><td>0</td><td>-120.921</td><td>-0.604606</td><td>-1.1199</td><td>4.52192</td></tr><tr><td>7</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.6</td><td>0</td><td>-138.45</td><td>-0.692248</td><td>-0.520407</td><td>5.27577</td></tr><tr><td>8</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.7</td><td>0</td><td>-145.607</td><td>-0.728037</td><td>-0.100857</td><td>4.95246</td></tr><tr><td>9</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.8</td><td>0</td><td>-142.599</td><td>-0.714994</td><td>0.342495</td><td>3.80489</td></tr><tr><td>10</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.9</td><td>0</td><td>-132.859</td><td>-0.664295</td><td>0.644424</td><td>2.18704</td></tr><tr><td>11</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1</td><td>0</td><td>-118.361</td><td>-0.591803</td><td>0.776744</td><td>0.47257</td></tr><tr><td>12</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.1</td><td>0</td><td>-102.878</td><td>-0.514392</td><td>0.746605</td><td>-1.01536</td></tr><tr><td>13</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.2</td><td>0</td><td>-89.3509</td><td>-0.446754</td><td>0.58883</td><td>-2.05257</td></tr><tr><td>14</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.3</td><td>0</td><td>-79.8353</td><td>-0.399176</td><td>0.354682</td><td>-2.53584</td></tr><tr><td>15</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.4</td><td>0</td><td>-75.3006</td><td>-0.376503</td><td>0.0997518</td><td>-2.47944</td></tr><tr><td>16</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.5</td><td>0</td><td>-75.6525</td><td>-0.378262</td><td>-0.126749</td><td>-1.99125</td></tr><tr><td>17</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.6</td><td>0</td><td>-79.9422</td><td>-0.399711</td><td>-0.289597</td><td>-1.23658</td></tr><tr><td>18</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.7</td><td>0</td><td>-86.6914</td><td>-0.433457</td><td>-0.371299</td><td>-0.399265</td></tr></table>

Table after simulation.

Rows, columns or the entire table can be selected and copied into an Excel document or a text editor.

As mentioned previously, EcosimPro incorporates functions to read tables from external files. The following figure illustrates the modified code of an experiment

wherein, after the first integration, another is carried out using data in a table which is read from a file called $f\_tabla.txt$ . In this case the function readTable1D is used, which is for reading one-dimensional tables. The first input parameter is the file path and the second is the TABLE_1D type variable into which the table will be saved.

# Figure 2.69

Modified code of the mechanical system experiment.

```fortran
BODY  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
RESET()  
TIME=0  
readTable1D("C:\EcosimPro\USER_LIBS\LIBRERIA\sources\t_muelle.txt", Fk_y,1)  
INTEG()  
END EXPERIMENT 
```

The following figure illustrates the format of the table in the text file. Firstly the number of elements is indicated (in this case 11) and then the values are written in two columns. You could also use XML format (see examples in EL Manual).

# Figure 2.70

Format of a 1D table in a text file.

```txt
x11   
V   
0 0   
0.5 0.0001   
1 0.0025   
1.5 0.01   
2 0.05   
2.5 0.1   
3 0.5   
3.5 1   
4 1.5   
4.5 2   
5 5 
```

The results of this experiment are as follows:

# Figure 2.71

Time responses of the mechanical system.

![](images/73ef1e83c1bc3c8357e4155c637c9f61ca9a568a072e8aa8a0a25dbaf38925a7.jpg)

![](images/5f791cbac054b381abce6db84f828c3ae79c30a8be5ac9cfb8af39fd8fbb2545.jpg)  
Figure 2.72

# Heater

This next example will show how to model the behaviour of a heater in a room. It will use several alternative codes for adding new EcosimPro statements.

The heater will be assumed to have a constant power supply and only an on/off switch. The room temperature increases due to the contribution of the heater, indicated by the variable Energy weighted by a transmission constant, $k_{1}$ . The drops in temperature in the room are proportional to the difference between the temperature inside and outside the room. This proportionality factor is obtained with the constant $k_{2}$ . In this way it can be modelled by means of the following equation:

$$
\frac {d T}{d t} = k _ {1} \cdot E n e r g y - k _ {2} \cdot (T - T _ {\mathrm {e x t}}) \tag {2.12}
$$

The model of the heater can thus be written as follows:

```txt
COMPONENT heater
DATA
REAL Tmin=21 UNITS °C" "Temperature lower limit"
REAL Tmax=23 UNITS °C" "Temperature higher limit"
REAL Text=0 UNITS °C" "External Temperature"
REAL k1=0.01
REAL k2=0.05
DECLS
BOOLEAN Heater_ON "Heater switch on-off"
REAL Energy "Heater energy"
REAL T=12 UNITS °C" "Temperature"
DISCRETE
-- when T is below Tmin, activate the heater after delay
WHEN (T < Tmin) THEN
	Heater_ON=TRUE
	Energy=500. AFTER 4 .
END WHEN
-- when T is greater than Tmax, disconnect the heater
WHEN (T > Tmax) THEN
	Heater_ON=FALSE
	Energy=0 .
END WHEN
CONTINUOUS
T' = k1*Energy -k2*(T-Text)
END COMPONENT 
```

Heater component code.

The continuous equation has been included in the CONTINUOUS section and a DISCRETE section added where the Energy variable is controlled. Two WHEN conditions have been included in this section. The first controls when the heater is turned on, transmitting $500\mathrm{u}$ of energy. This is achieved with a state event, when the temperature falls below a threshold given by the variable Tmin. But a delay has also been included,

written with the statement $AFTER$ , which ensures that the statement to its left (that energy equals $500\mathrm{u}$ ) is not executed until 4 seconds have elapsed. The second WHEN statement disconnects the heater when room temperature exceeds the maximum temperature.

The resulting system time response is illustrated in Figure 2.73, which shows the evolution of the temperature in the room and the Boolean variable which indicates when the heater is on and when it is off.

Figure 2.73

Time response of the room temperature.

![](images/5f721dccb762cba5e24a6cb00237e6c527c03a8c7b5f91003fdaed2345efb8ef.jpg)  
Figure 2.74 illustrates a detail of how the AFTER statement works. At the instant $TIME = 30.9$ , the temperature falls below $T_{\text{min}}$ which causes the heater variable to switch ON. However, the temperature does not start to rise until the heater connects 4 seconds later ( $TIME = 34.9$ ). The heater disconnects when the temperature exceeds the maximum temperature, this time without delays, at the instant $TIME = 36.2$ .   
Figure 2.74

Detail of time response of room temperature.

![](images/f688d0774de3ec3c9c7d7dfacf041140c29f29240197a30931da4b48dc2938fe.jpg)

The following figure illustrates the classic heater code. It switches on when room temperature falls below the setpoint temperature and disconnects when it is exceeded, adding a small hysteresis band to both.

COMPONENT heater2   
DATA REAL TSP=21 UNITS $\mathrm{^{\circ}C^{\prime\prime}}$ "Temperature set point" REAL hist $= 2$ UNITS $\mathrm{^{\circ}C^{\prime\prime}}$ "Temperature hysteresis" REAL Text $= 0$ UNITS $\mathrm{^{\circ}C^{\prime\prime}}$ "External Temperature" REAL k1=0.01 REAL k2=0.05   
DECLS BOOLAN Heater_ON "Heater switch on-off" REAL Energy "Heater energy" REAL T=12 UNITS $\mathrm{^{\circ}C^{\prime\prime}}$ "Temperature" REAL Tmax, Tmin   
DISCRETE -- when T is below Tmin, activate the heater WHEN (T < Tmin) THEN Heater_ON=TRUE Energy=500.END WHEN -- when T is greater than Tmax, disconnect the heater WHEN (T > Tmax) THEN Heater_ON= FALSE Energy=0.END WHEN   
CONTINUOUS $\mathrm{T}' = \mathrm{k1*Energy - k2*(T - Text)}$ Tmax = TSP + hist Tmin = TSP - hist   
END COMPONENT

Figure 2.75

Classic heater code.

The time response is shown in the following figure:

![](images/59be24f290eb87138d19c71257e51eaf7a5574951e9e9889815268ddc22d197a.jpg)  
Figure 2.76

Time response of room temperature with classic heater.

![](images/4810c6e23e17552945e40b01fade73bae054519e425300c2001c29d4c09b519b.jpg)

# Cyclists

The following example will show how to solve the problem of four cyclists: the first cyclist starts from the coordinates (1.5, 0), the second from (0.1, 0.3), the third from (0, 1.3) and the fourth from (1.4, 1.8); units expressed in km. Their velocities are constants $\nu_{1} = 17\mathrm{km / h}$ , $\nu_{2} = 14\mathrm{km / h}$ , $\nu_{3} = 12\mathrm{km / h}$ and $\nu_{4} = 15\mathrm{km / h}$ . Each one travels always in a straight line towards his neighbour (the 1st towards the 2nd, the 2nd towards the 3rd, the 3rd towards the 4th, and the 4th towards the 1st). The aim is to simulate their positions with respect to time, stopping the program when the distance between any two is less than $5\mathrm{m}$ .

To solve the problem it will suffice to calculate the components of the velocity vector of each cyclist. The modulus of this vector is constant and its direction is determined by the vector that goes from the source cyclist to the target cyclist. For example, the velocity components of the first cyclist (who moves towards the second) will be as follows, divided by the distance between both cyclists for work with a unit vector:

$$
x _ {1} ^ {\prime} = v _ {1} \frac {x _ {2} - x _ {1}}{\text {d i s t a n c e} (c _ {2} , c _ {1})} \tag {2.13}
$$

$$
\gamma_ {1} ^ {\prime} = \nu_ {1} \frac {\gamma_ {2} - \gamma_ {1}}{\text {d i s t a n c e} (c _ {2} , c _ {1})}
$$

Working in a similar fashion for the other cyclists, the problem can be modelled as illustrated in the code in Figure 2.77.

The "distance" function is used in the component to calculate the distance between two cyclists. The code for this function, illustrated in Figure 2.78, is written in the same file but outside the component. This enables the function to be used in other components.

Figure 2.78 shows the syntax used in EcosimPro to declare functions. This uses the FUNCTION statement followed by the type of datum that returns the function, the name of the function and the input parameters. By default the input parameters pass through value and they are therefore not changed; if required, they can pass through reference using the OUT statement. In this case, their values can be modified inside the function.

The auxiliary variables are declared in a DECLS section and the body of the function in the BODY block. The RETURN statement is used to indicate the value returned by the function. The function in this example returns the distance between two points of coordinates $(x_{1},y_{1})$ and $(x_{2},y_{2})$ :

$$
\operatorname {d i s t a n c e} \left(P _ {1}, P _ {2}\right) = \sqrt {\left(x _ {2} - x _ {1}\right) ^ {2} + \left(\gamma_ {2} - \gamma_ {1}\right) ^ {2}} \tag {2.14}
$$

Another new aspect in this example is the use of arrays. Four vectors of four elements have been used: one for the velocities, one for the distances, one for the $x$ components

```txt
COMPONENT cyclists
DATA
REAL v[4]={17, 14, 12, 15} UNITS "Km/h" "cyclist velocities"
REAL near=0.005 UNITS "Km" "Tolerance"
DECLS
REAL x[4] UNITS "Km" "X component of positions"
REAL y[4] UNITS "Km" "Y component of positions"
REAL d[4] UNITS "Km" "Distances between cyclists"
INIT
x[1] = 1.5
x[2] = 0.1
x[3] = 0.0
x[4] = 1.4
y[1] = 0.0
y[2] = 0.3
y[3] = 1.3
y[4] = 1.8
DISCRETE
WHEN (d[1]<near>OR(d[2]<near>OR(d[3]<near>OR(d[4]<near) THEN
TSTOP=TIME
END WHEN
CONTINUOUS
d[1]=distance(x[1],y[1],x[2],y[2])
d[2]=distance(x[2],y[2],x[3],y[3])
d[3]=distance(x[3],y[3],x[4],y[4])
d[4]=distance(x[4],y[4],x[1],y[1])
x[1]'=(v[1]/3600)*(x[2]-x[1])/d[1]
x[2]'=(v[2]/3600)*(x[3]-x[2])/d[2]
x[3]'=(v[3]/3600)*(x[4]-x[3])/d[3]
x[4]'=(v[4]/3600)*(x[1]-x[4])/d[4]
y[1]'=(v[1]/3600)*(y[2]-y[1])/d[1]
y[2]'=(v[2]/3600)*(y[3]-y[2])/d[2]
y[3]'=(v[3]/3600)*(y[4]-y[3])/d[3]
y[4]'=(v[4]/3600)*(y[1]-y[4])/d[4]
END COMPONENT 
```

Figure 2.77 Code of the Cyclists component.

```txt
FUNCTION REAL distance(REAL x1, REAL y1, REAL x2, REAL y2)  
BODY  
RETURN sqrt((x2 - x1) ** 2 + (y2 - y1) ** 2)  
END FUNCTION 
```

Figure 2.78 Code of the distance function.

and one for the $\gamma$ components. The code in Figure 2.77 shows that when an array is declared, its dimension is indicated between brackets after the name of the vector. Element addressing is also placed between brackets. Although one-dimensional arrays are used in this example, EcosimPro can also work with multidimensional arrays.

Returning to the example, in the CONTINUOUS section the velocity components of each cyclist and the distance between neighbours are calculated in the CONTINUOUS section. To stop the simulation when any of these distances is less than $5\mathrm{m}$ , the WHEN statement is used in a DISCRETE section which detects the event.

Lastly, Figure 2.79, Figure 2.80 and Figure 2.81 illustrate the time evolution of the $x$ coordinates, the $\gamma$ coordinates and the distances of the different cyclists, respectively.

![](images/fab58a65fd64981e6cca76dbf858fe77652bd185896430beded237149a61f14f.jpg)  
Figure 2.79   
Time response of the $x$ coordinates.

![](images/84724b99c896680ef2907a1458c10ffc75e1d8f813c09666a5cea8dafc0afb9d.jpg)  
Figure 2.80   
Time response of the $y$ coordinates.

![](images/934edc31976e74933d132c068604685b85892cf702299a269ffa1ccb052fb030.jpg)  
Figure 2.81   
Time evolution of the distances.

Although it is not readily noticeable in the above plots, if the end of Figure 2.81 is shown in greater detail (Figure 2.82) it can be seen that cyclist 2 reaches cyclist 3, causing the simulation to stop at 344.532 seconds.

Figure 2.82   
![](images/c31ac3a5417024f43c48f7fa68454ef17cc391fa19114cb9d0fd2932454104c3.jpg)  
Detail of the time evolution of the distances.

The positions of the cyclists can be illustrated if each $y$ is drawn versus each $x$ in four different plots. Different axes cannot be combined in a single plot with EcosimPro.

![](images/0be10db2ef7b0a15e187ab2edbdf2fdaae0edaebc19f180134a8083ce720842b.jpg)

Figure 2.83   
![](images/1d4e305d0a24cbb1a5c82fbb8b1b9365c51807ac09f22f6586c223c266a726e5.jpg)  
Spatial evolution of the cyclists.

![](images/b99c7578b7a51df9aa14cad275cb8d39e8e3783b1972fe94bff904b5f0084e0b.jpg)

![](images/07b5636f8befb890a7d12a8839e523af8c32f7dd89248309b8a82319b633fa4a.jpg)

When working with arrays, it might be necessary to insert many similar equations that only differ in the indices of vectors or matrices. To facilitate the programmer's work, EcosimPro incorporates a command which enables several equations to be introduced in one go, similar to that with a FOR loop. When inserting the same equation several times, the EXPAND command is used, but to insert a set of equations, the EXPAND_BLOCK command must be used.

Figure 2.84 below illustrates the example of the cyclists with this new statement. Although there is less code now than before, in this example the amount is not significantly reduced because the vector size is only four elements. However, the advantages of this command would be completely justified if the number of cyclists was, for example, 100. In this case, instead of writing 300 equations in the CONTINUOUS section, it would suffice to change the code in Figure 2.84 so that the top value of the local variable $i$ in the EXPAND_BLOCK command is 99.

Figure 2.84

Code of the cyclists2 component using EXPAND_BLOCK.

```txt
COMPONENT cyclists2 DATA REAL v[4]={17, 14, 12, 15} UNITS "Km/h" "cyclist velocities" REAL near=0.005 UNITS "Km" "Tolerance"   
DECLS REAL x[4] UNITS "Km" "X component of   
positions" REAL y[4] UNITS "Km" "Y component of   
positions" REAL d[4] UNITS "Km" "Distances between   
cyclists"   
INIT x[1] = 1.5 x[2] = 0.1 x[3] = 0.0 x[4] = 1.4 y[1] = 0.0 y[2] = 0.3 y[3] = 1.3 y[4] = 1.8   
DISCRETE WHEN (d[1]<near)OR(d[2]<near)OR(d[3]<near) OR(d[4]<near) THEN TSTOP=TIME END WHEN   
CONTINUOUS EXPAND_BLOCK (i IN 1,3) d[i]=distance(x[i],y[i],x[i+1],y[i+1]) x[i]'=(v[i]/3600)*(x[i+1]-x[i])/d[i] y[i]'=(v[i]/3600)*(y[i+1]-y[i])/d[i] END EXPAND_BLOCK d[4]=distance(x[4],y[4],x[1],y[1]) x[4]'=(v[4]/3600)*(x[1]-x[4])/d[4] y[4]'=(v[4]/3600)*(y[1]-y[4])/d[4]   
END COMPONENT 
```

# 2.8

# Population Dynamics

This next example will demonstrate how to solve the well-known problem studied by Volterra, which analyses the populations of two different species in the same ecosystem where one of them is prey and the other predator.

The mathematical model of the population dynamics is obtained with the following system of differential equations:

$$
x ^ {\prime} = a x - b
$$

$$
y ^ {\prime} = - c y + d x y \tag {2.15}
$$

where $x$ is the size of the population of prey and $y$ is the size of the population of predators. On the other hand, the constant $a$ represents the birth rate of the prey and the parameter $c$ represents the mortality rate of the predators; while $b$ measures the susceptibility of the prey to predation and $d$ measures the predation skills of that species.

This model can be applied, for example, to the study of a population of insects that are harmful to a harvest and which is kept under control by a species of predatory insects so that both populations are in equilibrium.

The problem can be modelled in EcosimPro as illustrated in Figure 2.85. The equations of the Volterra model are written in the CONTINUOUS section. In addition, the necessary sentences have been added to the code to verify whether fumigation with an insecticide at a given instant and killing the same fraction of both species is useful or not. This is done through the detection of time events with the WHEN command in the DISCRETE section. When the time (TIME variable) reaches the value of the fumigation variable (instant at which the insecticide is used), the $x$ and $y$ populations are reduced by the same fraction, in this case by half.

```txt
COMPONENT species  
DATA  
REAL a=5e-2  
REAL b=5e-6  
REAL c=5e-2  
REAL d=4e-6  
REAL fraction=2  
INTEGER fumigation=200  
DECLS  
REAL x,y  
INIT  
x=20000  
y=10000  
DISCRETE  
WHEN fumigation<=TIME THEN  
x=x/fraction  
y=y/fraction  
END WHEN  
CONTINUOUS  
x'=a*x-b*x*y  
y'=-c*y+d*x*y  
END COMPONENT 
```

Figure 2.85

Code of the Species component.

After compiling the model and generating the default partition, the modeller simulates the system and obtains the following time evolution of the populations:

Time evolution of the populations.

![](images/4dd3e5b8f7d7095174695ab70d0b0dd1e35df58e670cf7e037dc73fa3d790d9b.jpg)  
Figure 2.86

Although it seems contradictory, Figure 2.86 shows that the use of insecticide brings about an average increase in the plague and therefore its use is not recommendable.

# 2.9

# Tank

The next example will simulate the dynamics of a tank obtained with the following equation:

$$
A h ^ {\prime} = - K \sqrt {2 g h} + q _ {e} \tag {2.16}
$$

EcosimPro will be used to compare the unit step system response when the system is represented by the above nonlinear differential equation and by a linear differential equation, obtained when linearising around an equilibrium point. The step takes place at instant $t = 150$ seconds and from an inlet flow $q_{e}$ of $10 \, \mathrm{m}^3/\mathrm{s}$ and another of $11 \, \mathrm{m}^3/\mathrm{s}$ . Therefore, the operating point will be $q_{e} = 10$ , around which the system is linearised obtaining the differential equation:

$$
A h ^ {\prime} = \frac {- K ^ {2} g}{\bar {q} _ {e}} (h - \bar {h}) + (\bar {q} _ {e} - \bar {q} _ {e}) \tag {2.17}
$$

where $\overline{h}$ is the steady value of the head for an inlet flow $\overline{q}_e$ equal to $10\mathrm{m}^3 /\mathrm{s}$ .

Returning to the present example, the modeller first creates a component called tank, the code for which is displayed in Figure 2.84. It uses the linear or nonlinear

equation, depending on the value of the variable called model. This variable pertains to an ENUMERATE type datum; ie, data types defined by the user, the values of which must be specified by the designer. In this case, the ENUM command has created a datum type called dynamic in which the variables can take the linear or nonlinear values.

ENUM dynamic $=$ {nonlinear, linear}   
COMPONENT tank DATA REAL A=10 UNITS "m^2" REAL g=9.8 UNITS "m/s^2" REAL K=1 REAL qe_est=0 UNITS "m^3/s" REAL h_est=0 UNITS "m" ENUM dynamic model=nonlinear   
DECLS REAL h UNITS "m" REAL qe UNITS "m^3/s" CONTINUOUS $\mathrm{A*h'} = \mathrm{IF}$ (model $\equiv$ nonlinear)-K\*sqrt(2\*g\*h)+qe ELSE -K\*K\*g\* (h-h_est)/qe_est + qe-que_est   
END COMPONENT

Figure 2.87 Code of the Tank component.

As mentioned before, one equation or the other is used depending on the value of the variable model. In this respect, conditional equations are used without event detection. This is done using the IF statement with a syntax similar to that of the ZONE command in the CONTINUOUS SECTION. Unlike the ZONE statement, this form of modelling conditional equations is only suitable when there are no changes during simulation or there are only changes at the beginning of simulation. It is thus because the new active system of equations is not resolved and control of discontinuities by the ZONE command is not implemented. As many ELSEIF statements as required can be used, but they must always end with an ELSE statement, which is what is used by default.

Once the correct syntax of the model has been verified and a default partition generated, the modeller runs the simulation to compare both classes of models (linear and nonlinear).

The code of the experiment is illustrated in Figure 2.88. Initially the nonlinear model is used, which is integrated within about 250 seconds starting from an initial head equal to zero. Next, to simulate the linear model, the modeller must calculate the steady state for $q_{e}$ equals $10\mathrm{m}^{3} / \mathrm{s}$ . This is done by using the EcosimPro STEADY() command, which takes the system to the state in which the derivatives of the dynamic variables are zeroed. If no steady state is reached, the function returns STEADY_NOK.

The following figure illustrates the evolution of the tank head, both for the linear and the nonlinear model, after executing the above experiment (Figure 2.89).

# Figure 2.88

Code of the Tank experiment.

```txt
EXPERIMENT exp1 ON tank.default  
INIT  
h = 0  
BOUNDS  
qe = 10+1*step(TIME,150)  
BODY  
-- Simulation with nonlinear model  
TIME = 0  
TSTOP = 250  
CINT = 0.1  
NEW/Branch("nonlinear model")  
INTEG()  
-- Stationary around qe=10  
qe=10  
STEADY()  
qe_est=qe  
h_est=h  
-- Simulating linear model around operation point  
model=linear  
NEW/Branch("linear model")  
TIME=0  
TSTOP = 250  
INTEG()  
END EXPERIMENT 
```

Evolution of tank head with both models $(1\mathrm{m}^3 /\mathrm{s}$ step).

Figure 2.89   
![](images/b1831dbc428b89a87b0ee931857f9462eff211730a582cce6f490f3a5d40b044.jpg)  
Figure 2.89 shows that the responses of the nonlinear and linear models are very similar since they work close to the operating point around which the system has been linearised. However, stepping away from that, the linear approximation is not so valid. This is illustrated in Figure 2.90, which plots the responses of both models for a $3\mathrm{m}^3/\mathrm{s}$ step. It shows a greater difference between both simulations.

Figure 2.90   
![](images/35bcb2b657d98d0b406ef764626b1bd2a12996e88748b73efc15bae60861bd6d.jpg)  
Evolution of tank head with both models $(3\mathrm{m}^3 /\mathrm{s}$ step).

So far, all the experiments have been written in EL code, such as in Figure 2.88, because it is the most versatile way to configure an experiment. However, EcosimPro provides a graphics wizard for carrying out simple experiments (transient calculations, steady calculations and parametric calculations) so that a novice user can quickly simulate models without ever having to write an experiment file. This is done by defining what EcosimPro calls "calculation" in a valid partition; simply right click on it and select the option New Calculation. Although it is called calculation to differentiate it from the experiments in EL code, it actually creates an experiment. Next is to configure the calculation of a transient for the tank in the example with nonlinear dynamics.

Figure 2.91   
![](images/83402703594a86c2d1c7dc125c2a86b199f4ed3809f75f0d5da9c49b56818cb0.jpg)  
Creation of a new calculation.

A window opens displaying the experiment to be created, called $exp2$ in this example. Right-click on it to add cases, which are sets of different calculations. The experiment can also be renamed, or existing cases deleted.

Adding a new case.

![](images/bb903b3d1300ea0df24ccaf7401d23dba9c2659f440592cc0c7b56e14a0bd2af.jpg)  
Figure 2.92

As before, right-click on the new case to add the necessary transient, steady or parametric calculations. This case uses a transient calculation.

Adding a transient calculation.

![](images/9ae9f493f70a3e776452489c78e326ecf7056fac66a61091d24a28894f89a523.jpg)  
Figure 2.93

This calculation is dependent on the case in which it has been created. Double-clicking on it opens the window illustrated in Figure 2.94 for entering the general information for model integration (integration method, initial and final integration time, communication interval, tolerances, etc).

Assistant for transient calculation (general information).

![](images/52a836cfc765a32ec6e3ee842619c34f706058243b747c18514108396cdebe58.jpg)  
Figure 2.94

Another window will then open to initialize the boundary variables, algebraic variables and state variables (Figure 2.95) and, to end, a summary of the configured experiment is displayed (Figure 2.96).

![](images/accde9b8e955f89218041a22989911bb0a220a4fc7e3f16bb8ae11525495036b.jpg)  
Figure 2.95

Assistant for transient calculations (initialization).

![](images/18e25dfdfdb847f2b6b44318e5eee1b129660a1494373fce8baab4d3feef87d4.jpg)  
Figure 2.96

Assistant for transient calculations (summary).

Once the experiment has been defined it must be saved by clicking the Save icon.

![](images/7be5cbf3a04b54d65311e9cdf98cf3bf5cee43e5b808385125c4055e3d931f36.jpg)  
Figure 2.97

Saving the calculations.

![](images/b6058db5ccf389f1558a941c0694a65b38bc166a9b9c7ed67ddff9249839a733.jpg)

A window opens for defining the general configuration for solving transients (integration method, times, tolerances, etc), similar to that of the transient calculations, and selecting an integration time, here of 150 seconds. As in the other calculations, the next window is where to initialize the boundary variables, state variables, etc. The last window displays a summary of the configured parametric calculation. Simulating this experiment yields the transients illustrated in the figure below:

Time response for the parametric calculation as a function of $q_{e}$

![](images/1cf518a64f14c4d84645e008f62f21fe1c04a934a12123849bfd2dc84e1fe863.jpg)  
Figure 2.102

# 2.10

# Diode

The next example models a series circuit made up of a $5\mathrm{V}$ sinusoidal power supply, a $1000\Omega$ resistor and a diode. The diode is modelled in two different ways: with a Shockley model equation and with the equations of an ideal diode by sections.

In the ideal model by sections, if the voltage across the diode is greater than the threshold voltage, it enters into conduction and the voltage between both ends of the diode $V_{D}$ is equal to the threshold voltage $V_{0}$ . The current depends on the load on the rest of the circuit. Otherwise, if the voltage is less than the threshold voltage, the diode cuts out and circuit current is zero. The voltage at both ends of the diode is equal to the supply voltage.

On the other hand, using the following equation, the Shockley model relates the voltage at both ends of the diode and the current that crosses it:

$$
I = I _ {s} \left(e ^ {\frac {V _ {D}}{V _ {T}}} - I\right) \tag {2.18}
$$

where $I_{s}$ is the saturation current and $V_{T}$ is the voltage due to the temperature (on the order of $26\mathrm{mV}$ at $25^{\circ}\mathrm{C}$ ).

The following figure illustrates the code with which this diode component is modelled, in which the two previous models are included. The equations used depend on a construction parameter.

```txt
COMPONENT diode (INTEGER type=1)  
DATA  
REAL Is=10e-12 UNITS "A" "saturation current"  
REAL Vt=0.026 UNITS "V" "Thermal voltage"  
REAL Vo=0.7 UNITS "V" "On-voltage"  
REAL R=1000 UNITS "Ohm" "Resistance"  
DECLS  
REAL Vs UNITS "V" "Voltage source"  
REAL Vr UNITS "V" "Resistance voltage"  
REAL Vd UNITS "V" "Diode voltage"  
REAL I UNITS "A" "Circuit current"  
CONTINUOUS  
Vr=I*R  
Vs=5*sin(TIME)  
IF (type==1) INSERT  
-- Ideal diode  
SEQUENTIAL  
IF (Vs > Vo) THEN  
Vd=Vo  
I=(Vs-Vd)/R  
ELSE  
I=0  
Vd=Vs  
END IF  
ENDSEQUENTIAL  
ELSE  
-- Shockley diode equation  
I=Is*(exp(Vd/Vt)-1)  
I=(Vs-Vd)/R  
END IF  
END COMPONENT 
```

# Figure 2.103

Code of the Diode component.

There are new EcosimPro statements and characteristics in the above code. Firstly, after the COMPONENT statement, an integer datum called type is defined to determine the equations to be used for the diode. This is a construction parameter of the diode component. Its value can be changed when obtaining an instance of the component before creating a partition, but during the simulation it will always remain constant. This is what differentiates the construction parameters from the data defined in the DATA section.

The IF-INSERT statement appears in the CONTINUOUS section and is used to insert one type of equation or another based on a condition. In this case, if the construction parameter is 1, the equations of the ideal model by sections are included; otherwise, those of the Shockley model are included. When this statement is used, the conditions for inserting one type of equation or another must be based on construction parameters, since the modeller needs to know what equations will be used before the model is generated. That way, the equations will not change during the simulation.

To define the behaviour of the ideal diode by sections, a sequential block of equations is utilised where an $IF$ block is used. This is achieved using the reserved words SEQUENTIAL and END SEQUENTIAL. Although the SEQUENTIAL block is declared in the CONTINUOUS section, its internal code is executed in a completely sequential fashion. Conditional instructions, loops, etc, can be used inside it. When the model equations are being sorted, the block is treated as a unit.

Next, the modeller creates a component called diode_comp where the behaviour of the two models of the diode is compared. Within this component two diode type components are declared; one that uses the ideal diode and another that uses the Shockley model.

# Figure 2.104

Code of the Diode component.

```asm
COMPONENT diode_comp
TOPOLOGY
    diode (1) diode_ideal
    diode (2) diode_shockley
END COMPONENT 
```

The instance of components now created in another new one is attained in the TOPOLOGY section. As shown in Figure 2.104, each component type must be followed by a unique name (in this case diode_ideal and diode_shockley). In addition, the construction parameters are configured just after the component type. In the diode_shockley the construction parameter type is set to 2 so that the equations of the Shockley model are inserted when the model is generated.

Once the model is simulated, the voltages at both ends of the resistor and at both ends of the diode for both components are those illustrated in the following figure.

# Figure 2.105

Time response of the diode_comp component.

![](images/16b53709bb3882e20beb17658891949e34a537180d29df237008e1e6bc3cf005.jpg)

Finally, the following figures illustrate the characteristic curves of each diode when current $I$ is plotted versus the voltage at both ends of the diode.

![](images/8aa7a7bc490a289f60d0c8636da43be03f433d1b24366fc0cee2da099407799b.jpg)

![](images/27b1731534dbce57bf92fd4578e776ee72b8ec88b3eec3959c2993fe46b3aa19.jpg)  
Figure 2.106

Characteristic curves of both diodes.

![](images/b2d2de74bfdce3ee6e7bf3650be3a8370c5044c35f534bcfdff4a6befe035366.jpg)

# Construction of Libraries

Chapter 3

3.1

# Introduction

One of the advantages of object-oriented modelling (OOM) is the possibility of reusing the components. Thus, the code only needs to be written once and it can be used as often as necessary. The inheritance mechanism allows generic components to be written and then to gradually specialise them as other new ones are built. This chapter sets out how these two powerful tools provided by the OOM are used to build component libraries. Two examples from different contexts will be used: one library of electrical components and another one of mechanical components.

The design is an important part of the creation of libraries. It is important to be aware of the level to be reached for the design of a library and what the purpose of that library is. The level of detail of a component for an engineer in the field of electronics is not the same as the level of detail that a physician designing semiconductor devices needs.

3.2

# Creation of an Electrical Library

Now that the advantages of this type of modelling have been established, a comparison of the various stages that the modeller needs to complete to obtain good designs in its models shall be set out. It must be noted that experience is the main factor that will allow the modeller to deal with modelling issues in a natural and intuitive way.

When the modeller sets out to create a component library, it is hard to know where to begin. The following points serve to somehow explain the methodology to be followed to obtain a good library. A library of electrical components shall be built step by step with a specific example. The methodology of object-oriented programming shall be used as a basis: analysis of the problem, design of the system and implementation. Each of these points shall be analysed one by one, bearing in mind that the syntax used corresponds to EcosimPro.

This section presents the process for the creation of an electrical library in Ecosim-Pro, with the stages of analysis, design, coding, creation of charts and simulation.

# 3.2.1 Analysis

The first step will be to analyse the requirements to be met by the final library. The components and ports to be modelled shall be identified and formulated as precisely as possible. For instance, in the case of a simple electrical library, the following components shall be modelled:

- Source of sine voltage: its main characteristic is that its voltage varies sinusoidally, in particular:

$$
v = A \cdot \sin (2 \cdot \pi \cdot f r e q \cdot T I M E) \tag {3.1}
$$

where

- $\nu$ is the voltage between terminals, and is measured in volts (V).   
- $A$ is the amplitude, which remains constant.   
- $freq$ is the frequency of the signal, measured in hertz (Hz).   
TIME is the independent variable for time.

- Source of constant voltage: its main characteristic is that it produces constant voltage. Its equation is as follows:

$$
\nu = \nu_ {0} \tag {3.2}
$$

where:

- $\nu$ is the voltage between terminals. Measurement in volts.   
- $\nu_{0}$ is the constant voltage value.

- Constant power source: it produces a current that is constant in time. Its equation is as follows:

$$
i = I _ {0} \tag {3.3}
$$

where:

- $i$ is the current from the source, measured in amps (A).   
$I_{0}$ is the constant current value.

- Resistance: the voltage between both its ends is proportional to the current through it (Ohm's law)

$$
\nu = R \cdot i \tag {3.4}
$$

where:

- $\nu$ is the voltage between the ends of the resistors.   
- $i$ is the current through the resistor.   
- $R$ is the value of the constant, called resistor and measured in ohms.

- Capacitor: a device that is used to accumulate electrical power that can later be delivered to the circuit. Its equation is as follows:

$$
v ^ {\prime} = \frac {i}{C} \tag {3.5}
$$

where:

- $\nu'$ is the derivative of the voltage between the ends of the capacitor (V/s measurement)   
- $i$ is the current through the capacitor   
$C$ is the capacity of the capacitor, measured in farads (F).

- Inductor: an electrical device that stores power as a magnetic field and then sends it to the circuit during the discharge process. Its equation is as follows:

$$
v = L \cdot i ^ {\prime} \tag {3.6}
$$

where:

- $\nu$ is the voltage between the ends of the inductor.   
- $i'$ is the derivative of the current with respect to time.   
- $L$ is a constant value known as inductance that is measured in henries (H).

- Ground: used as a reference of voltage in a circuit. By convention, it is considered to be zero. Its equation is as follows:

$$
\nu = 0 \tag {3.7}
$$

where:

- $\nu$ is the earthing voltage.

What are the common aspects of these devices? Firstly, they all have two terminals, they are used to connect the devices to each other, except for the earthing connection, which only has one. What are the physical variables to be modelled? The voltage and current through each device. It is therefore necessary to define a communications port to link the various components with a common interface. This is described in the following section.

# 3.2.2 Creation of Terminals: Port Class

The EcosimPro components are connected to each other by means of interfaces known as ports. These define the variables that the devices will share. Their syntax is as follows:

```txt
PORT port_name declaration_of_variables END PORT 
```

An element of this type shall be created and identified as _elec_port. It shall include the voltage and current as variables. _elec_port shall be used to build the terminals of the devices. Thus, _elec_port could, in principle, be defined as follows:

```txt
PORT elec_port REAL v UNITS "V" "Voltage" REAL I UNITS "A" "Current" END PORT 
```

EcosimPro allows even more refinements. The voltage is the same in all the components connected to each other. This can be shown with the EQUAL modifier. Additionally, the sum of the input and output currents to/from a node is the same (Kirchoff's law). This is indicated with the SUM clause, so the resulting definition of elec_port is as follows:

```txt
PORT elec_port  
EQUAL REAL v UNITS "V" "Voltage"  
SUM REAL I UNITS "A" "Current"  
END_PORT 
```

Considering that components C1, C2 and C3 are connected to each other by means of the elec_port $p$ interface, as shown in the following diagram:

Wiring diagram.

![](images/f921553dff4800dbaf521aab06515b16787536f8b6396cb52de6bfcb55480bf1.jpg)  
Figure 3.1

What would be the result of analysing this diagram and generating the equations involved in the links between these components?

- For variable $\nu$ of elec_port modified by EQUAL, the following equations are generated:

$$
\mathrm {C} 1. p. v = \mathrm {C} 2. p. v
$$

$$
\mathrm {C} 1. p. v = \mathrm {C} 3. p. v
$$

- For variable $i$ of elec_port, modified by SUM, the equation is as follows:

$$
C 1. p. i + C 2. p. i + C 3. p. i = 0
$$

This process shall be explained in further detail in Section 5, on the subject of equation generation.

# 3.2.3 Creation of the MY_ELECTRIC_LIB Library

To create the electrical library identified as MY_ELECTRIC_LIB, click on File, then on New and then on Library... A window pops up to type the name of the library, as shown in Figure 3.2.

![](images/85eb38275bb120ebff9fb8b77a7e6d6b631e3dec518709c5035b95485dc8dd3a.jpg)  
Figure 3.2

Creation of a new library.

MY_ELECTRIC_LIB shall include the port file, which includes the code for elec_port, by selecting File, New and Source File..., as shown in Figure 3.3.

![](images/6c053ceb4f4dd6537571229899ec5932f23667bf4afc47be164899a107c00fb2.jpg)  
Figure 3.4

Figure 3.3

Adding the port file to MY_ELECTRIC_LIB.

The coding for elec_port is shown in Figure 3.4.

```txt
/\*This port is used for all components of this library\*/   
PORT elec_port /\*variables declaration \*/ /\*The voltage is equal for all bornes \* connected to the same node \*/ EQUAL REAL v UNITS "V" "Voltage" /\* The sum all of currents in is equal to \* the sum all currents out \*/ SUM REAL i UNITS"A" "Current"   
END PORT 
```

Coding of elec_port.

This code is set out below:

- Firstly, define the name of the component and its class by: PORT elec_port   
- Create variable $\nu$ for the voltage, which is of REAL type and precede it with modifier EQUAL to indicate that all the terminals connected between them have the same voltage.   
- Then create variable $i$ for the current, of REAL type. As indicated above, the sum of the input current to a node is equal to the sum of the output currents. This is shown with the SUM indicator.   
- Finally, the definition of elec_port is closed with END_PORT.

# 3.2.4 Creation of the Components

Once the port that will be used as the interface for connecting the various components has been established, the coding of the library components shall be addressed. For this purpose, a file with all the definitions of the components decided during the design phase shall be created.

A new file shall be created and identified as components, as shown in Figure 3.5. To do this, click on File, New and then Source File... Write the name and click on OK.

Creation of the components file.

![](images/4df58f83457876cee583c5b1ead75af1246097934ec5e993574f717dc2f43e56.jpg)  
Figure 3.5

The following elements must be specified to define a component:

- Terminals: these are specified by means of elements of $PORT$ class. In the case of the MY_ELECTRIC_LIB library, only one element of this class has been defined: $elec\_port$ . The number of $elec\_port$ variables specified needs to be the same as the number of terminals. Additionally, the direction of the current must be specified for a terminal: if the input direction is positive, the $IN$ clause is used; on the other hand, if the output direction is positive, $OUT$ is used instead (see Figure 3.6).

Positive direction for IN, and positive for OUT.

![](images/691db210cd1cf419f2f8d06a2791df6e6b96083be9c8a3f34f7f867e7e027c89.jpg)  
Figure 3.6

![](images/a7acc021211424e2e52ca9ec3b04a799d13bc11d09273721503eec74a1b25b19.jpg)

In the case of components with a single terminal, the following statement is used:

The following shall be used for components with two terminals:

IN elec_port p

IN elec_port n

Where $p$ indicates the positive terminal and $n$ the negative one. Since both terminals have the IN clause, the positive direction of the current is towards the inside of the component for both.

- Data: are the variables that do not change within a simulation. For example: for the Resistance component, the datum would be the value of its resistance $(R)$ , while the capacity $(C)$ is used for capacitors and inductance $(L)$ is used for inductor.   
- Variables: those indicated during the design stage shall be defined: $V$ for voltage and $i$ for current.   
- Equations: those that apply for each component shall be detailed, together with those that serve to link to the terminals.

The syntax for the definition of a component is as follows:

```txt
COMPONENT component_name
PORTS
	ports Declarations
DATA
	 data Declarations
DECLS
	variables declarations
CONTINUOUS equations declarations
END COMPONENT 
```

Some sections can be omitted if nothing is declared inside of them.

# 3.2.5 Resistance Component

A resistor is a physical device with two terminals that follows Ohm's law: the difference in potential between its ends is proportional to the current through it. The proportionality constant is called resistance, is represented by $R$ , is specific for every material and is measured in ohms. Its modelling is developed below:

- Terminals: there are two terminals. They are specified as set out in Section 3.2.4.

```txt
IN elec_port p  
IN elec_port n 
```

Data: there is only one, $R$ (rated value of the resistance). By default it shall be considered to be of 1000 ohms.   
- Variables: as set out in Section 3.2.3, they shall be $v$ for voltage and $i$ for current.

# - Equations:

Constitutive equation: Ohm's law

$$
v = R \cdot i \tag {3.8}
$$

Equations for connection with the terminals:

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.9}
$$

$$
p. i + n. i = 0
$$

The first equation of (3.9) indicates that the voltage of the resistor equals the difference in voltage between the terminals. The second one is that the current through the resistor is the one that enters through terminal $p$ . The third equation establishes that the current that enters through terminal $p$ exits through terminal $n$ . It must be noted that the positive direction of terminal $n$ has been defined as inwards, and current leaves through it, so the sign of the current shall be negative for this terminal.

Figure 3.7 shows the coding for the resistance component, which has been identified as Resistor, within the components file. The code is described below:

- The component is stated with the key word COMPONENT.   
- The terminals are indicated in the PORTS section.   
- The data within the DATA section. In the case of the resistance, only $R$ is defined with a value of 1000.   
- The variables within section DECLS. The only necessary variables are $V$ for voltage and $I$ for current.   
- The equations within the CONTINUOUS section.   
The statement ends with END COMPONENT.

# Figure 3.7

Code for the resistance component (Resistor).

```txt
COMPONENT Resistor  
PORTS  
/* bornes declaration */  
IN elec_port p  
IN elec_port n  
DATA  
/* parameters declaration */  
REAL R=1000 UNITS "Ohms" "Resistance"  
DECLS  
/* component variables declaration */  
REAL v UNITS "V" "Voltage"  
REAL i UNITS "A" "Current"  
CONTINUOUS  
/* This ecuation links the component ports */  
p.i+n.i=0  
/* These ecuations link the component with its ports */  
v=p.v-n.v  
i=p.i  
/* Components ecuations */  
v=R*i  
END COMPONENT 
```

# 3.2.6 Capacitor and Inductor Components

The statements of the capacitor and inductor components have several points in common with resistance, as shown below:

- Terminals: two of them. They are stated in the same way as the resistor.

```txt
IN elec_port p  
IN elec_port n 
```

Data: each of them has a single datum.

- $C$ for the capacitor (rated value of the capacitor), which is of $10^{-6}$ farads by default.   
- $L$ for the coil (rated value of the coil). $10^{-3}$ Henries by default.

- Variables: as set out above, they are $\nu$ and $i$ for the resistor.   
Equations:

Constitutive equation for the capacitor:

$$
v ^ {\prime} = \frac {i}{C} \tag {3.10}
$$

Constitutive equation for the inductor:

$$
v = L \cdot i ^ {\prime} \tag {3.11}
$$

Equations for connection with the terminals (same as for the resistance):

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.12}
$$

$$
p. i + n. i = 0
$$

Figure 3.8 and Figure 3.9 show the code for the capacitor and the inductor, respectively.

```sql
COMPONENT Capacitor  
PORTS  
/* bornes declaration */  
IN elec_port p  
IN elec_port n  
DATA  
/* parameters declaration */  
REAL C=1e-6 UNITS "F" "Capacitance"  
DECLS  
/* component variables declaration */  
REAL v UNITS "V" "Voltage"  
REAL i UNITS "A" "Current"  
CONTINUOUS  
/* This equation links the component ports */  
p.i+n.i=0  
/* These equations link the component with its ports */  
v=p.v-n.v  
i=p.i  
/* Component equations */  
v'=i/C  
END COMPONENT 
```

Figure 3.8

Code for the capacitor component (Capacitor).

# Figure 3.9

Code for the inductor component (Inductor).

```txt
COMPONENT Inductor   
PORTS /\* bornes declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL L=1e-3 UNITS "H" "Inductance"   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
\*/ These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
\*/ Component equations \*/ v=L\*i'   
END COMPONENT 
```

# 3.2.7 Power Supply Component

The constant and sine power source statements are similar in several points to the above components.

- Terminals: it has two of them. They are stated as shown in section 3.2.3.

IN elec_port p

IN elec_port n

Data: the data for each source are indicated.

- Constant power source: it only has one datum, voltage $V_{0}$ .   
Sine power source: it has two data, amplitude $A$ and frequency freq.

- Variables: as in the above cases, they are $\nu$ and $i$ .

Equations:

Constitutive equation for the constant source:

$$
\nu = V _ {0} \tag {3.13}
$$

Constitutive equation for the sine source:

$$
\nu = A \cdot \sin (2 \cdot \pi \cdot f r e q \cdot T I M E) \tag {3.14}
$$

where:

$freq$ is the frequency of the signal.

$A$ is the amplitude.

Equations to link with the terminals (the same as for the above components):

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.15}
$$

$$
p. i + n. i = 0
$$

Figure 3.10 shows the code for the constant power source and Figure 3.11 shows the code for the sine power source.

```txt
COMPONENT VC   
PORTS /\* bornes declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL V0=5 UNITS "V" "Voltage"   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
\*/ These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
\*/ Component equations \*/ v=V0   
END COMPONENT 
```

```txt
COMPONENT VS   
PORTS /\* ports declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL A=220 UNITS "V" "Amplitude" REAL FREQ=50 UNITS "Hz" "Frequency" REAL PI=3.1415926   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
\*/ These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
\*/ Component equations \*/ v=A\*sin(2\*PI\*FREQ\*TIME)   
END COMPONENT 
```

# Figure 3.10

Code for the constant power source $(VC)$

# Figure 3.11

Code for the sine power source $(VS)$

# 3.2.8 Constant Power Supply Component

This constant power supply always delivers a constant current. It is similar to the above components.

- Terminals: it has two of them. They are declared as stated in Section 3.2.3, in the following way:

```txt
IN elec_port p  
IN elec_port n 
```

Data: it only has one datum: $I_0$ (value of the current), which is 1 A by default.   
- Variables: as set out in 3.2.3, they are $\nu$ and $i$ .   
Equations:

Constitutive equation:

$$
i = I _ {0} \tag {3.16}
$$

Equations for connection with the terminals:

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.17}
$$

$$
p. i + n. i = 0
$$

The code is shown in the following figure:

Figure 3.12

Code for the constant power source (IC).

```go
COMPONENT IC
PORTS
	/* bornes declaration */
	IN elec_port p
	IN elec_port n
DATA
	/* parameters declaration */
	REAL I0=1 UNITS "A" "Current"
	DECLS
	/* component variables declaration */
	REAL v UNITS "V" "Voltage"
	REAL i UNITS "A" "Current"
	CONTINUOUS
	/* This equation links the component ports */
	p.i+n.i=0
	/* These equations link the component with its ports */
v=p.v-n.v
	i=p.i
	/* Component equations */
i=-I0
END COMPONENT 
```

# 3.2.9 Ground Component

The Ground component only has one terminal and its voltage is always zero. It is described below:

- Terminals: it has one of them. It is stated as follows, as shown in Section 3.2.3:

IN elec_port p

Data: it has no data.   
- Variables: as set out in 3.2.3, they are $\nu$ and $i$ .   
- Equations:

Constitutive equation:

$$
\nu = 0 \tag {3.18}
$$

Equations for connection with the terminal:

$$
v = p. v \tag {3.19}
$$

$$
i = p. i
$$

Figure 3.13 shows the code for the implementation of this component.

COMPONENT Gnd   
PORTS /\* ports declaration \*/ IN elec_port p   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current" CONTINUOUS /\* This equation links the component ports \*/ $v = p.v$ i=p.i   
/\* Component equations \*/ $v = 0$ END COMPONENT

Figure 3.13

Code for Ground (Gnd).

# 3.2.10 Refinement of the Components

It can be seen that the codes of the above components have many lines that repeat. Is there any way to avoid this? Fortunately, OOM methodology includes an inheritance mechanism which allows generic elements to be defined. These elements contain all the common characteristics of a set of devices plus some specialised classes.

The abstraction mechanism is used to define a generic component of two terminals. This will later be used to build all the others.

Abstract classw TwoPins is created so as not to repeat codes. This class shall include all the common characteristics of the components with two terminals, which are as follows:

- They have two terminals, which are declared as:

```txt
IN elec_port p  
IN elec_port n 
```

- The variables are $\nu$ for voltage and $i$ for current.   
- Only the equations that link ports one to another and that link variables $\nu$ and $i$ to ports $p$ and $n$ are detailed.   
- It is stated as an abstract component (therefore, it cannot be instantiated), by means of the word ABSTRACT, which is typed before a COMPONENT.

The difference between TwoPins and any other component is that the former does not include specific parameters for each component or the constitutive equation. Figure 3.14 includes the coding of TwoPins (within the components file).

Figure 3.14

Code for TwoPins.

```txt
ABSTRACT COMPONENT TwoPins   
PORTS /\* ports declaration \*/ IN elec_port p IN elec_port n   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current" CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
\*/ These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
END COMPONENT 
```

The definition of components with two terminals is thus simplified. They are all derived from TwoPins (and therefore inherit ports, variables and equations) by means of clause IS_A. Only the specific characteristics of each component have to be included. For instance, $R$ and Ohm's law are used for a resistor. Figure 3.15 shows the new coding for Resistor.

Figure 3.16 to Figure 3.20 show the coding of the new components Capacitor, Inductor, of the constant power source $(VC)$ , of the sine power source $(VS)$ and of the constant source of current $(IC)$ . The Gnd component is of a single terminal, so it cannot be derived from TwoPins and it cannot be modified.

```txt
COMPONENT Resistor IS_A TwoPins  
/* We need to declare only the new variables and equations:  
* R  
* v=R*i  
*/  
DATA  
/* parameters declaration */  
REAL R=1000 UNITS "Ohms" "Resistance"  
CONTINUOUS  
/* component equations */  
v=R*i  
END COMPONENT 
```

Figure 3.15

Code for Resistor derived from TwoPins.

COMPONENT Capacitor IS_A TwoPins   
/\* We only need to declare the new variables and equations: C   
\* $\mathbf{v}^{\prime} = \mathbf{i} / \mathbf{C}$ \*/ DATA /\* parameter declaration \*/ REAL C=1e-6 UNITS "F" "Capacitance" CONTINUOUS /\* component equations \*/ $\mathrm{v^{\prime} = i / C}$ END COMPONENT

Figure 3.16

Code for Capacitor.

```txt
COMPONENT Inductor IS_A TwoPins  
/* We need to declare only the new variables and equations:  
* L  
* v=L*i'  
*/  
DATA  
/* parameter declaration */  
REAL L=1e-3 UNITS "F" "Inductance"  
CONTINUOUS  
/* component equations */  
v=L*i'  
END COMPONENT 
```

Figure 3.17

Implementation of the Inductor component.

COMPONENT VC IS_A TwoPins   
/\*We need to declare only the new variables and equations: $\star$ V0 $\star$ $v = v0$ \*/ DATA /\* parameter declaration \*/ REAL $V_{0} = 5$ UNITS "V" "Voltage" CONTINUOUS /\* component equations \*/ $v = v0$ END COMPONENT

Figure 3.18

Code for the constant power source.

# Figure 3.19

Implementation for the sine power source.

COMPONENT VS IS_A TwoPins   
/\*We need to declare only the new variables and equations: A Freq PI $\star v = V0$ DATA /\* parameter declaration \*/ REAL $A = 220$ UNITS "V"Amplitude" REAL Freq=50 UNITS "Hz" Frequency" REAL PI=3.1415926 CONTINUOUS /* component equations \*/ $\mathbf{v} = \mathbf{A}\star \sin (2\star \mathbf{PI}\star \mathbf{Freq}\star \mathbf{TIME})$ END COMPONENT

# Figure 3.20

Implementation for a constant current source.

COMPONENT IC IS_A TwoPins   
/\* We need to declare only the new variables and equations: $\star$ I0 $\star$ $i = -I0$ $\star$ DATA /\* parameter declaration \*/ REAL I0=1 "Corriente (A)" CONTINUOUS /\* component equations \*/ i=-IO   
END COMPONENT

# 3.2.11 Building a Circuit from the Components

Up to now, the definition and implementation of the components has been explained. The following step would be to connect the components to each other to form circuits that can be as complex as necessary. EcosimPro provides statements to connect them. This concept shall be developed below with an example, taking the MY_ELECTRIC_LIB library as a basis.

Figure 3.21 shows a circuit that will be built with the components developed in the previous sections. The elements shown are as follows:

- Resistors: $r1, r2$ and $r3$ (all of them with a value of $R = 500$ ).   
- Capacitor: $c1$ (with $C = 1e - 3$ ).   
- The source of constant voltage: $\nu c$ (with $V_{0} = 10$ ).   
The ground component: $g$

To simulate this example, a library identified as MY_ELECTRIC_TESTLIB shall be created first, in the same way as in Section 3.2.3. File sample1, with the code for the simulation, shall be added.

Figure 3.22   
![](images/80e71f85a3a71551abeb6aed5f348a364e4aaba13e8d08453b7935e7f8f7696d.jpg)  
Test circuit for the MY_ELECTRIC_LIB library.

Figure 3.21

The USE clause is applied to indicate that the MY_ELECTRIC_LIB library is used with the following syntax:

# USE library_name

This statement shall be written before the definition of the component. It shall be declared with the sample1 identification. Section TOPOLOGY is used to state the components and their connection, with the following syntax:

```txt
COMPONENT component_name
TOPOLOGY
Declaration of elements
Statement of links between elements
END COMPONENT 
```

Below, within the TOPOLOGY section, is a declaration of the three resistors, the capacitor, the source of constant power and the ground (see Figure 3.22). It must be borne in mind that the following shall be written to create a resistor variable: "Resistor name (list of parameters to be modified)". The same process is applied for the rest of the variables.

```c
/\*The clause "USE" declares the libraries to import\*/ USE MY_ELECTRIC_LIB   
COMPONENT sample1 TOPOLOGY /\*CIRCUIT ELEMENTS DECLARATION \*/ Resistor r1 (R=500) Resistor r2 (R=500) Resistor r3 (R=500) Capacitor c1 (C=1e-3) VC vc (V0=10) Gnd g 
```

Use of the MY_ELECTRIC_LIB library.

Once the elements have been stated, a description of how they are linked is needed, so CONNECT is used, with the following syntax:

CONNECT element1terminal1 TO element2-terminal2

Thus, in order to connect terminal -, which corresponds to $n$ , of element $r1$ with terminal +, which corresponds to $p$ , of $r2$ (as shown in Figure 3.20), the following needs to be written: CONNECT $r1.n$ TO $r2.p$

The process shall be repeated until all the elements are linked. The commented code is shown in Figure 3.23.

Figure 3.23

Code for sample1.

/\* The USE clause declares the libraries to import\*/ USE MY_ELECTRIC_LIB   
COMPONENT sample1   
TOPOLOGY $\star$ CIRCUIT ELEMENTS DECLARATION \*/ Resistor r1 (R=500) Resistor r2 (R=500) Resistor r3 (R=500) Capacitor cl (C=1e-3) VC vc (V0=10) Gnd g /\* ELEMENTS CONNECTIONs \*/ $\star$ Connect source to: \* r1 \* g \*/ CONNECT vc.p TO r1.p CONNECT vc.n TO g.p /\* Connect r1 to: \* r2 \* r3 \*/ CONNECT r1.n TO r2.p CONNECT r1.n TO r3.p /\* Connect r3 to: \* c1 \*/ CONNECT r3.n TO c1.p /\* Connect Ground to: \* r2 \* c1 \*/ CONNECT r2.n TO g.p CONNECT c1.n TO g.p   
END COMPONENT

The following procedure is applied to simulate component sample1: firstly, the compilation is done; then, the default partition is created; finally, an experiment is added. Thus, the same procedure is applied for any component in Chapter 2.

Once the simulation is complete, some results may be shown. Figure 3.24 shows a chart for the current from terminal $p$ of the power source (it must be borne in mind that since $IN$ defined the positive direction of the inward current, it shall be negative at the outlet) compared with the current entering terminal $p$ of $r1$ .

Figure 3.24   
![](images/d0bda94bc19e6c9163c57abcbb0deac3db7f53a974b40d93f32eecd6e9c00827.jpg)  
Chart to compare $r1.i$ and $\nu c.i$

![](images/9747a126707439f09c054b5590a8d1546375d10ee6264fd8726f6894d9517dfc.jpg)  
Figure 3.25 shows the voltage value for $r1.n$ , $r2.p$ and $r3.p$ , which shall be the same thanks to the EQUAL clause of the connection ports.

Figure 3.25   
![](images/31a93a8ace0f34cb22e51c8ad66c866572529df92297b715d4289c6e0815fbbc.jpg)  
Voltage in $r1.n, r2.p$ and $r3.p$ .

![](images/2edb15419e4ce74e51a3e0d1a05b7a5828980b35afbf07217da03dd0a2515b72.jpg)

# 3.2.12 How to Associate Icons to Components

There is a possibility of creating libraries textually and then creating more complex components from them. Additionally, EcosimPro provides a tool to assign icons to the library components. This will allow more complex components to be defined simply with the icons of the libraries and connections between them, so that the speed of

development will be greater. The EcosimPro compiler translates the graphical symbols and their connections in the appropriate code, thus saving the user this process. This section provides a step-by-step explanation of how to assign an icon to each element of the MY_ELECTRICLIB library.

The following steps shall be followed to create the icons for components of the MY_ELECTRIC_LIB library:

1. Select the library, as shown in Figure 3.26:

Selecting the MY_ELECTRIC_LIB library.

![](images/978d8da50ff6ed10fa71c9aed9e13eb49c3249f23f663dffab5d23fc25ed6f40.jpg)  
Figure 3.26

2. Click on the icon of the toolbar circled in red circle, as shown in Figure 3.27:

Generate symbol of a component.

![](images/e4226ef0eb50335ead7404a296a8660669209e3c6f315cc5cf2b1861f97dbcd4.jpg)  
Figure 3.27

3. A dialogue box shall appear to select the component that is to be associated to the icon (Figure 3.28). The first one will be _elec_port, by clicking on its name. Click on OK to display a dialogue box where the colour for the port shall be selected. In this example, red is the colour selected.

Selecting the component to generate the symbol.

![](images/b209a6c2746d2fd75d3c5bc22a0f6e6cc1f104e68f42266648d0b9c9af28863c.jpg)  
Figure 3.28

4. Click on OK in the dialogue box, Figure 3.29. The icon for elec_port appears in the lower panel of EcosimPro, as shown in Figure 3.30 on the left.   
5. The icon for Resistor is created. As in step 2, select Resistor in the dialogue box of Figure 3.28 to display the drawing canvas that can be seen in Figure 3.30 on the right.

![](images/7588fbebfe19e1ed101b6c4b47b87dc73ed52cc0c6763741fc6e4c0dd19de453.jpg)  
Figure 3.29

Select the colour for elec_port.

![](images/e179b2846297dc0268f152d01ff5b92bbbd1541f26705837e241a1e6d12dae07.jpg)  
Figure 3.30

Symbol created for elec_port and canvas.

The toolbar to the right of the canvas is used to build the icons associated to the components. Before proceeding, an explanation of its elements is provided below:

![](images/60f546cef21cf6f20d2f228c7de7fef06c0a6919b6d2f3c7ce96c292cf6cb50e.jpg)

Selects components.

![](images/c655a1feb4494c496f9076c722b48f9e9c0977c2eba3302dee3840e9cb4a3df8.jpg)

Creates links between components, which corresponds to the statement CONNECT.

![](images/c3c1889554ce8122013824d2001929087c131ffa9da34a5f4f29188241ff8b8c.jpg)

Draws straight lines.

![](images/75d924402e76cbd62b34bcb0def0d38845b065ea4ceb1579d07dbf2f6e85a32f.jpg)

Draws horizontal or vertical lines.

![](images/e7c236488d2aa3331f1abec8242f53ad6aece4a8b8029e5a3f59941f0fdd2fe3.jpg)

Draws open or closed polygon lines.

![](images/17a8a506592b70dce197e06e9261cff13900f50ce70aed8f5197af90028382d2.jpg)

Creates Bezier curves.

![](images/447472108306c5abe4611cc431234a3817821d0c9859933cbb77c4aa1f8e95be.jpg)

Draws a closed polygon with fill colour.

![](images/87ac6e54642641a35a6488a123e242b380c795cef892fa5fd40c8c4bc7311b26.jpg)

Creates a square with fill colour.

![](images/67b5ca652a45a119bf949474cea27ff51f880da44b0330ac44d2e1d6d79e351e.jpg)

Draws a rectangle with fill colour.

![](images/b0709269639ade8463407eef7b90a0ebdaecb8235a16364d6c1df23303d27e2c.jpg)

Draws a circle with fill colour.

![](images/e3f701c146023c1a28839a40e765ba258603cf2a433d764dc5b1b80fb7a5e96c.jpg)

Draws an ellipse with background colour.

![](images/c33b856122d9c32597e675b23fc5007fd33e6f90d1cae53d85e7b7286b2befe4.jpg)

Draws Bezier curves with fill colour.

![](images/f4a5ad32700f7b34c21db689633cd1c2f777a80e7a8794571b0dbd76ad3d3e24.jpg)

Adds text.

![](images/83bac2b5c143bdf77b0f6f5e1b970ced36ada1b674b60e15b0c7cbae3db93293.jpg)

Inserts an image contained within a file.

6. The following steps shall be applied to create a Resistor icon:

- Delete the rectangle with the black edge that appears in Figure 3.30 (by right-clicking on it and selecting delete on the menu that appears).   
- Create a horizontal rectangle of dimensions $5 \times 3$ . Its fill colour shall be selected from the Fill Properties... option in the right-click menu.   
In the above dialogue box, click on the black button to display a box for colour selection. Select green and click OK, Figure 3.29.   
- Port $p$ is moved to the left of the Resistor, while $n$ is moved to its right.   
- An $R$ is drawn over Resistor with Arial font, size 12 and bold lettering, as shown in Figure 3.31.   
Drag the $R$ until it is over the rectangle and centre it (if necessary, it can be set not to fit the grid by means of the button on the top toolbar. In order to reactivate the fitting, click on this button again):

![](images/6e65eff9d7c53d9d9ebe5a2b8ffb8911191da73ed4eb9dc2856089f2370050f9.jpg)

Draw two straight horizontal lines to join terminals $p$ and $n$ with the rectangle.   
- Finally, the symbols $+$ and $-$ are written on ports $p$ and $n$ , respectively. With Arial font, size 12 and bold lettering.

Writing an R to place it over Resistor.

![](images/5c2794404a37283c8484e98e17c29adff11d17b803c0b82dff9c6e59c6966524.jpg)  
Figure 3.31

The resulting drawing is as shown in Figure 3.32:

![](images/8b52d0c7bdc0bd8542edea1e3de1c35842233cdbcd1a52a07b25067c639b7664.jpg)  
Figure 3.32 Icon for Resistor.

7. The same process shall be applied for Inductor, only replacing the R for an L. The end result shall be as shown in Figure 3.33:

![](images/4bde0789d087a6bd07976b3451e402f886b32c0fa7d64b96f9f89c42f8aa119e.jpg)  
Figure 3.33 Icon for Inductor.

8. In the case of the Capacitor two vertical lines with a thickness of 2 (selected by clicking on one of them and selecting the option from the Line Properties... menu, Figure 3.34, left. The dialogue box of Figure 3.34, right, appears and the thickness can be selected. The completed icon for the Capacitor is shown in Figure 3.35.

![](images/890d5dad28991fa208d79c07e6d8b5c40bfc78d42339bc69d0fefa349b470f45.jpg)  
Figure 3.34 Selecting the menu to change the thickness of the line.

8. The following figures show the symbols for the constant power source, sine power source, constant current source and ground. A Bezier curve has been used in Figure 3.41 to draw the sine function within the green circle.

![](images/e8219bd5952210b1bad43fe19bb7b996d5bf81dd81b415634ef11555439f4285.jpg)  
Figure 3.35 Icons of the Capacitor, $VC,VS,IC$ and Gnd.

# 3.2.13 Graphical Construction of a Circuit

This section explains the process to be followed to build and simulate a circuit from the circuits of the MY_ELECTRIC_LIB library. Specifically, a circuit formed by the following shall be simulated:

- A constant power source, $i_c$ .   
- Two resistors (Resistor), $r1$ and $r2$ .   
One capacitor (Capacitor), c.   
Ground $(Gnd),g$

The circuit shall have two networks: the first one shall cover $ic$ , $r1$ and $r2$ ; the second one shall cover $r2$ and $c$ . The steps to be followed are set out below:

1. Select MY_ELECTRIC_LIB in the top left-hand panel.   
2. Select Schematic View in the top toolbar.   
3. In the File menu, select the New option and then Schematic in the submenu, Figure 3.36. Select MY_ELECTRIC_LIB_SAMPLES in Library, and write sample2 as the Name. Click OK to create the canvas where the icons of the components need to be dragged to.

Figure 3.36

Creation of the sample2 file in MY_ELECTRIC_LIB_SAMPLES.

![](images/4d9196350c1bf2a1391e611f9e7d0fb6ebf6110e76920545c7f94e1316eecf57.jpg)  
Figure 3.37

4. In order to create the circuit, click on the panel where the components are located and drag them to the drawing panel. The components have been arranged as shown in Figure 3.37.

Layout of the components in the drawing panel.

![](images/c9d2441325044abbe592f8a18150a28839455e2e43f44b7ebf26d5774ad7b0cb.jpg)

![](images/ae199495d280b5f262a02b2ad57948ed02fafacd1cf63d145715836b1a9d7e93.jpg)

![](images/73ec21eab695c7c93c0a99132c2a19b1d64b4f078d7ce157115c3ea534575504.jpg)

![](images/b1a27b8f642a3cfe2b1236f12d02042c91efaab8f3f6891f4dc81b237cbfa264.jpg)

Below is an explanation of the elements of the toolbar located in the lower part of the window:

<table><tr><td>Adjusts the correctors so that they are horizontal and vertical.</td></tr><tr><td>Adjusts the ports to the grid.</td></tr><tr><td>Rotates the icon a free angle.</td></tr><tr><td>Rotates the icon 90° to the left.</td></tr><tr><td>Rotates the icon 90° to the right.</td></tr><tr><td>Creates a symmetrical component.</td></tr><tr><td>Groups components.</td></tr><tr><td>Ungroups components.</td></tr><tr><td>Aligns icons to the left.</td></tr><tr><td>Aligns icons to the centre.</td></tr><tr><td>Aligns icons to the right.</td></tr><tr><td>Aligns icons at the top.</td></tr><tr><td>Aligns icons in the centre.</td></tr><tr><td>Aligns icons at the bottom.</td></tr><tr><td>Distributes horizontally.</td></tr><tr><td>Distributes vertically.</td></tr><tr><td>Makes all the components have the same width.</td></tr><tr><td>Makes all the components have the same height.</td></tr><tr><td>Makes all the components have the same height and width.</td></tr><tr><td>Moves an icon in front of another.</td></tr><tr><td>Moves an icon behind another.</td></tr><tr><td>Moves an icon in front of all the others.</td></tr><tr><td>Moves an icon behind all the others.</td></tr></table>

5. The IC1, Resistor2 and Capacitor1 shall be rotated $90^{\circ}$ to the right so that the positive port is facing upwards. See Figure 3.38.

The canvas after the components have been rotated.

![](images/3fe89d735cf9379b3dced224304bf9b6b8b9c66046b5ce306a192952aea1ecec.jpg)  
Figure 3.38

6. The names and values for the icons have been changed:

- Resistor1 shall be identified as $r1$ ( $R = 500 \, \text{ohms}$ ).   
- Resistor2 shall be identified as $r2$ ( $R = 500 \, \text{ohms}$ ).   
Capacitor1 shall be identified as $c$ ( $C = 1\mathrm{e} - 3$ farads).   
- $IC1$ shall be identified as $ic(I_0 = 1 \, \text{amps})$ .   
Gnd1 shall be identified as $g$

To make that change, double-click on Resistor1, to display the dialogue box that is shown in Figure 3.39. $r1$ shall be written in the Name field and 500 shall be written in $R$ . Click on OK to accept the values. Then repeat the process for the rest of the circuit so that it looks like Figure 3.40.

Dialogue box to change the properties of Resistor1.

![](images/3fef3fafad4bfb6ab04bba8a2b0bdf458624cf1d35f4fe468f5100f396e448c5.jpg)  
Figure 3.39

7. The following shall be done to link the $p$ port of $ic$ with the $p$ port $r1$ : click on

![](images/24125afa7f5671ac0ec0b021dcce53714cbc2a9808d0427802da374f399bfa37.jpg)

Place the mouse over port $p$ of $ic$ until an anchor appears and then click. Move the mouse upwards until it is at the same level as the $p$ port of $r1$ ,

Figure 3.40   
![](images/206637e573b524d72b28aec1cf391a4fcc4d9b726db28826b37dff796f257ce2.jpg)  
Circuit with the name parameters changed.

and click again. Finally, move the mouse until it runs over port $p$ of $r1$ . When an anchor appears again, click on the mouse to establish the path. See Figure 3.41.

Figure 3.41   
![](images/79ed8806edea4c609b79e9d8378b566657b3cf156ebcc3cc2a2e510de025e53d.jpg)  
Link between port $p$ of ic and port $p$ or r1.

8. The process is repeated by linking the following ports:

<table><tr><td>Component 1</td><td>Port 1</td><td>Component 2</td><td>Port 2</td></tr><tr><td>r1</td><td>n</td><td>r2</td><td>p</td></tr><tr><td>r1</td><td>n</td><td>c</td><td>p</td></tr><tr><td>g</td><td>p</td><td>ic</td><td>n</td></tr><tr><td>g</td><td>p</td><td>r2</td><td>n</td></tr><tr><td>g</td><td>p</td><td>c</td><td>n</td></tr></table>

The result can be seen in Figure 3.42.

![](images/7aa47da68b14a11e81ed02629e9b9ae4db4351076e74c6b97f22ed49a688b2b3.jpg)  
Figure 3.42   
Circuit already connected.

![](images/10b9364d9a624f69a5a850c491ed5f62d60449efdb7cd5a372774d5c9448b9df.jpg)  
Figure 3.43 shows the currents through $i_c$ , $r1$ and $c$ after the simulation:   
Figure 3.43   
Currents for ic, r1, r2 and c.

![](images/7ec3f9e1fa764338a3ab8b078a0f3e36ffee28cc9442e29d412c0877b28f56d5.jpg)

![](images/5af2de7f65c3c60109547e5bd88c7707c5e62cf09bfc7bf3de6c03d0a6558458.jpg)

![](images/09e386a2aadf46e0581b096da573ee9697f862a1ca296d50559cd7ecb00e9b68.jpg)

# 3.2.14 Control of Versions of the Library

EcosimPro has a version control mechanism that allows a version to be assigned to each library so it can later be used conditionally with the USE clause.

When a library is created, EcosimPro adds the version.el file, where the information about the version is stored. The structure of this file is as follows:

- Version: the format of the version number of the libraries shall be as follows: "larger_number.smaller_number". Both numbers shall be positive integers   
- Date: it contains the date of creation in a free format.   
Author: it stores the name of the author in a free format.   
- Notes: any comment that is considered necessary is written here. Symbol \ is used at the end of each line to indicate that the comment continues in the following one.

Figure 3.44 shows the contents of version.el for the MY_ELECTRIC_LIB library.

```txt
-- Define the version, date, author and comments associated to this library
#LIBRARY_INFO
#VERSION = "1.0"
#DATE = "2008/01/10"
#AUTHOR= "ABP"
#COMMENTS= "This library is version 1.0 \
It contains some samples of components \
to show how to build a library"
END #LIBRARY_INFO 
```

Contents of the version.el file.

USE serves to specify what version of the library to load:

USE library_name VERSION "larger_number.smaller_number"

Thus, for instance, the following would be used to load version 2.3 of the MY_lib library:

USE MY_lib VERSION "2.3"

![](images/aabc431f1e905cfc3a9acd54fdadfc2371eda27897f3280be30338327ac0b975.jpg)  
Figure 3.44

# Creation of a Mechanical Library

This section shows how a mechanical library is created on the basis of coordinate $\mathbf{x}$ . The relevant physical variables shall be position $(x)$ , velocity $(v)$ , acceleration $(a)$ , mass $(m)$ and force $(f)$ .

Unlike the above example, a reference system is considered to exist. Forces are considered positive in the increasing direction of coordinate $x$ .

# 3.3.1 Analysis of Components

- Spring: a device with two terminals where the force applied on its ends is proportional to the distance between them (Hooke's law.) If $x0$ and $x1$ are the

coordinates of the ends and $k$ is the spring constant (in $\mathrm{N / m}$ units), the forces at its ends are:

$$
F _ {0} = - k \cdot \left(x _ {0} - x _ {1}\right) \tag {3.20}
$$

$$
F _ {1} = - k \cdot \left(x _ {1} - x _ {0}\right)
$$

It can be seen that:

$$
F _ {0} + F _ {1} = 0 \tag {3.21}
$$

- Viscous friction: a device with two terminals. Its main characteristic is that the force from its ends is proportional to the difference in velocity between its ends. Its equations are as follows:

$$
F _ {0} = - b \cdot \left(x _ {0} ^ {\prime} - x _ {1} ^ {\prime}\right) \tag {3.22}
$$

$$
F _ {0} = - b \cdot \left(x _ {1} ^ {\prime} - x _ {0} ^ {\prime}\right)
$$

where:

- $x_0 \, \mathrm{y} \, x_1$ are the coordinates of the end of the viscous friction.   
$F_{0}$ and $F_{1}$ power $x_0$ and $x_{1}$   
$b$ is a proportionality constant that is expressed in $\mathrm{kg / s}$

As in the above case:

$$
F _ {0} + F _ {1} = 0 \tag {3.23}
$$

- Wall: it only has one end. Its position is always constant:

$$
x = x _ {0} \tag {3.24}
$$

where $x_0$ is the constant value where the wall is located.

- Constant force: additionally, it is an element with a single end (the application point). Its equation is as follows:

$$
F = F _ {0} \tag {3.25}
$$

Where $F_{0}$ is the constant value of the force, measured in newtons.

- Mass: it is an element which also has only one end. It must fulfill Newton's second law when it is modelled: the sum of all the forces applied is equal to the mass multiplied by the acceleration.

$$
\sum F = m \cdot x ^ {\prime \prime} \tag {3.26}
$$

where $\Sigma F$ represents all the forces that actuate on mass $m$ and $x''$ is the acceleration.

# 3.3.2 Implementation in EcosimPro

The following steps are taken to implement the mechanical library:

1. Create a library identified as MY_MECHANICALLIB.

2. Create the port file that contains the code for the component terminals (mech_port).   
3. Create the component file, and include the code of the components (spring, viscous friction, mass and force).

Within the port file, the mech_port component shall be coded with the following variables:

- $x$ to indicate the position with respect to the coordinate system.   
$f$ for force.

The modifier before each variable needs to be analysed: whenever several components are connected to each other, the coordinates must be the same, so the type of $x$ is EQUAL. Additionally, the sum of the forces on a node is zero, so $f$ is of SUM type. The coding for mech_port is shown in Figure 3.45.

```txt
/\* Declares the interface between the library elements   
\*/   
PORT mech_port /\* All components connected have same position \*/ EQUAL REAL x UNITS "m" "Position" /\* The sum of all forces are equal to zero \*/ SUM REAL f UNITS "N" "Force"   
END PORT 
```

Figure 3.45 Code for mech_port.

An abstract class shall be defined to derive the components of two terminals, spring and viscous friction. It shall be identified as TwoPorts and shall contain the following examples:

- Two mechanical ports: $p$ and $q$ .   
- One variable: $f$ to show the force in $p$ .   
- The equations that link the ports between them and with $f$ :

$$
p. f + q. f = 0 \tag {3.27}
$$

$$
f = p. f
$$

The coding for TwoPorts is included in a components file and is shown in Figure 3.46:

```c
ABSTRACT COMPONENT TwoPorts  
PORTS  
IN mech_port p  
IN mech_port q  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links component ports */  
p.f+q.f=0  
/* links force and port*/  
f=p.f  
END COMPONENT 
```

Figure 3.46 Code for TwoPorts.

The Relative component derived from TwoPorts is used to declare components with two ports and a distance between their ends. Its coding is shown in Figure 3.47:

Figure 3.47

Code for TwoPorts.

```txt
ABSTRACT COMPONENT Relative IS_A TwoPorts  
DECLS  
REAL dist UNITS "m" "distance between bornes"  
CONTINUOUS  
dist=p.x-q.x  
END COMPONENT 
```

The Spring component is derived from Relative. Only the constitutive equation needs to be added:

$$
f = - k \cdot d i s t \tag {3.28}
$$

Its coding is shown in Figure 3.48:

Figure 3.48

Code for Spring.

```txt
COMPONENT Spring IS_A Relative  
DATA  
/* parameters */  
REAL k=0.5 UNITS "N/m" "Spring Constant"  
CONTINUOUS  
/* equations*/  
f=-k*dist  
END COMPONENT 
```

As in the case of viscous friction (identified as Damper), only its equation is specified. Its code is shown in Figure 3.49:

$$
f = - b \cdot d i s t ^ {\prime} \tag {3.29}
$$

Figure 3.49

Code for the Damper component.

```txt
COMPONENT Damper IS_A Relative DATA /\* parameter \*/ REAL b=0.5 UNITS "N.s/m" "Damper Constant" CONTINUOUS /\* equation \*/ f=-b\*dist'   
END COMPONENT 
```

A single-port abstract class shall be implemented for wall and mass, and shall be identified as follows. The characteristics of OnePort are:

- One port of mech_port type, $p$ .   
- One variable, $f$ to indicate force.   
- One single equation, $f = p \cdot f$ .

Its coding is shown in Figure 3.50:

Wall is specified with the following characteristics:

- Drift of OnePort.

```c
ABSTRACT COMPONENT OnePort  
PORTS  
IN mech_port p  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links force and port */  
f=p.f  
END COMPONENT 
```

Figure 3.50 Code for OnePort.

- It has one parameter, $x_0$ is the fixed position of the wall in the reference system.   
- The constitutive equation is as follows $p.x = x_0$ .

Constant force, identified as $FC$ , has the following characteristics:

- Drift of OnePort   
- It has one parameter, $f_{0}$ is the constant force.   
The constitutive equation is as follows $f = f_{0}$

For Mass, its characteristics are as follows:

- Drift of OnePort   
- It has the following parameters: $m$ for mass, $x_0$ for the initial position, $\nu_0$ for the initial velocity.   
- The following variables are added: $x$ , $v$ and $a$ (for position, velocity and acceleration, respectively).   
- The input conditions are typed in:

$$
x = x _ {0} \tag {3.30}
$$

$$
x ^ {\prime} = v _ {0}
$$

The equations are as follows:

$$
x = p. x
$$

$$
\nu = p. x ^ {\prime} \tag {3.31}
$$

$$
a = p. x ^ {\prime \prime}
$$

$$
f = - m \cdot a
$$

The last equation has a minus sign because of the following: Newton's second law establishes that $\Sigma F = m\cdot a$ . This equation must be modified because all the ports are declared as IN. Therefore, whenever several components have been linked to each other, the resulting equation for force is as follows:

$$
C _ {1}. f + C _ {2}. f + \dots + C _ {n}. f = 0 \tag {3.32}
$$

If $C_1 \cdot f$ is a mass component it is clear by (3.31) that its force is equal to “ $-m.a$ ”. When they are replaced in (3.32) and the equation is solved:

$$
m \cdot a = C _ {2}. f + \dots + C _ {n}. f \tag {3.33}
$$

which is Newton's second law.

# Figure 3.51

Code for OnePort.

Figure 3.51 to Figure 3.54 show the code for OnePort, Wall, FC and Mass.   
```c
ABSTRACT COMPONENT OnePort  
PORTS  
IN mech_port p  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links force and port */  
f=p.f  
END COMPONENT 
```

# Figure 3.52

Code for Wall.

COMPONENT Wall IS_A OnePort DATA /\* parameter \*/ REAL $x0 = 0$ UNITS "m" "Wall position" CONTINUOUS /\* equation \*/ p.x=x0   
END COMPONENT

# Figure 3.53

Coding for $FC$ .

```txt
COMPONENT FC IS_A OnePort DATA /\* parameter \*/ REAL f0=0 UNITS "N" "Constant force" CONTINUOUS /\* equation \*/ f=f0 END COMPONENT 
```

# Figure 3.54

Code for Mass.

```txt
COMPONENT Mass IS_A OnePort  
DATA  
/* parameter */  
REAL m=1 UNITS "kg" "mass"  
REAL x0=0 UNITS "m" "initial position"  
REAL v0=0 UNITS "m/s" "initial speed"  
DECLS  
/* variables */  
REAL x UNITS "m" "position"  
REAL v UNITS "m/s" "speed"  
REAL a UNITS "m/s2" "acceleration"  
INIT  
/* initial conditions */  
p.x=x0  
p.x'=v0  
CONTINUOUS  
/* equations */  
x=p.x  
v=p.x'  
a=p.x'  
/* 2nd Newton's Law */  
f=-m*p.x' 
```

# 3.3.3 Design of Icons for the Mechanical Library

Some icons shall be designed for the library in the same way as in Section 3.2.1. The following figures show the icons selected for each component. The text has been selected with the following characteristics: Arial font, size 12 and bold lettering. Figure 3.55 and Figure 3.56 show some of the icons designed.

![](images/5c1a82b82f36510065a23f81abd927a8e32fb530ababd6e7f69231858ebd4da5.jpg)  
Figure 3.55

Icon for Spring,

Damper and Wall.

![](images/11d202447d056f6c3c86365b11bd8c69cfc29526b9b0d86e8d0a63c4eecbf512.jpg)  
Figure 3.56

Icon for $FC$ and Mass.

# 3.3.4 Simulation of a Simple Harmonic Motion

A simple harmonic motion (SHM) shall be simulated. Its equation is as follows:

$$
x = A \cdot \sin (w \cdot T I M E + f a s e) \tag {3.34}
$$

where:

$A$ is the amplitude of the motion.   
$w = \frac{2\cdot\pi}{T}$ where $T$ is the period of motion.   
- Phase is the initial angle.

This type of motion can be obtained by attaching one end of a spring to a wall (located in $x = 0$ ), and the other to a mass $m$ that is displaced with respect to the coordinate system origin. If the constant of the spring is $k$ , then $w = \sqrt{\frac{k}{m}}$ .

During the simulation it is assumed that $k = 1, m = 1, x_0 = 1, \nu_0 = 0$ so the following is obtained: $T = 2 \cdot \pi$ . The file shall be called "mas". Figure 3.57 shows the chart for coordinate $x$ of the mass.

![](images/e925a75a0e845937d399680d60d23eaeb627edba935fe0e51a413d02ce0a9265.jpg)  
Figure 3.57

Chart for SHM.

Coordinate $x$ of the mass shows a SHM. Its graphic representation is shown in Figure 3.58.

Coordinate $x$ of the Mass (SHM).

Figure 3.58   
![](images/ff61ecce89c310d9cd4591e9a1ac6d930805e0e0c4baa28abcd730621c910f6a.jpg)  
Physical system of section 3.3.5.

# 3.3.5 Simulation of Viscous Friction

This section presents a system formed by the following:

- A wall located in the coordinate system origin, $x_0 = 0$ .   
A spring, with constant $k = 1$ attached at one end to the wall and at the other to a mass.   
- A viscous friction, with $b = 0.25$ , attached at one end to the wall and at the other to a mass.   
- One mass with $m = 1$ , $x_0 = 0$ , $\nu_0 = 0$ .   
- A constant force applied to the mass with a value of $2N(f_0 = 2)$ .

Figure 3.59 shows the layout of the elements, and Figure 3.59 shows the chart for coordinate $x$ of the mass. It can be seen that it is a second order system that tends towards $x = \frac{f_0}{k}$ .

Figure 3.59

Figure 3.60   
![](images/62771436267e05ba0d83d97ba6d711d3ce9fe22ebe8ea2ad44d71c9700f853b4.jpg)  
Coordinate $x$ for the simulation.

![](images/b4844a843d8a0afa3e8a253592d216824483a2b0d64e8ff5031be1fee0159c8d.jpg)

# EcosimPro Libraries

# Chapter 4

# 4.1 Introduction

This chapter shows the work method to model and simulate systems of various types with some of the libraries supplied with EcosimPro. For this purpose, several examples of applications shall be provided. These will serve to explain their use and the overall handling of the tool to the reader. Specifically, the libraries under study in this chapter will be the control (CONTROL), mechanical (MECHANICAL), electrical (ELECTRICAL) and thermal (THERMAL) libraries.

The control library in EcosimPro allows linear, continuous and discrete control systems to be modelled, with open and closed loops, and with several approximations such as: transfer function, state space, etc. It also includes the type of controller most frequently used at industrial level (the PID controller and its variants) and incorporates elements that normally appear in the analysis and design of control systems (delays, dead zones, hysteresis, etc.).

The mechanical library of EcosimPro incorporates components to model systems with rotation and translation motions in one dimension, friction elements, springs, gearboxes, etc. It also includes sensors of various magnitudes of both types of motion, and it also allows models of mechanical systems to be included in control loops.

Apart from the typical elements that form a part of an electrical circuit (such as resistors, inductances, capacitors or various types of others sources). The electrical library also includes other very useful and common elements such as: transistors, diodes, thyristors, switches, operational amplifiers, transformers and even components that model electrical lines. Additionally, the library also incorporates sensors that allow the interaction with elements of the control library.

Finally, the thermal library incorporates several basic elements to model thermal systems so that they can be used as a starting point for the construction of other more complex elements by inheritance.

As before, the structure of this chapter has been set out as a tutorial. A detailed description of each of the steps performed has been included for the ease of the reader.

![](images/3304dfd64934eb7ec389591b2c980c2583e5075e9336d07e9169f8102e8f5b45.jpg)

# Initial Configuration of the Environment

Although not indispensable for the use of the EcosimPro libraries, it is good practice to arrange the workspace in such a way that only the libraries (both the EcosimPro libraries and the own ones) that are needed for a specific task are available.

Thus, a workspace shall be created to include all the libraries to be used in this chapter, plus an additional library of examples for each of the ones to be described. This new workspace shall be identified as EXAMPLES. The steps set out in Chapter 2 shall be followed for its creation.

The next step of the process is to select the libraries needed in the workspace. In this case, the latest versions of the EcosimPro control, electrical, mechanical and thermal libraries are relevant. To add these libraries, select File $\rightarrow$ Open $\rightarrow$ Library..., or press CTRL+L (Figure 4.1). This opens a dialogue box to browse through a directory tree and look for a .elb file, which contains the definition of a library. Figure 4.2 shows that version 2 of the math library incorporated in EcosimPro has been selected. Its definition file is located in Dir_EcosimPro\USER_LIBS\MATH. Because this library is used by others libraries it has to be added in the first place (for instance, the control library uses it).

Incorporation of a library to the workspace created.

![](images/313b5bb47b8ba1e6618906f6e1ad955f22f05c022116c8504cf2aa9458c887b6.jpg)  
Figure 4.1

![](images/3d390c7ed9f50307ae1ac1e5619e6bee40b83cca3cee6c554950626078a129d7.jpg)  
Figure 4.2

Selection of the math library.

Once the process has been completed, the rest of the necessary libraries can be incorporated by following the same procedure described. The paths for each of them are as follows:

Control library: Dir_EcosimPro\USER_LIBS\CONTROL.   
- Mechanical library: Dir_EcosimPro\USER_LIBS\MECHANICAL.   
- Electrical library: Dir_EcosimPro\USER_LIBS\ELECTRICAL.   
- Thermal library: Dir_EcosimPro\USER_LIBS\THERMAL.

Then create the libraries that shall serve to house the components based on the examples provided, for each of the EcosimPro libraries. For instance, for the control examples, the CONTROL_EXAMPLES library shall be created, the MECHANICAL EXAMPLES library shall be used for the mechanical elements and so on. The procedure for the creation of libraries has been described in detail in Chapter 3.

When all the libraries have been created, the appearance of the EcosimPro window should be as shown in the figure below:

![](images/079b9cb5d3627303a033a852996565a2a8cc20497b6797caa51b91708fbed0e7.jpg)  
Figure 4.3

EcosimPro environment with definitive configuration.

In the left panel of the window, it can be seen that the EcosimPro libraries have their own identification, together with a lock icon. This indicates that the libraries cannot be edited unless the correct password is inserted.

As set out before in Chapter 2, there are three views to work within the EcosimPro environment: Code View, Schematic View and Simulation View. All the examples presented in this chapter have been built in the same schematic view by graphically adding components from EcosimPro libraries by means of the symbols. To work in this schematic view, simply select it from the corresponding drop-down list, as shown in the figure below:

Selection of the schematic view.

![](images/9ae3a2d12bfed30ecf081f4ab45150510c4f82f0ba256cea8f734f9086f6dd82.jpg)  
Figure 4.4

Once in this view, select any of the EcosimPro libraries at the top left panel of the window to display the symbols corresponding to the library in the bottom left hand panel. For instance, if the CONTROL library is selected, the symbols shown in Figure 4.5 are displayed.

Components of the control library.

![](images/1f422df56910d896bd6802f0b5078947f8efff6b88cceef69f6b9855565791b0.jpg)  
Figure 4.5

The complete breakdown of components from each library that can be used is shown in their corresponding sections.

# 4.3

# Control Library

The following sections provide a description of the control library. Firstly, the interfaces (ports and connections) are shown, including a description of some of the main components and some typical examples of this environment.

# 4.3.1

# Ports and Components

The control library provides a series of listing types, as used in some components, as well as two ports (analog_signal and bool_signal) for analogue and Boolean signals (respectively), and a series of abstract components that are used as a basis for the hierarchy. For further reading, a detailed description of all the elements can be found in the reference manual of the library (Control Library Reference Manual).

The components that can be used directly by the user and are also detailed in the aforementioned manual, fall into the following categories:

- Input signals: components AnalogSource, Clock, RandomSource, SourceChirp, SourceExp, SourceExpSine, SourcebConstant, SourcebPulse, SourcebSampleTrigger, SourcebStep, etc.   
- Filtering: components ButterLow, CritDamping, etc.   
- Signal handling: components Addition, Subtraction, DemuxN, MuxN, Selector, Switch, LogicalSwitch, etc.   
- Controllers: components Cntrl_DigitalPID, Cntrl_P, Cntrl.PI, Cntrl_PID, Relay, etc.   
- Linear systems: components StateSpace, TF_1stOrder, TF_2ndOrder, TransferFunction, Integrator, Derivative, ZeroPole, dFilter, dIntegrator, dStateSpace, dTransferFunction, dZeroPole, etc.   
- Logical operations: components BooleanToReal, Gate_AND, Gate_NOT, Gate_OR, Gate_XOR, RealToBoolean, RelationalOperator, etc.   
- Mathematics operations: components Gain, Inverse, MathFunction, Maximum, Minimum, Product, etc.   
- System dynamics and discretisation: components DeadZone, Delay, Saturation, UnitDelay, VarDelay, ZeroOrderHold, FirstOrderHold, etc.

# 4.3.2

# Examples

Below is an explanation of the use of the library with a series of developed step by step examples of application. The functionality provided by EcosimPro shall be used.

# 4.3.2.1 Example 1

The simplest example is the modelling and simulation of an open loop system. Its diagram is presented in Figure 4.6:

![](images/1fb53dce84cac98ecef7cd690c581956d72f499e721644f1566f4a6904bb1694.jpg)

It is a linear $3^{\mathrm{rd}}$ order system expressed by its transfer function. As shown in Figure 4.6, its purpose is to simulate its response upon a step input, in this case, a unit step (its amplitude is one).

A new diagram needs to be created to build the model presented in the block diagram of Figure 4.6 with EcosimPro. The necessary components shall be added to the diagram and adequately connected. For this purpose, select $\text{File} \rightarrow \text{New} \rightarrow \text{Schematic} \ldots$ or click on New, as shown in Figure 4.7:

![](images/b417f1960487cbd80ded0bcb0de493abf79b78c98016e5037e8b01c8c6b03ffb.jpg)

![](images/31efd96e0c489cc2a5d69683b96fe8f7a7f9b491e7c4f35d832cfac9db20ab27.jpg)

The functionality of this button varies as a function of the view the user is employing. Thus, in the schematic view it serves to create a new schematic diagram (or object diagram), whereas whenever the code view is selected a new text file is created for the coding of a component by means of EL language, as set out in Chapter 1. Additionally, the creation of component libraries from scratch was described in Chapter 3. In any case, either graphically or with the code, the objective is to create a new component that should be identified and should be contained within a library. The dialogue box of Figure 4.8 then appears:

![](images/01083d9eb7c1221723c86bfe193dc9f8e1959eed050ceedd5209797b771dd281.jpg)

![](images/3d77c6a6540310c125e018ae17a99bd1f9f5f83912f242fb3dc6bc6b14f0927e.jpg)

It can be seen that the name selected for this component is Ex1, and it is included within the CONTROL_EXAMPLES library. Once the name of the

component to be created is typed in, press OK in the box shown in Figure 4.8. A new schematic diagram or object diagram window should be created to graphically create the new component (Figure 4.9):

![](images/9a33bcd8be0d05e1c13109ec6eafbc116c9c9652e69a211767545230170e0fe3.jpg)  
Figure 4.9

Creation of a new component in the schematic view.

It is only necessary to drag the required symbols of the library components to the new schematic diagram window to form the block diagram shown in Figure 4.6. In this case, the model of the plant is represented with a $3^{\mathrm{rd}}$ order transfer function. According to Table 4.1 (p. 127), the most adequate component for use is TransferFunction because it allows transfer functions of any order to be implemented. The symbol for this component is selected in the lower left-hand panel and dragged to the schematic diagram window:

![](images/d542c3f4b3821472ff694750aaff92831c3bcc267ebb1be3c9945204028891d9.jpg)  
Figure 4.10

Aggregation of and instance of the TransferFunction component to component Ex1.

Formally, this has served to add an instance of the TransferFunction component to the Ex1 component, hence the name TransferFunction1 in the schematic diagram window.

After this has been completed, an input for the plant needs to be included, as shown in the block diagram in Figure 4.6. In this case, a unit step input is used. The adequate

component is AnalogSource, which allows different input signals to be configured. By repeating the previous process of dragging and dropping, the end diagram will be as shown in Figure 4.11.

Aggregation of and instance of the AnalogSource component to component Ex1.

![](images/46afa1bdb780800acd1f6269314f7d7015a1e763dd3282eb9e87f11f60bdaff4.jpg)  
Figure 4.11

The parameters of the instances of components introduced need to be configured after this so that they represent the model to be simulated. Double click on instance AnalogSource1 to open the following dialogue box:

Dialogue box to configure instance AnalogSource1.

![](images/945ec7e829d95c66bf49f82512017d22a3b997ae923beb6c8c4e507c39269d4f.jpg)  
Figure 4.12

The name of the instance can be changed in the Name field. This is more convenient when the diagram is large and there are several instances of different components. In our example, it shall be identified as Input. The dialogue box is structured into construction parameters and data of the instance of the component. These have been defined by means of codes in EL language. It can be examined from the view of the same name by opening the corresponding .el file where the definition of the component is located. For instance, in the case of the AnalogSource component, its definition is found in the CTRL_CompSources.el file. The dialogue box shows the identification of the parameter or data, its type, its default value, its units (if any) and a description that is very useful to know about its meaning and influence. Among the parameters and data in this instance of AnalogSource, only the source data needs to be modified because the description indicates that it configures the wave form (Waveform) and its input should be stepped. This parameter is enumerative and it is defined in the library, so the dialogue box shows a drop-down list with all possible values. Source_STEP is selected, as shown in Figure 4.13.

It is interesting to note that whenever the value of any parameter or data is modified, its corresponding row in the dialogue box is shaded in yellow to differentiate it from the green that indicates that its default value has not been altered.

![](images/1d9d96e3adce3bfd3c1ac8cbbb138347296e0871f92ed715a9b04b2168ab8394.jpg)  
Figure 4.13

Selection of a stepped input.

Within this dialogue box, the $Amp$ value establishes the amplitude of the selected waveform (in this case, the amplitude of the step) and is set at 1, the required value, by default. Additionally, the Tstart value configures the instant when the input is applied. Its default value is zero, that is, it applies from the start of the simulation. This value shall not be modified either. The rest of the parameters of the dialogue box refer to other wave forms or to different ways of establishing the input. Once the configuration is complete, click on Ok.

Then, double-click on the TransferFunction1 instance to display the following dialogue box:

![](images/be67cab39a4a13bd7c76644bf55fca1374d1e3b07d219522a92c4af1effc1401.jpg)  
Figure 4.14

Dialogue box to configure instance TransferFunction1.

As in the above case, the identification of the instance is modified, similarly in this case Name is assigned to Plant. As regards construction parameters $n\_ num$ and $n\_ den$ , they configure the order of the S polynomials of the numerator and denominator of the transfer function. It is obvious that $n\_ num$ must be set to zero and $n\_ den$ to three. As regards data $p$ and $q$ , they are vectors (identified in EcosimPro as arrays) that contain the coefficients of the polynomials of the numerator and denominator of the transfer function. Thus, $p$ shall be set as $\{1\}$ and $q$ as $\{1, 3.2, 3.56, 5\}$ . The output_o information is left in its default value.

It is now necessary to connect the ports of the two instances. These are represented by means of circles (with orange fill in this case). The Draw connector tool of the drawing tool bar, on the right, is used to make the connection, as shown in Figure 4.15.

Draw connector tool.

Figure 4.15   
![](images/868cc5e128497e50c25a43b9a957e4ce937a47185835cd36d92b940b9d93598c.jpg)  
Location of a connection port.

Clicking on this button and dragging the mouse towards one of the ports in the drawing transforms it into an anchor to indicate that there is in fact a connection port at that point. Additionally, a balloon text indicates the identification of the port and, between brackets, its type and direction. For instance, if the cursor is moved to the only output port of the Input instance, the result is as shown in Figure 4.16:

Figure 4.16   
![](images/032934a52932063a635b0b0bc930616ecdaa7a8255f88fd3689f10ff8a39d588.jpg)  
Connection of the two relevant ports.

As demonstrated that the port is identified as $s\_out$ , its type is CONTROL.analog_signal (the type is analog_signal that is included in the CONTROL library) and its direction is OUT (output). Once a port has been located, click and drag the cursor of the mouse towards a different port where a connection is to be made. In the example under study, the output port of Input has to be connected to the input port of Plant, as shown in Figure 4.17:

![](images/d8128957983e1650b2c1250eeeaf8803be7dbbe9fa4683d3915f9e04a06e68b2.jpg)  
Figure 4.17

When the situation in Figure 4.17 is reached, click again to link the two ports definitively. The connection can also be made by pressing SHIFT and clicking on the first port and, then (without SHIFT) by clicking on the other port.

Once all the necessary instances are connected, the graphical information of the new component (in the schematic view) needs to be converted to EL code. Then it will be compiled again to verify the syntax and consistency of the model created, amongst other things. This is done by clicking on the Compile button of the main tool bar, as indicated in Chapter 2. When the compilation has finished, selecting the code view and then the Files tab of the lower left-hand panel shows that a new file called Ex1.el has been created for the new component. Double-clicking on this file will open it to examine its code that has been generated automatically by EcosimPro from the object diagram created previously. This code can be seen in Figure 4.18:

-- Generated automatically by - EcosimPro - 4.4 - 02/05/2008 14:05:27   
USE CONTROL   
COMPONENT Ex1   
TOPOLOGY   
CONTROL.TransformFunction( n_num $= 0$ n_den $= 3$ --Non default value. ) Plant( $\mathfrak{p} = \{\mathbb{1}\}$ -- Non default value. q $= \{1,3.2,3.56,5\}$ -- Non default value. output_o $= 0$ CONTROL.AnalogSource( n_out $= 1$ ) Input( source $=$ Source步步，--Non default value. Amp $= 1$ Tstart $= 0$ , Offset $= 0$ Phase $= 0$ Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ CONNECT Input.s_out TO Plant.s_in   
END COMPONENT

# Figure 4.18

Code of the component created.

Finally, a default partition and an experiment known as $\exp 1$ are created (see Chapter 2 for further details). The code of this experiment is shown in Figure 4.19.

```sql
EXPERIMENT exp1 ON Ex1.default  
DECLS  
INIT  
-- State variables  
BOUNDSS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

# Figure 4.19

Window of the experiment code.

The experiment is then compiled by clicking on the Compile button from the main tool bar and then running the Monitor tool by clicking on Simulate experiment in Monitor (see Chapter 2).

A (Plot_1) chart is then created to show the output of the system with the configured input (variable Plant.s_out.signal[1]). Finally, the model is simulated and the following output is generated:

Simulation of the model.

Figure 4.20   
![](images/a866d2605bc3aaf7be3a0d558470a63fd0e632939e9aacea4cd5e0e26f9bfba7.jpg)  
Final result of the simulation.

To compare the output of the plant with its input in the same chart it is only necessary to edit the properties of Plot_1 to add a new variable (Input.s_out.signal[1]).

Click on the Reset button in the tool bar to reset the experiment, and then on Clean all to delete all chart windows that have been created.

Integrate again to obtain the result shown in Figure 4.21:

![](images/10514053bab9dfebd84737e67f6165dce122b14be04577f34d7b9a945c46d6f0.jpg)  
Figure 4.21

# 4.3.2.2 Example 2

This example shows the behaviour of a plant with open loop and also controlled in closed loop by a $PI$ controller, with a unit step input, hence to compare the responses obtained in each. The system in question is modelled with a second order transfer function where the damping coefficient and the natural frequency have been identified.

The block diagram of the system in open loop is shown in the following figure:

Figure 4.22   
![](images/6d8cb155df0bfdce7e716fae668f3560bafa35a8bfd9d1166f53d4201f158bb1.jpg)  
Block diagram of example 2 in open loop.

The damping coefficient in this system is $\xi = 0.25$ , its natural frequency is $\omega_{n} = 2$ Hz and its gain is 0.25. A new component shall be created within the CONTROL EXAMPLES library to simulate the behaviour of this system in open loop.

For this purpose, a new object diagram shall be created and identified as Ex2. The instances of components that are added to this diagram are shown in Figure 4.23:

Figure 4.23   
![](images/4d527291ad5a0bb6cd1345c0987b7350345c4df4e9b1c4c0c4c5c74b98c3d7f9.jpg)  
Instances used for example 2.

As shown in the previous figure, an instance of component TF_2ndOrder has been used for the plant (for further details, check the Control Library Reference Manual). This allows a second order transfer function to be implemented, specifying its gain, damping coefficient and natural frequency. As set out above, the user can double click on each of the blocks to access the configuration in the attribute editor. The following tables indicate the parameters or data that have been modified for each instance and the established values.

Table 4.1 Modified attributes of the Input instance of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL.
SourceOption</td><td>SourceSTEP</td></tr></table>

Table 4.2 Modified attributes of the Plant instance of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>frec[n]</td><td>ARRAY REAL</td><td>{2}</td></tr><tr><td>damp[n]</td><td>ARRAY REAL</td><td>{0.25}</td></tr><tr><td>gain[n]</td><td>ARRAY REAL</td><td>{0.25}</td></tr></table>

Following the process, connect the output port of Input to the input port of Plant with the Draw connector tool, as in example 1.

The diagram is then compiled with the Compile button (or by pressing F7) and a default partition is created in the same way as previously. Finally, a new experiment is created (identified as $exp1$ for this partition). The code of this experiment is shown in Figure 4.24.

# Figure 4.24

Code of the experiment for example 2 in open loop.

```sql
EXPERIMENT exp1 ON Ex2.default  
DECLS  
INIT  
-- State variables  
Plant.s_out.signal[1] = 0  
BOUNDNS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

Then, click on Simulate in Monitor so as to compile the experiment and simulate it in the Monitor. Once this application has been launched, a new chart is configured to represent variables Input.s_out.signal[1] and Plant.s_out.signal[1] simultaneously.

Finally, click on Play to obtain what is shown in Figure 4.25:

Simulation of example 2 in open loop.

![](images/f2ddf47437a096681425d3131b0bbcf710f988d74787c734a5c7d26675cd4a5b.jpg)  
Figure 4.25

It can be clearly seen that the output of the plant does not reach the setpoint. This is logical considering that the system does not have unit gain. The next step should be to create the following closed loop with a $PI$ controller, with indications of its specific constants:

Block diagram of example 2 in closed loop with PI controller.

![](images/c5e332981fbe66608b9bd69f55d6855a47b33278a663dc0603eb5115ed136d35.jpg)  
Figure 4.26

For this purpose, a component identified as $Ex2\_cl$ should be created. Its schematic object diagram is presented in the following figure:

![](images/db54c02cc5f238021f4b7bcd9749d3583c9ac2faa040042e82691df8cad286de.jpg)  
Figure 4.27 Object diagram of example 2 in closed loop.

It can be seen that the $PI$ controller has been implemented with an instance of the Cntrl.PI component of the control library (for further details, check the reference manual of the library). The parameters and data modified in the attribute editor for this instance are shown in the following table (they have been defined above for the Input and Plant blocks):

Table 4.3 Modified attributes of the Controller instance of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>k[n]</td><td>ARRAY_REAL</td><td>{10}</td></tr><tr><td>u_min[n]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>u_max[n]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>Ti[n]</td><td>ARRAY_REAL</td><td>{10}</td></tr></table>

From the above table it can be seen that proportional constant $k$ has been set at value 10, as has integral time $Ti$ . Additionally, the upper and lower limits for the control signal, $u_{-min}$ and $u_{-max}$ , have also been modified so that it does not become saturated (initially, the range is set between 0 and 1).

After a default partition is generated, an experiment is created and the Monitor tool is run to launch the simulations. A chart window is then created to represent variables $Input.s\_out.\text{signal}[1]$ and $Plant.s\_out.\text{signal}[1]$ .

Then, click on the Play button to obtain the following:

![](images/a6ddb8d82c306fb934093a84986cb599e25af5315454aa5ec70fa882baa42b75.jpg)  
Figure 4.28   
Result of the simulation of example 2 in closed loop with $Kp = 10$ and $Ti = 10$ .

The previous figure shows, firstly, that the plant output does not seem to reach the setpoint, and also that the response from the system shows a great oscillation in the transient. The first of these issues is only caused by the short simulation time that has been scheduled for the experiment, which does not allow the steady state to be reached. The increase in this time can be obtained by continuing the integration of the model after the final instant of the previous one. To do this, press New integration and type in a new Stop time of 80. The result obtained is shown in the following figure:

Result of the simulation of example 2 in closed loop with $Kp = 10$ and $Ti = 10$ after the new integration.

Figure 4.29   
![](images/9ce6ee492cf305c435986248bc69a012b69db17cffa2aa89261a0b7a441807a4.jpg)  
Modification of the final simulation time.

It can be clearly seen that there are no errors in steady state, as expected with a PI control applied to the example plant. Since in the future it will be necessary to reset the experiment (initiate it at the start) and this means that the final time of the simulation is considered to be what is programmed in the experiment (15), this code can be modified and STOP can be set at 80 so as not to have to perform several integrations. For this purpose, it is possible to double click on the experiment of the partition created for the component and to introduce the new value for TSTOP (Figure 4.30) while it is in the simulation view in the EcosimPro window.

![](images/8e470b3171c368f546896a3dd8d297db943745d78a86671f55834d72877573b0.jpg)  
Figure 4.30

Then press the Compile button and return to the Monitor when the process ends. Once inside, select the File $\rightarrow$ Reload model menu (Figure 4.31). A dialogue box will appear to ask whether the configuration of the graphics and the variables to be inspected on the display is to be maintained for this experiment. Click on yes.

![](images/3e0f2458709fff608d14306d9ef763d4adc56dd5bd324a67dd7c5737dddbc5f8.jpg)  
Figure 4.31 Reloading the experiment on the display.

After this, the experiment will be reloaded and the chart window that had been created will appear again. It can be checked that whenever the Play button is clicked, the simulation now reaches 80 units of time.

As regards the second issue set out above, the constant values of the controller can be modified so that the response in the transient is smoother and does not have as many oscillations. This modification can be caused by a strict design process or simply by means of manual changes which try to obtain a more adequate response for the specifications by trial and error. In fact, the display allows this task to be performed easily, allowing a comparison between different responses of the monitored system.

The right-hand panel of the display is identified as Watch Variables where the simulation time can be viewed. Variables of the model can be added in this area for both viewing or editing. In order to add variables to this panel, right click and select Edit Watch in the menu (see details in Chapter 2). In this example, the constants of the controller have been selected (Controller.Ti[1] and Controller.k[1]) and the new values established for them are 100 and 10, respectively.

Clicking on the Play button provides the result shown in Figure 4.32.

It can be seen that the response not only maintains the oscillation, but also that the settling time is even greater than in the previous case. From the point of view of the tool, it is important to note that the two charts are kept in the same window. This is desirable in many instances when the responses or outputs of different cases must be compared. If the contents of all the chart displays that have been created need to be deleted, the Clean all button set out above can be used.

Depending on the specifications, none of the results may be satisfactory. Some other modifications may be done, such as $Kp = 1$ and $Ti = 10$ . Following the above steps, the comparative results of the three cases are shown in Figure 4.33.

Figure 4.32

Modification of the value of $T_{i}$

Figure 4.33   
![](images/e03c5067b94bbf006bb5eff76e18ad78ac0652d8622bc18c591be9f346d3e81c.jpg)  
Comparison of the three cases simulated for example 2 in closed loop.

![](images/253d7c0d81f082a6e4bee3aabee1079c3b772c195134d8dca2b99a7cb72b9bd7.jpg)  
Block diagram of example 2 in closed loop with PI controller and disturbance.

Comparatively, the third case has a greater setting time, but its oscillation amplitude is much lower. With this final design, a disturbance can be introduced in the control signal so that the rejection of disturbances by the designed control loop can be evaluated. The block diagram in Figure 4.26 is modified as follows to create component Ex2_cl_pert,

![](images/4f809f0659513cf5a58f026fba38b21330a570d784a83c90ac4dc46952cd635f.jpg)  
Figure 4.34

The disturbance shall be modelled as a pulse with an amplitude of 1 and a duration of one time unit, at an instant when the system is already in steady state (after 300 time units).

The object diagram of EcosimPro set out in Figure 4.27 is modified until it is as shown in Figure 4.35:

![](images/6ebb3cc1cab6ac75290eaf3fbe64a1d4b53b68e0592399ac101b7d9cea4ce23f.jpg)  
Figure 4.35

Object diagram of example 2 in closed loop with PI controller and disturbance.

The configuration of parameters and data of the Input, Controller and Plant instances have been shown in Table 4.1, Table 4.2 and Table 4.3 respectively. As regards the disturbance, it has been configured as follows:

Table 4.4 Modified attributes of instance Perturb of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Tstart</td><td>REAL</td><td>300</td></tr><tr><td>Period</td><td>REAL</td><td>5000</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>1</td></tr></table>

It can be seen that the period of the signal, Period, has been set at 5000 because the aim is to have a single pulse during the simulation. The rest of the modified parameters are fairly self-explanatory, and more so with the explanation provided in the dialogue box.

Once the component has been compiled and the default partition has been created, a new experiment is created where the simulation time (TSTOP) is modified to 400 so that all the transients and steady states can be viewed.

Monitor is then executed and the experiment is loaded. Two display windows are generated: one to examine the behaviour of the system with closed loop (representation of the Plant.s_out.signal[1] and Input.s_out.signal[1] variables) and another to check the evolution of the disturbance (Perturb.s_out.signal[1]).

Once the simulation has been run, the result on the display is as shown in the following figure:

Result of the simulation of example 2 with disturbance.

![](images/d9f54275c6736a615d2cba921e9f2079a5ab37b2d3cdddfab16181ecf004a716.jpg)  
Figure 4.36

# 4.3.2.3 Example 3

This example presents a comparison of the response provided by a linear higher order system, as expressed in status variables, with the response of a lower order approximate system. This will present the modelling of linear systems in state space with EcosimPro.

The higher order system is represented by the following model in state space:

$$
A = \left[ \begin{array}{c c c} - 5. 4 & - 8. 0 4 7 1 & - 2. 5 4 1 3 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{array} \right] \quad B = \left[ \begin{array}{l} 1 \\ 0 \\ 0 \end{array} \right] \quad C = [ 0 \quad 0. 0 5 \quad 0. 1 ] \quad D = 0 \tag {4.1}
$$

It can be seen that it is a third order system. It can be proven that this system is approximately equivalent (from the point of view of having similar dynamics) to $F = \frac{0.04}{2.326s + 1}$ , which is of first order.

Below is a simultaneous simulation of both models with EcosimPro so that their responses can be compared. For this purpose, a component that covers a model in state space and another in transfer function shall be created (both SISO, that is, with a single input and a single output). Instances of both of them shall be used in another component that compares the responses of both simultaneously. They all shall be created in the CONTROL_EXAMPLES library.

For the component that models a SISO system in space state (identified as StateSpace_System) an instance of the StateSpace component of the CONTROL library shall be used. The code for this component is shown in Figure 4.37.

In this figure, it can be seen that two ports of analog_signal (s_in and s_out) type have been introduced. The order of the system has been defined as a parameter $(n1)$ and the four matrixes of the model in space state $(A1, B1, C1$ and $D1)$ and the input conditions $(x0)$ have been defined as data. Thus, the number of inputs and outputs of the

-- Linear SISO state space system   
COMPONENT State_Space_System (INTEGER n1) -- n1 is the system order   
PORTS IN CONTROL.analog_signal s_in OUT CONTROL.analog_signal s_out   
DATA REAL A1[n1,n1] -- Matrix A REAL B1[n1,1] -- Matrix B REAL C1[1,n1] -- Matrix B REAL D1[1,1] -- Matrix D REAL x0[n1] = 0 -- Initial conditions   
TOPOLOGY CONTROL.StateSpace(n_in = 1,n_out = 1,n = n1) State_Space(A = A1,B = B1,C = C1,D = D1,x_o = x0) CONTINUOUS s_in.signal[1] $=$ State_Space.s_in.signal[1] s_out.signal[1] $=$ State_Space.s_out.signal[1]   
END COMPONENT

Figure 4.37

Code of the component that models a SISO system in space state.

system cannot be modified in this component (unlike with the original StateSpace component, where this is possible). The TOPOLOGY section has an instance of a StateSpace component with the identification State_Space. This component simply receives the information indicated above. Finally, the signal[1] variable of the component ports is assigned the values of the same variable of the ports of the encapsulated instance in the CONTINUOUS section. For further details on the creation of textual components, see Chapter 2.

For the component that encapsulates the modelled SISO system by means of the transfer function (identified as Transfer_Function_System) an instance of the TF1stOrder known as Transfer_Function shall be used. The code of this new component is shown in Figure 4.38.

COMPONENT Transfer_Function_System   
PORTS IN CONTROL.analog_signal s_in OUT CONTROL.analog_signal s_out   
DATA REAL t_gain[1] REAL time_constant[1] REAL output0[1]   
TOPOLOGY CONTROL.TF_1stOrder(n = 1) Transfer_Function(gain $=$ t_gain,tau $=$ time_constant,output_o $=$ output0)   
CONTINUOUS -- Se igualan los valeurs del componente a los del espacio de   
estados s_in(signal[1] $=$ Transfer_Function.s_in.signal[1] s_out.signal[1] $=$ Transfer_Function.s_out.signal[1]   
END COMPONENT

Figure 4.38

Code of the component that models a SISO system in transfer function.

Below is a compilation of both components. If there are no mistakes, it can be seen that they have both been incorporated into the CONTROL_EXAMPLES library. Then, in order to use both components in an object schematic diagram, it is necessary to create a symbol for each of them. A detailed description of this task is set out in Chapter 3. The symbols created for both components are shown in the following figures:

Figure 4.39

Symbol for the State_Space_System component.

s_in State Space s_out

Figure 4.40

Symbol for the Transfer_Function System component.

Transfer Function s_out

The only point remaining is the creation of the component that allows the responses of the two systems indicated at the start of the example to be compared. This component shall be identified as Ex3 and shall be implemented in the schematic view of EcosimPro. This model, created from instances of the components generated previously, is shown in Figure 4.41.

Object diagram of the Ex3 component.

![](images/25602073534973c4655e4a7443bee21b6814273c92bc0214ddc3a16881ff4bae.jpg)  
Figure 4.41

The configuration of modified data and parameters for each of the instances introduced is shown in the following tables:

Table 4.6 and Table 4.7 show that it has not been possible to introduce the number of inputs and outputs for each system because both components have already been defined as SISO.

Table 4.5 Modified attributes of the instance Input of example 3.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Step</td></tr></table>

Table 4.6 Modified attributes of the System1 instance of example 3.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>n1</td><td>INTEGER</td><td>3</td></tr><tr><td>A1[n1,n1]</td><td>ARRAY REAL</td><td>{[-5.4, -8.0471, -2.5413], {1, 0, 0}, {0, 1, 0}}</td></tr><tr><td>B1[n1,n1]</td><td>ARRAY REAL</td><td>{1}, {0}, {0}</td></tr><tr><td>C1[n1,n1]</td><td>ARRAY REAL</td><td>{0, 0.05, 0.1}</td></tr><tr><td>D1[n1,n1]</td><td>ARRAY REAL</td><td>{0}</td></tr><tr><td>x0[n1]</td><td>ARRAY REAL</td><td>{0, 0, 0}</td></tr></table>

Table 4.7 Modified attributes of the System2 instance of example 3.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>t_gain[1]</td><td>ARRAY REAL</td><td>{0.04}</td></tr><tr><td>time_constant[1]</td><td>ARRAY REAL</td><td>{2.326}</td></tr><tr><td>output0[1]</td><td>ARRAY REAL</td><td>{0}</td></tr></table>

Once a default partition and an experiment have been created following the standard steps, Monitor is executed for its simulation. A chart window is then created to show variables System1.s_out.signal[1] and System2.s_out.signal[1]. Once the simulation has been run, the result obtained is as shown in Figure 4.42.

This figure clearly shows that both systems can be considered almost equivalent as regards the response they provide.

Figure 4.42   
![](images/22ed2964c054345374cd5ccfb0f0cae5ccd0103a50199300d524e3f3ca217b8d.jpg)  
Result of the simulation of example 3.

# 4.3.2.4 Example 4

This example shows how any linear model can be implemented with its transfer function, expressed as zeros and poles. The system to be simulated shall be a closed loop controlled by a lead network. It shall be designed in the frequency domain for a specific plant so that a series of specifications are met.

$$
G (s) = \frac {s + 2}{s ^ {2} + 1 0 s + 2 9} = \frac {s + 2}{(s = 0 , 1) (s + 5 - j 2) (s + 5 + j 2)}
$$

The system to be controlled has been modelled with the transfer function and the result in the closed loop specifications is that the steady state position error is lower than $1\%$ and the phase margin is $60^{\circ}$ . The final result of the design with a lead network is a transfer function for this network equal to

$$
C (s) = 1 3 3 9. 1 3 \frac {s + 2 2 . 0 6}{s + 2 0 5 . 7 9}
$$

The block diagram to be simulated is as shown in Figure 4.43.

![](images/6895ca81d8d761284bce086459e9061c4b710282604d893bcd65439c0af714f4.jpg)

The object diagram built in EcosimPro, identified as Ex4, is shown in the following figure:

![](images/c27fc53c9568adfccbb2c738b37cd342c4b0fb37dcfad3d48b03e2fc06616246.jpg)

The only new item with respect to previous examples is Plant, which has been modelled with an instance of component ZeroPole. The modified data and parameters of each of the blocks are presented in Table 4.8 to Table 4.11.

Table 4.8 Modified attributes of the Input instance of example 4.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Step</td></tr></table>

Table 4.9 Modified attributes of the Gain instance of example 4.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>k[n]</td><td>ARRAY_REAL</td><td>{1339.13}</td></tr></table>

Table 4.10 Modified attributes of the Controller instance of example 4.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>n_num</td><td>INTEGER</td><td>1</td></tr><tr><td>p[n_num+1]</td><td>ARRAYREAL</td><td>{1,22.06}</td></tr><tr><td>q[n_num+1]</td><td>ARRAYREAL</td><td>{1,205.79}</td></tr></table>

Table 4.11 Modified attributes of the Plant instance of example 4.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>n_poles</td><td>INTEGER</td><td>3</td></tr><tr><td>zeros[nzeros+2]</td><td>ARRAYREAL</td><td>{[-2,0]}</td></tr><tr><td>poles[npoles+2]</td><td>ARRAYREAL</td><td>{[-0.1,0],[-5,2],[-5,-2]}</td></tr><tr><td>x_o[npoles]</td><td>ARRAYREAL</td><td>{0,0,0}</td></tr></table>

As in the previous cases, the component is compiled and a default partition and experiment are created below. The compiled experiment is then loaded onto Monitor. The only graphical window to be used shall represent variables Plant.s_out.signal[1] and Input.s_out.signal[1]. The result of the simulation is as follows:

The code generated for this model can be used as a basis for other codes that implement a certain discrete behaviour such as, for instance, the obtention of the sum of the instantaneous errors for each time unit. To do this, open the code file generated for the previous object diagram in the corresponding view. Only two small portions of code need to be added (these are indicated in the following figure with black boxes). The new component is then saved as Ex4_1.

Figure 4.45   
![](images/bcc82f81d706471a1396067da5a5e64045efcaef3d95a029372e544b30ae3447.jpg)  
Result of the simulation for example 4.

<!-- PAGE 270 | /home/lpelaez/docs_to_transform/libroEcosim/split_EcosimPro_Fco_Vazquez_english/md_output/page-151-270/vlm/page-151-270.md -->

Figure 4.46   
```txt
Complete code of component Ex4_1. 
```

USE CONTROL   
COMPONENT Ex4_1   
DECLS REAL Error_sum $= 0$ INTEGER i $= 1$ TOPOLOGY   
CONTROL.ZeroPole( nzeros $= 1$ npoles $= 3$ --Non default value. )Plant( $\mathrm{K} = 1$ zeros $= \{\{-2,0\}\}$ --Non default value. poles $= \{\{-0.1,0\} ,\{-5,2\} ,\{-5, - 2\} \}$ --Non default value. option $=$ InitialStates, y_o $= 0$ x_o $= \{0,0,0\}$ --Non default value.   
)   
CONTROL.AnalogSource( n_out $= 1$ )Input( source $=$ Source步步，--Non default value. Amp $= 1$ Tstart $= 0$ Offset $= 0$ Phase $= 0$ Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ CONTROL.TransformFunction( n_num $= 1$ --Non default value. n_den $= 1$ Controller( p $= \{1,22.06\}$ --Non default value. q $= \{1,205.79\}$ --Non default value. output_o $= 0$ CONTROL.Subtraction( n $= 1$ Sum   
CONTROL.Gain( n $= 1$ ) Gain( k $= \{1339.13\}$ --Non default value.   
) CONNECT Input.s_out TO Sum.s_in_1   
CONNECT Sum.s_out TO Gain.s_in   
CONNECT Gain.s_out TO Controller.s_in   
CONNECT Controller.s_out TO Plant.s_in   
CONNECT Plant.s_out TO Sum.s_in_2

END COMPONENT  
DISCRETE WHEN TIME $>$ i THEN Error_sum $\equiv$ Error_sum + Sum.s_out.signal[1] i = i + 1 END WHEN

The first part of the code only declares two variables: one shall store the sum of the instantaneous errors considered and the other shall store the sampling instant. The second section indicated has an event for each time unit (see Chapter 2 for further details)

and variable Error_sum accumulates all the errors that are obtained in those instants (which correspond to variable Sum.s_out.signal[1]).

Applying the known steps, if this component is simulated in Monitor and a graphical window is used (for the representation of variable Error_sum) the following result is obtained:

Figure 4.48   
![](images/c806bc7a8cb5fd0bd48d521bdef6cb1e4c699bdd6e215b578dd25aa86236955d.jpg)  
Result of the simulation of component Ex4_1.

Figure 4.47

It can be seen that the accumulated sum of the error increases steadily because, as shown in Figure 4.59, the error remains constant in the steady state.

The previous code (Figure 4.46) can be redone with the same result so as to provide an example of the classes created in EL. Thus, a new component would be created $(Ex4\_2)$ :

USE CONTROL   
```txt
CLASS Example
DECLS
PRIVATE REAL sum
PRIVATE INTEGER i
METHODS
METHOD NO_TYPE Initialize()
BODY
sum = 0
i = 1
END METHOD
METHOD NO_TYPE Add_Value (REAL Value)
BODY
sum = sum + Value
i = i + 1
END METHOD
METHOD INTEGER Get_i()
BODY
RETURN i
END METHOD
METHOD REAL Get_Sum()
BODY
RETURN sum
END METHOD 
```

Code of the component Ex4_2 (part 1).

Figure 4.49   
```txt
Code of the component Ex4_2 (part 2). 
```

COMPONENT Ex4_2  
```txt
DECLS REAL sum OBJECTS Example ex 
```

TOPOLOGY   
CONTROL.ZeroPole( nzeros $= 1$ npoles $= 3$ --Non default value. )Plant( $\mathrm{K} = 1$ zeros $= \{\{-2,0\}\}$ --Non default value. poles $= \{\{-0.1,0\} ,\{-5,2\} ,\{-5, - 2\} \}$ -- Non default value. option $=$ InitialStates, y_o $= 0$ x_o $= \{0,0,0\}$ --Non default value.   
)   
CONTROL.AnalogSource( n_out $= 1$ )Input( source $=$ Source_Step，--Non default value. Amp $= 1$ Tstart $= 0$ ， Offset $= 0$ ， Phase $= 0$ ， Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ CONTROL.TransformFunction( n_num $= 1$ ，--Non default value. n_den $= 1$ )Controller( p $= \{1,22.06\}$ ，--Non default value. q $= \{1,205.79\}$ ，--Non default value. output_o $= 0$ ）   
CONTROL.Subtraction( n $= 1$ ) Sum   
CONTROL.Gain( n $= 1$ ) Gain( k $= \{1339.13\}$ --Non default value.   
)   
CONNECT Input.s_out TO Sum.s_in_1   
CONNECT Sum.s_out TO Gain.s_in   
CONNECT Gain.s_out TO Controller.s_in   
CONNECT Controller.s_out TO Plant.s_in   
CONNECT Plant.s_out TO Sum.s_in_2   
INIT ex.Initialize()

DISCRETE   
WHEN TIME $>$ ex.Get_i() THEN ex.Add_Value(Sum.s_out.signal[1]) END WHEN CONTINUOUS sum $=$ ex.Get_Sum() END COMPONENT

A square has been used in Figure 4.48 and Figure 4.49 to highlight the relevant areas of code. The first one shows the code of the class introduced (known as Example). It can be seen that two private variables, sum and $i$ , of REAL and INTEGER type, respectively have been declared, as well as four methods to initialise (Initialize), update (Add_Value) and recover (Get_i and Get_Sum) the values of these variables (for further details, check the EL Language Manual).

The OBJECTS section of the component provides an instance of an object of the Example class (known as ex) and, in section INIT there is an address to its method (Initialize) to establish the initial conditions of its variables. The code of the DISCRETE section is fairly self-explanatory, whereas the code of the CONTINUOUS section has been introduced to have the sum of the error available at a later stage of the simulation.

If this component is compiled and a partition and an experiment are created by default, the result is as shown in Figure 4.47 (except that the variable to be graphically represented is sum).

# 4.3.2.5 Example 5

In this example, an on/off control for a specific plant shall be implemented with the EcosimPro environment. The plant to be controlled has been modelled with the transfer function $G(s) = \frac{2}{4s + 1}$ , whereas the controller shall be implemented with a relay. The object diagram, identified as Ex5, is presented in Figure 4.50, following the same steps as in all the previous examples.

![](images/039c0d1c98a345ec273743f465fe2bc32dc96e4747a235a8a3bea517d96cfc8d.jpg)  
Figure 4.50 Sketch of the on/off control diagram.

The only new block that has been introduced is an instance of the Relay component, which has been identified as Controller. The configuration of modified data and parameters of this instance is as follows:

Table 4.12 Modified attributes of the Controller instance of example 5.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>e_off[n]</td><td>ARRAYREAL</td><td>{-0.25}</td></tr><tr><td>e_on[n]</td><td>ARRAYREAL</td><td>{0.25}</td></tr><tr><td>u_on[n]</td><td>ARRAYREAL</td><td>{5}</td></tr></table>

In the previous figure it can be seen that the differential gap is $\pm 0.25$ , defined by means of $e_{-}$ off and $e_{-}$ on. Additionally, the value of the controller output can also be defined, both when it is ON and when it is OFF.

Additionally, the configuration of the Plant instance of TransferFunction is shown in Table 4.13.

Table 4.13 Modified attributes of the Controller instance of example 5.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>p[n_num+1]</td><td>ARRAYREAL</td><td>{2}</td></tr><tr><td>q[n_den+1]</td><td>ARRAYREAL</td><td>{4,1}</td></tr></table>

After the new component is compiled and a new default partition has been generated, an experiment is created and the code is not modified.

A new graphical window is created in Monitor. This window only displays the output of the system (Plant.s_out.signal[1]) and the setpoint (Input.s_out.signal[1]).

The result after the simulation is run, is as shown in Figure 4.51.

Result of the simulation of example 5.

![](images/2d946a591e276e9f7885aa58f365ddaaa4d83be5f097cadc0cdaf012b1182542.jpg)  
Figure 4.51

# 4.3.2.6 Example 6

In this last example of the control library, a closed loop shall be modelled with a digital or discrete PID as controller. The plant to be controlled has been modelled with the transfer function $G(s) = \frac{1}{s(s + 1)}$ , using a sampling time of one time unit. The design of said PID (completed previously) has resulted in the following constants: $Kp = 1.1$ , $T_i = 5.5$ y $T_d = 0.1818$ .

The object diagram of the new component to be created, identified as $Ex6$ , is shown in Figure 4.52.

Figure 4.52   
![](images/7eac7115c0ebe51b1d51dd51ca73db83736f7fad4e4cd2cfb9dc8f4f100edc47.jpg)  
Diagram of the component created for example 6.

The new component introduced with respect to previous examples is Cntrl_DigitalPID. Its only created instance is identified as Controller. Its configuration of parameters and data and the configuration of the Plant instance (which is of TransferFunction type) are shown in Table 4.14 and Table 4.15.

Table 4.14 Modified attributes of the Controller instance of example 6.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>period[1]</td><td>ARRAY_REAL</td><td>{1}</td></tr><tr><td>min_input[1]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>max_input[1]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>min_output[1]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>max_output[1]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>prop_gain[1]</td><td>ARRAY_REAL</td><td>{1.1}</td></tr><tr><td>reset_time[1]</td><td>ARRAY_REAL</td><td>{5.5}</td></tr><tr><td>rate_time[1]</td><td>ARRAY_REAL</td><td>{0.1818}</td></tr></table>

Table 4.15 Modified attributes of the Plant instance of example 6.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>n_den</td><td>INTEGER</td><td>2</td></tr><tr><td>q[n_den+1]</td><td>ARRAY_REAL</td><td>{1,1,0}</td></tr></table>

As in the previous cases, the new component created is compiled and a new default partition is created. Additionally, a new experiment is created where only the simulation time is changed (set at 35 s).

Once the experiment has been compiled and run in Monitor, two graphical windows shall be created: one to compare the output of the system with its reference (variables Plant.s_out.signal[1] and Input.s_out.signal[1], respectively) and another one to show the control signal (variable Controllers.s_out.signal[1]).

The results of the simulation are shown in Figure 4.53.

Result of the simulation of the model created in example 6.

![](images/1a5396d6f7986549e28c5a46865628893a3b2a58fd01e80b9c5bfe4b8cdc5b14.jpg)  
Figure 4.53

![](images/fa601a4b2d40e74ec1f60d9c4b40b726421eaea75f560637c6e03c77c8f21543.jpg)

4.4

# Mechanical Library

The following sections provide a description of the mechanical library. Firstly, the interfaces (ports and connections) are shown, including a description of some of the main components and some typical examples of this environment.

# 4.4.1

# Ports and Components

The mechanical library allows this type of systems to be simulated, both with translation and rotation motions. Additionally, elements that allow their integration into a control loop can also be introduced. It provides an enumerative type (FrictionState, which defines the type of friction in the components where it is taken into account), two ports (mech_rot and mech_trans, that exchange information on the two types of motions set out above) and a series of abstract components that serve as a basis for the rest of the components that can be applied by the user. They can fall within the following categories (for further details, check the Mechanical Library Referente Manual):

- Sensors: components $R\_ \text{AbsoluteSensorAcceleration}$ , $R\_ \text{AbsoluteSensorAngle}$ , $R\_ \text{AbsoluteSensorTorque}$ , $R\_ \text{AbsoluteSensorVelocity}$ , $R\_ \text{RelativeSensorAcceleration}$ , $R\_ \text{RelativeSensorAngle}$ , $R\_ \text{RelativeSensorSpeed}$ , $T\_ \text{AbsoluteSensorForce}$ , $T\_ \text{AbsoluteSensorAcceleration}$ , $T\_ \text{AbsoluteSensorPosition}$ , $T\_ \text{AbsoluteSensorVelocity}$ , etc.

- Actuators: components $R\_ActuatorAcceleration$ , $R\_ActuatorTorque$ , $R\_ActuatorVelocity$ , $T\_ActuatorAcceleration$ , $T\_ActuatorForce$ , $T\_ActuatorPosition$ , etc.   
- Rotation motion: components $R\_BearingFriction$ , $R\_Brake$ , $R\_Clutch$ , $R\_Damp$ , $R\_Efficiency$ , $R\_ElastoBacklash$ , $R\_FixedTorque$ , $R\_FixedVelocity$ , $R\_Gear$ , $R\_GearFriction$ , $R\_GearIdeal$ , $R\_GearIdealR2T$ , $R\_Inertia$ , $R\_Spring$ , $R\_SpringBacklash$ , $R\_SpringDamper$ , etc.   
- Translation motion: components $T\_Damper$ , $T\_EWall$ , $T\_ElastoGap$ , $T\_FixedAcceleration$ , $T\_FixedForce$ , $T\_FixedPosition$ , $T\_Rod$ , $T\_SlidingMass$ , $T\_Spring$ , $T\_SpringBacklash$ , $T\_Stop$ , $T\_Wall$ , etc.

It can be clearly seen that the identification of all the components that model rotation motions starts with $R_{-}$ , whereas those that model translation motions start with $T_{-}$ .

# 4.4.2 Examples

As in the case of the control library, below are a series of application examples built with components provided by the mechanical library.

# 4.4.2.1 Example 1

The aim is to simulate the mechanical system represented in the following figure:

![](images/f99778c9ee7621b4e880fce7c0e34508e3547a3f46c1def0aee5768d675bed23.jpg)  
Figure 4.54 Mechanical diagram of example 1.

There are two masses in motion ( $m_{1}$ and $m_{2}$ ) that are linked by means of various elements and are subjected to several forces:

- Mass $m_{2}$ is linked to the wall by means of a spring with an elastic constant of $K = 1N\cdot m^{-1}$ . It is also linked to mass $m1$ by means of a spring damper with the same elastic constant as the above and with a piston with a damping coefficient of $B = 1N\cdot s\cdot m^{-1}$ . Additionally, it is subjected to a viscous friction, dependent on the velocity, with a friction coefficient of $B_{1} = 0.3N\cdot s\cdot m^{-1}$ . The two springs set out above have a distance between ends without elongation of 3 meters, and the magnitude of mass $m_{2}$ is of $1\mathrm{kg}$ .   
- Mass $m_{1}$ (of $1\mathrm{kg}$ of magnitude) is linked to the above spring and is also subjected to a viscous friction. However, in this case the friction coefficient is $B_{2} = 0.1N\cdot s\cdot m^{-1}$ . Finally, there is a force $F$ that pulls from this mass. It shall be a pulse with a magnitude of $1N$ during $0.5s$ .

To build the model in EcosimPro, select the MECHANICAL_EXAMPLES library, created beforehand, from the top left panel and introduce a new component known as Ex1 with the New button.

Then, in order to use the mechanical library, select the MECHANICAL library from the top left panel while in the schematic view. This library will already have been incorporated into the workspace created previously.

The following object diagram is built following the same steps as for the control library:

Object diagram of example 1.

![](images/704d6c6524b927cd4b9b1676ac71aebfd71d1dd20c479a4a29daa091a5d9888e.jpg)  
Figure 4.55

The FixedPosition0 block is an instance of the T_FixedPosition component and is used to model the only relevant behaviour (in this example) of the wall shown in Figure 4.54: that the position of one of the ends of the first spring is always zero (the coordinate system origin). No parameters or data of this instance are modified.

The Spring block is an instance of the $T$ _Spring component, which, as indicated by the name, models an ideal linear spring, whereas block Spring_Damper is an instance of the $T$ _SpringDamper component, that is an extremely simple approximation of the model of a damper. The following tables show the modified attributes of both:

Table 4.16 Modified attributes of the Spring instance of example 1.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>k</td><td>REAL</td><td>1</td></tr><tr><td>s_rel0</td><td>REAL</td><td>3</td></tr></table>

Table 4.17 Modified attributes of the Spring_Damper instance of example 1.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>d</td><td>REAL</td><td>1</td></tr><tr><td>k</td><td>REAL</td><td>1</td></tr><tr><td>s_rel0</td><td>REAL</td><td>3</td></tr></table>

Additionally, blocks $m_{1}$ and $m_{2}$ are instances of the $T$ -Stop component. This component has been used because it implements masses subjected to different types of

frictions, regardless of whether or not there are limits to their displacement. The modified attributes of these masses are shown in Table 4.18 and Table 4.19, respectively.

Table 4.18 Modified attributes of the $m_{1}$ instance of example 1.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>smax</td><td>REAL</td><td>50</td></tr><tr><td>smin</td><td>REAL</td><td>-50</td></tr><tr><td>F_prop</td><td>REAL</td><td>0.1</td></tr><tr><td>F_Coulomb</td><td>REAL</td><td>0</td></tr><tr><td>F_Stribeck</td><td>REAL</td><td>0</td></tr></table>

Table 4.19 Modified attributes of the $m_2$ instance of example 1.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>smax</td><td>REAL</td><td>50</td></tr><tr><td>smin</td><td>REAL</td><td>-50</td></tr><tr><td>F_prop</td><td>REAL</td><td>0.3</td></tr><tr><td>F_Coulomb</td><td>REAL</td><td>0</td></tr><tr><td>F_Stribeck</td><td>REAL</td><td>0</td></tr></table>

It can be seen that the maximum and minimum levels established for the displacement of both masses (data smax and smin) are 50 and $-50$ , respectively. This is because in this example these limits are not taken into consideration and the values selected are large enough to ensure that this limitation does not appear. Additionally, it can also be seen that the viscous friction coefficient is established by $F_{-}$ prop, as indicated in its description field. Data $F_{-}$ Coulomb and $F_{-}$ Stribck are the coefficients for other types of friction (Coulomb friction and Stribck friction, respectively) which are set at zero because they are not considered in the example.

Finally, the Force block is an instance of the T_ActuatorForce component (with no configurable attributes). It models a power input whose "shape" corresponds to the input signal supplied by its analog_signal port, defined in the control library. The Magnitude block is an instance of the AnalogSource component (which is not in the mechanical library but in the control library). Its modified attributes are set out in the following table:

Table 4.20 Modified attributes of the $m_2$ instance of example 1.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Period</td><td>REAL</td><td>500</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>0.5</td></tr></table>

The previous table shows that whenever the simulation time is less than $500\mathrm{s}$ , the input shall be a single pulse with a width of $0.5\mathrm{s}$ and an amplitude of one unit.

Once the instances of the component have been configured, the component is compiled by clicking on the Compile button, and a default partition is created. A new experiment is then created and configured so that its code is as shown in Figure 4.56.

It can be seen that the absolute initial positions of masses $m_{1}$ and $m_{2}$ ( $m_{1} \cdot s$ and $m_{2} \cdot s$ , respectively) have been set at 10 and at 5. Additionally, the BOUNDS section shows that line $m1.m\_ out.F = 0$ has been introduced automatically. This is because port $m\_ out$ of mass $m_{1}$ has not been connected to any force, therefore this boundary condition is established. This value that is introduced automatically is adequate because there are no forces on this end of the mass. The simulation time has finally been set at 30 s.

# Figure 4.56

Code of the experiment created for experiment 1.

```sql
EXPERIMENT expl ON Ex1.default
DECLS
INIT
-- State variables
m1.s = 10
m1.v = 0
m2.s = 5
m2.v = 0
BOUNDS
-- Set expressions for boundary variables: v = f(t;...)
m1.m_out.F = 0
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 30
CINT = 0.1
INTEG()
END EXPERIMENT 
```

Monitor is then launched to simulate the experiment. A graphical window shall be created to show the instantaneous position of each of the masses. This simulation tool shall be used to modify parameters of the model so as to determine how they affect the behaviour of the system.

The graphical window is created with the New Plot button (commented previously), adding the $m1.m\_out.s$ and $m2.m\_out.s$ variables. Additionally, the Watch Variables panel includes the Spring_Damper.d, Spring_Damper.k, Spring.k, $m1.F\_prop$ and $m2.F\_prop$ data.

When the simulation is run, the response is as shown in Figure 4.57.

If, for instance, the value of the viscous friction coefficient of mass $m_2$ is set to zero and the simulation is run again, the following is obtained:

Figure 4.57   
![](images/6fe51c794ffd64078304466b12412fa3779fd010653d310a16c09acf297422bd.jpg)  
Execution of the first simulation in example 1.

Figure 4.58   
![](images/34291b7fb9ac851c6ed836af4c1fe7ad8802be89f19f62f8cdfded1fe1f9b427.jpg)  
Execution of the second simulation in example 1.

When friction is reduced, the oscillation amplitudes in the motions of both masses logically increase as there are no energy losses caused by it.

Additionally, if the elastic constants of the damper and the spring are modified to, for example, 0.5 and 0.1, respectively, the result shown in Figure 4.59 is obtained.

Figure 4.59   
![](images/b3e22ef2ceb2a9dc71a6d5ad606f5cd944ca48108f9d614ae4d4710b9b11715b.jpg)  
Execution of the third simulation in example 1.

Change of the elastic constants causes reduction of the frequency and amplitude of the oscillations.

# 4.4.2.2 Example 2

In this example, some elements with rotation motions shall be modelled. Specifically, the system to be simulated is presented in the following figure:

Diagram of the system to be simulated in example 2.

Figure 4.60   
![](images/593b504adce8a4f2240c23ea99f1c4ae31add2daa9ed4e7a4f51b20868a40e5f.jpg)  
Object diagram of example 2.

There are two rotating discs, joined by means of a frictionless clutch $E$ . The element to the left of the disc with inertia moment $J_{1}$ is a bearing with a friction that is proportional to the angular rotation speed (this function is $B$ ). Additionally, the element situated to the right of the disc with inertia moment $J_{2}$ is a torsional spring with a $K$ elastic torsion constant. Finally, torque $T$ comes from some actuations that are not shown in the figure. The values for all of these parameters are as follows:

$$
\begin{array}{l} J _ {1} = 1 \mathrm {k g} \cdot m ^ {2}; \\ J _ {2} = 1 \mathrm {k g} \cdot m ^ {2}; \\ K = 0, 2 N \cdot m \cdot r a d - 1; \\ T = 1, \quad \forall t <   2 \mathrm {s} \tag {4.2} \\ \end{array}
$$

All elements start at a standstill with zero angular position.

The object diagram built in EcosimPro, identified as Ex2, is shown in the following figure:

![](images/a8e90a62908e572046fd272077549ef4fd7c3620ebdf417ec5f3cf2d0417a53c.jpg)  
Figure 4.61

The correspondence between the components that appear in the diagram in Figure 4.61 and the mechanical elements presented in Figure 4.60 is clear. The following table shows the components where the instances belong:

Table 4.21 Instances and their components in example 2.   

<table><tr><td>Instance</td><td>Component</td><td>Library</td></tr><tr><td>Magnitude</td><td>AnalogSource</td><td>CONTROL</td></tr><tr><td>Input_Torque</td><td>R_ActuatorTorque</td><td>MECHANICAL</td></tr><tr><td>Friction</td><td>R_BearingFriction</td><td>MECHANICAL</td></tr><tr><td>Inertia1</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Gear</td><td>R_GearIdeal</td><td>MECHANICAL</td></tr><tr><td>Inertia2</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Rotacional_Spring</td><td>R_Spring</td><td>MECHANICAL</td></tr><tr><td>FixedVel0</td><td>R_FixedVelocity</td><td>MECHANICAL</td></tr></table>

The configuration of modified parameters and data for each of them are shown in the table presented and commented below.

Table 4.22 Modified attributes of instance Magnitude of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Period</td><td>REAL</td><td>500</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>2</td></tr></table>

As in the above case, the aim is to supply the system with a torque with an amplitude of one unit and a duration of $2\mathrm{s}$ .

Additionally, instance Friction allows the friction to be specified as a function of the rotation speed by means of table tau_pos of TABLE_1D type. To edit this table, press the Edit button of the Value column to obtain the results shown in Figure 4.62.

![](images/a8cb1693656dcbac1834d4fd3b49df0979fb2779d4a04044ab7191c3965f8124.jpg)  
Figure 4.62

Initial configuration of the tau_pos table.

The friction shall be specified as a function of the rotating speed by introducing points such as pairs of values of angular speed (first column) — friction (second column) in the tau_pos table, which is at the top part of Figure 4.62. The representative line of the above table automatically changes as the values are introduced. This will provide a graphical representation of the relationship between both variables. The following issues have been considered for the example: $(0,0)$ , $(0.4,0.4)$ , $(0.6,0.8)$ , $(1,1.2)$ . Thus, Figure 4.62 changes until it is shown as in Figure 4.63.

No attributes of instances Inertia1 and Inertia2 have been modified. Its default values have been maintained.

As regards instance Spring_Damper, since the clutch has been considered ideal, with no friction, the only information that needs to be configured is the transmission ratio (ratio) which in this case has been set at 0.75.

Final configuration of the tau_pos table.

Figure 4.63   
![](images/499e05e927ca34b2297965219467e964a482cf2b9cc18b53e0d3ec97ce15f505.jpg)  
Regarding instance Rotational_Spring:

Table 4.23 Modified attributes of instance Rotational_Spring of example 2.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>c</td><td>REAL</td><td>0.2</td></tr></table>

From the descriptions indicated in the attribute editor for Rotational_Spring, corresponding to the configuration of a torsion spring, $c$ corresponds to the elastic constant, phi_rel_i is the initial angular distance between the ports and phi_rel0 is the angular distance where the spring does not present elongation.

Finally, in the case of instance FixedVel0, only the angular speed at the output port needs to be indicated. In this case, since one of the ends of the torsion spring is linked to the fixed wall, its angular speed shall be zero.

After the model has been completed, it is compiled and a default partition is created. A new experiment is then created. Its code, after its modification, is shown in Figure 4.64.

The figure below shows that the simulation time has been set at $50~\mathrm{s}$ . It is also important to note that two variables are initiated within section INIT under the comment --Algebraic variables. This is because there are non-linear algebraic loops that EcosimPro shall try to solve by tearing (for further details on this concept, see Chapter 5). For the example in question, the values that appear for the tearing variables are adequate.

Once the experiment is compiled, Monitor is launched and a decision is made on what the relevant data to view are. In this example, the evolution of the angular speed of both masses under rotation can be seen. This will allow the direction of rotation of both of them at any moment, for example, to be deduced. Under these conditions, a new graphic window is created to represent variables Inertia1.w and Inertia2.w.

```sql
EXPERIMENT exp1 ON Ex2.default  
DECLS  
INIT  
-- State variables  
Inertia2.w = 0  
-- Algebraic variables  
Inertia2.w' = 0  
Friction.sa = 0  
BOUNDINGS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 50  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

Figure 4.64

Code of the experiment of example 2.

The simulation is launched by clicking on Play. The response is as shown in Figure 4.65.

![](images/8ce5f5676ea85c9140c90d5594cced7404fdbb9e68454986b4720472911067e7.jpg)  
Figure 4.65

Result of the simulation of example 2.

The previous figure shows that from the start until up to approximately 2 s, both masses rotate in positive direction and accelerate progressively until they reach a maximum speed of around $0.62\mathrm{rad / s}$ . From then on, they continue to rotate in positive direction but decelerate (due to the torsion spring) until they stop after $4.5\mathrm{s}$ . At that moment, they gain speed but in negative direction. The oscillation process is repeated until they reach a complete stop after around $30\mathrm{s}$ since the start of the motion.

As in the case of example 1, data or parameters could be included in the Watch Variables panel. These could be edited so as to check the behaviour of the system upon changes in its values. For example, the value of elastic constant of the torsion spring $(c)$ can be modified and set at 0.7. If this is done, the comparison of the previous simulation with the result obtained with the new value of the parameter leads to the result shown in Figure 4.66.

Result of the simulation of example 2.

![](images/993391a8a2eeef596b5e455b5a2455d5d122c74916f1dc52f993f75abcdbff2e.jpg)  
Figure 4.66

The curves which include the name of the variable followed by (branch 2) in window Plot_1 correspond to this second simulation.

# 4.4.2.3 Example 3

This example shows how to combine components of the mechanical and control libraries in a model where the speed regulation of a rotation inertia is done by means of a $PI$ controller. More specifically, this inertia should be subjected to a level of friction that is proportional to the instantaneous angular speed. The diagram would be as shown in Figure 4.59, but considering only inertia $J_{2} = 1\mathrm{Kg}\cdot m^{2}$ (to which torque $T$ is applied) with friction $E$ . All elements start at a standstill with zero angular position.

The model that represents the closed control loop, identified as $Ex3$ and created with EcosimPro, is shown in the following figure:

![](images/3c7fe77cfb136116cae45f1a0cb9a32174be9c3ad221f46a25f374a82a9b6419.jpg)  
Figure 4.67 Object diagram of example 3.

The components where each of the instances created in the following diagram of Figure 4.67 belong are the following:

Table 4.24 Instances and their components in example 3.   

<table><tr><td>Instance</td><td>Component</td><td>Library</td></tr><tr><td>Vel_Set_Point</td><td>AnalogSource</td><td>CONTROL</td></tr><tr><td>Controller</td><td>Cntrl.PI</td><td>CONTROL</td></tr><tr><td>Actuator</td><td>R_ActuatorTorque</td><td>MECHANICAL</td></tr><tr><td>Friction</td><td>R_BearingFriction</td><td>MECHANICAL</td></tr><tr><td>Inertia</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Angular_Velocity_Sensor</td><td>R_AbsoluteSensorVelocity</td><td>MECHANICAL</td></tr></table>

The configuration of modified attributes of each of the instances is indicated in the following table:

Table 4.25 Modified attributes of the Vel_Set_Point instance of example 3.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>SourceSTEP</td></tr><tr><td>Tstart</td><td>REAL</td><td>10</td></tr></table>

It can be seen that the setpoint shall be a step input, with an amplitude of one unit, where the step occurs after $10\mathrm{s}$ . There is nothing to configure in instance Actuator and the configurable parameters and data of instances Controller, Inertia and Angular_Velocity_Sensor are left at their default values. Additionally, in instance Friction, the tau_pos information, of TABLE_1D type, is edited and ends up as shown in the Figure 4.68:

Afterwards the component is compiled, and a default partition is then created and a new experiment is defined. In the latter, only the simulation time is changed with variable TSTOP, which falls within the BODY section of its source code.

Configuration of table tau_pos of example 3.

![](images/555c8c7fb56e5cd2aa9ff5ec2dc323fcdea4a4c7246e2628571bed6a8f88900c.jpg)  
Figure 4.68

![](images/d98cddfed9ee61ee3dc717a9ee0752087590cd03fae0e4b488db670320ab730c.jpg)  
Result of the simulation of example 3 with $Kp = 1$ and $Ti = 100$ .

The simulation is then run in Monitor. The angular speed setpoint (variable Vel_Set_Point.s_out.signal[1]) is represented together with the angular speed of the inertia (Inertia.w variable). The result is shown in the following figure:

![](images/40a28ee53e5c02a2557a462399a27c12b110bc018a6f34bf0995e41062519a4e.jpg)  
Figure 4.69

It can be seen that the output is very slow in the trajectory that follows the setpoint. This results in an excessively long transient. This situation will therefore need to be mitigated by modifying the constants of the controller. For this purpose, the Watch Variables panel has to include the Controller.k[1] and Controller.Ti[1] data, with values set at 4 and 10, respectively. The result obtained after the simulation is as follows in the Figure 4.70.

It can be seen that in this case the dynamics that follow the angular speed setpoint are more satisfactory.

Figure 4.70   
![](images/1c707561b8a0a351df4a10cd167c805dc4ffec85cc20fc21f9d2ca2bece5f9a7.jpg)  
Result of the simulation of example 3 with $Kp = 4$ and $T_i = 10$ .

# 4.5

# Thermal Library

As mentioned above, the following sections provide a description of another library included in EcosimPro, specifically the thermal library. The description process should be the same as above: the ports and components will be explained first followed by some application examples.

# 4.5.1 Ports and Components

The thermal library presents two enumerative types (Material, which defines a series of materials with predefined thermal properties, and PropMat, which defines those properties), a type of port (Thermal), which defines the exchange of heat between two components and a series of abstract components that can be inserted by the user. These abstract components are described in further detail in the Thermal Networks Library Reference Manual and fall within the following categories:

- Sensors: components Q_Sensor, T_Sensor, etc.   
- Thermal nodes: components BNode, DNode, DNodeMat, DNphases, etc.   
- Conductors, insulators and heaters: components GL, GR, HeatFlowMultiplier, Heater, Insulation, Peltier, Radiator, TD_GL, etc.   
- Elements with thermal behaviour: components Cylinder, Cylinder_AI, Plate, Saddle, VCHP, Wall, etc.

# 4.5.2 Example

Below is an example of application of some of the components provided by the library to obtain the simulated response of a typical thermal system. Specifically, it is a model to channel heat through a wall formed by three layers of different materials (fiberglass-aluminium-fibreglass) and exposed to an irradiation environment.

The object diagram set out in Figure 4.71 has been created with the available components to model this system. It has been identified as Ex1, within the THERMALExamples library presented at the beginning of the chapter.

Object diagram of the example of use of the thermal library.

![](images/1b8f0d1faef64c7d72805fc6a3aa5faad9a4cfb2c938481a44b7ee35243d572b.jpg)  
Figure 4.71

As shown in the above figure, there is a clear correspondence between the components introduced in the model and the elements that form part of the real system. The following table shows the components where each of the instances included in the model belong.

Table 4.26 Instances and their components in the example of use of the thermal library.   

<table><tr><td>Instance</td><td>Component</td><td>Library</td></tr><tr><td>Layer1</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Layer 2</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Layer 3</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Conductor</td><td>GR</td><td>THERMAL</td></tr><tr><td>Environment</td><td>BNode</td><td>THERMAL</td></tr></table>

The modified attributes of each of these instances are shown from Table 4.27 to Table 4.29.

Table 4.27 Modified attributes of the Layer1 example.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>mat</td><td>ENUM THERMAL. Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0.001</td></tr></table>

Table 4.28 Modified attributes of the Layer2 example.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>Aluminum</td></tr><tr><td>e</td><td>REAL</td><td>0.02</td></tr></table>

Table 4.29 Modified attributes of the Layer3 example.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0.001</td></tr></table>

The above tables show that only the data for the material of each layer (mat) and their thickness $(e)$ have been modified.

Table 4.30 Modified attributes of the Conductor example.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>REF</td><td>REAL</td><td>0.5</td></tr></table>

In this case, only the irradiation factor has been modified.

Table 4.31 Modified attributes of the Layer3 example.   

<table><tr><td>Parameter or data</td><td>Type</td><td>Value</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0.001</td></tr></table>

Finally, no default values of any attributes have been altered for the Environment instance.

Below is a typical default partition and a new experiment. Its code is shown in the following figure:

```txt
EXPERIMENT expl ON Ex1.default
DECLS
INIT
-- State variables
BOUNDNS
-- Set expressions for boundary variables: v = f(t;...)
Environment.s_temperature.signal[1] = 1000 + 273.15
Layer1.tp_in.q[1] = 0
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 2500
CINT = 10
INTEG()
END EXPERIMENT 
```

Figure 4.72

Experiment for the example of use of the thermal library.

Figure 4.72 shows that two boundary conditions have been generated due to the ports that have been left unconnected in the model. The first one corresponds to the heat supplied by the input port of the innermost layer of the wall (Layer1 instance), which is zero because there is no heat supply on that side. The second boundary condition is the signal of the temperature to be introduced through port $s$ temperature, of analog_signal type, of the Environment instance, corresponding to its temperature. Since variable signal is defined in the component in kelvin temperature units, it is clear that the aim is to establish a constant temperature of $1000^{\circ}\mathrm{C}$ in the wall area. Finally, the simulation time has been set at $2500\mathrm{s}$ with a communication interval of $10\mathrm{s}$ .

Once the experiment has been compiled and loaded into Monitor, a new chart shall be created to show the evolution of the ambient temperature, as well as the temperatures of the inner and outer faces of the wall. For this purpose, click on New Plot and include variables Environment.tp_in.Tc[1], Layer3.tp_out.Tc[1] and Layer1.tp_in.Tc[1] for representation.

Once the simulation has been run, the result obtained is as shown in the following figure:

Result of the simulation of the example of use of the thermal library.

![](images/1ef4dae01499d2af96c29dda0a339965ba4eba8f7784ba1ef8bb93827a56a081.jpg)  
Figure 4.73

In this chart, variable Layer1.tp_in. Tc[1] corresponds to the temperature of the inner face of the wall, whereas variable Layer3.tp_out. Tc[1] corresponds to the outer face, that is the one in direct contact with the environment.

To see the effect that modifying the thicknesses of one or more of the layers has, it is only necessary to include the $e$ of each of them in the Watch Variables panel, as carried out in the following examples.

If, for instance, the thickness of the innermost layer is increased tenfold, the result is as shown in Figure 4.74.

It can be seen that the evolution of the temperature of the inner face of the wall is slower as the thickness increases.

![](images/0c67343b5e4b5d8d208835d0b535d5224f347d4bc9b54f95d825f0b4df7cd1b8.jpg)

# Figure 4.74

Comparative result of the simulations of the model with two different thicknesses for the internal face of the wall.

# 4.6

# Electrical Library

Finally, another of the libraries included in EcosimPro is described below: the electrical library. Chapter 3 showed how to create this type of library from scratch, starting with its textual definition and then proceeding to the assignment of graphical components. In this case, an existing library shall be used as a basis to create some more complex components.

# 4.6.1

# Ports and Components

Version 2 of the electrical library incorporated into EcosimPro does not have enumerative types and only defines one type of port (elec), which includes the voltage and current in a connection point. Additionally, five abstract components and a large number of usable components have been established. These components are classified into the following categories and a described in detail in the corresponding manual (Electrical Library Reference Manual).

- Sources: components CCCS, CCVS, CurrentConstant, CurrentSignal, CurrentSine, VCCS, VCVS, VoltageConstant, VoltageSignal, VoltageSine, etc.   
- Sensors: components SensorCurrent, SensorPotential, SensorVoltage, etc.   
- Passive elements: components Capacitor, Conductor, Inductor, Resistor, Coupled Inductor, Ground, etc.   
- Semiconductors: components Diode, IdealDiode, IdealThyristor, IdealGTOThyristor, IdealOpAmp, IdealOpAmp3Pin, NMOS, NPN, PNP, PMOS, etc.

- Switches: components ControlledIdealCommutingSwitch, ControlledIdealSwitch, IdealSwitch, etc.   
- Lines: components Line_LRCG, LineRC, etc.

# 4.6.2 Examples

Below are a series of examples of application built from components provided by the electrical library of EcosimPro, in the same way as was done for the rest of the libraries described.

# 4.6.2.1 Example 1

The objective is to simulate the electrical circuit represented in the following figure:

Electrical circuit of example 1.

![](images/e0700d35c5279d3203fa2e994bd1828446379fd836ea25741ec127f45d83f059.jpg)  
Figure 4.75

The values of the characteristic data of the circuit elements are shown in the following table:

Table 4.32 Data of the circuit in example 1.   

<table><tr><td>Element</td><td>Value</td></tr><tr><td>R1</td><td>1000</td></tr><tr><td>R2</td><td>100</td></tr><tr><td>R3</td><td>100</td></tr><tr><td>L</td><td>0.1</td></tr><tr><td>C</td><td>1e-3</td></tr><tr><td>E</td><td>5</td></tr><tr><td>V1.Vpeak</td><td>10</td></tr><tr><td>V1.freqHz</td><td>100</td></tr><tr><td>VI</td><td>20e-3</td></tr></table>

To build the model, select the ELECTRICAL_EXAMPLES library created before, and click on the New button. The new component shall be identified as Ex1.

Then select the electrical library in the Workspace panel so as to select the required components from it. The object diagram obtained is as shown in Figure 4.76.

Figure 4.76   
![](images/7756b1110cf26292fe3e2d3f3d7363c7f1104fb27aea36f4281ca7245a82ca9b.jpg)  
Object diagram of the electrical circuit of example 1.

The following table presents the corresponding instances and components introduced in the model.

Table 4.33 Instances and components of the circuit in example 1.   

<table><tr><td>Instance</td><td>Component</td><td>Library</td></tr><tr><td>R1</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R2</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R3</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>V1</td><td>VoltageSine</td><td>ELECTRICAL</td></tr><tr><td>L</td><td>Inductor</td><td>ELECTRICAL</td></tr><tr><td>C</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>E</td><td>VoltageConstant</td><td>ELECTRICAL</td></tr><tr><td>Vi</td><td>CurrentConstant</td><td>ELECTRICAL</td></tr><tr><td>Ground</td><td>Ground</td><td>ELECTRICAL</td></tr></table>

The configuration of modified attributes of each of the instances introduced is shown from Table 4.34 to Table 4.41.

Table 4.34 Modified attributes of the $R1$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Table 4.35 Modified attributes of the R2 instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>R</td><td>REAL</td><td>100</td></tr></table>

Table 4.36 Modified attributes of the $R3$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>R</td><td>REAL</td><td>100</td></tr></table>

Table 4.37 Modified attributes of the ${V1}$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>Vpeak</td><td>REAL</td><td>10</td></tr><tr><td>freqHz</td><td>REAL</td><td>100</td></tr></table>

Table 4.38 Modified attributes of the $L$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>L</td><td>REAL</td><td>0.1</td></tr></table>

Table 4.39 Modified attributes of the $C$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>C</td><td>REAL</td><td>1e-3</td></tr></table>

Table 4.40 Modified attributes of the $E$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>V</td><td>REAL</td><td>5</td></tr></table>

Table 4.41 Modified attributes of the ${Vi}$ instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>I</td><td>REAL</td><td>20e-3</td></tr></table>

The data that have been modified in these dialogue boxes are fairly self-explanatory as regards the data of the circuit shown in Table 4.33. Once the component has been compiled and a default partition has been created, an experiment is created with modified code so that it is as shown in Figure 4.77.

Given the fast dynamics of the system, the simulation time is set at only $15\mathrm{ms}$ with a communication interval of $1\mu \mathrm{s}$ . The input conditions are zero for both voltage at the capacitor terminals and for the coil current.

```txt
EXPERIMENT exp1 ON Ex1.default  
DECLS  
INIT  
-- State variables  
C.v = 0  
L.i = 0  
BOUND  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 0.015  
CINT = 1e-6  
INTEG()  
END EXPERIMENT 
```

# Figure 4.77

Code of the experiment for example 1.

Once the experiment has been compiled and run in Monitor, a chart can be created with any of the variables that could prove relevant, namely any of the voltage drops in the passive components or the currents that run through them. For example, if the model is simulated with a graphical representation of the voltage in coil $L$ , the result shown in Figure 4.78 is obtained.

![](images/ab263b577b70aadb1ce6d912557b53d01e646193af6e5ee3fbd29a15ee7db53f.jpg)

# Figure 4.78

Voltage drop in coil $L$ for example 1.

# 4.6.2.2 Example 2

In this case, the circuit whose diagram is presented in Figure 4.79 shall be simulated.

![](images/117a8dc2c8474efd9ca69f1fa34ca57be520b24c33aa78a3260ff726c1687684.jpg)

# Figure 4.79

Electrical circuit of example 2.

As an initial assumption, input $V_e$ can be any waveform. Initially, the data of the elements of this circuit are as follows:

Table 4.42 Instances and components of the circuit in example 1.   

<table><tr><td>Element</td><td>Value</td></tr><tr><td>Ve</td><td>1 (constant)</td></tr><tr><td>R1</td><td>1000</td></tr><tr><td>C1</td><td>1e-6</td></tr><tr><td>R2</td><td>1000</td></tr><tr><td>C2</td><td>1e-6</td></tr><tr><td>Rload</td><td>100</td></tr><tr><td>AO gain</td><td>1e6</td></tr></table>

The object diagram shown in Figure 4.80 is built with components from the electrical library incorporated in EcosimPro. This diagram forms component Ex2 of the ELECTRICAL_EXAMPLES.

Object diagram of the electrical circuit model of example 2.

![](images/c4eb10b50d6e861fdcebc229f9e1e3c6da6b96933611211ca40f66f089bf85b0.jpg)  
Figure 4.80

The various instances, their corresponding components and the library they belong in are shown in Table 4.43.

It can be seen that instances of components AnalogSource and VoltageSignal have been used so that any waveform from among those contemplated in AnalogSource can be used. Port $s_{-in}$ of $Ve$ could also have been left disconnected so that the BOUNDS section of the experiment could include the desired time function.

Table 4.43 Instances and components of the circuit in example 2.   

<table><tr><td>Instance</td><td>Component</td><td>Library</td></tr><tr><td>R1</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R2</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>C1</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>C2</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>Ve</td><td>VoltageSignal</td><td>ELECTRICAL</td></tr><tr><td>AO</td><td>IdealOpAmp3Pin</td><td>ELECTRICAL</td></tr><tr><td>Load</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>Input</td><td>AnalogSignal</td><td>CONTROL</td></tr><tr><td>Ground</td><td>Ground</td><td>ELECTRICAL</td></tr></table>

The configuration of modified attributes of each of the instances introduced in the new component is shown from Table 4.44 to Table 4.46.

Table 4.44 Modified attributes of the $R1$ instance of example 2.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Table 4.45 Modified attributes of the R2 instance of example 2.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Table 4.46 Modified attributes of the Load instance of example 1.   

<table><tr><td>Data</td><td>Type</td><td>Value</td></tr><tr><td>C</td><td>REAL</td><td>100</td></tr></table>

The attributes of capacities $C1$ and $C2$ are left in their default value, as well as those of the operational amplifier (instance $AO$ ) and those of Input. Instance $Ve$ does not need any configuration.

Once the component has been compiled without problems and a new default partition has been created, a new experiment is created with its code modified so that it is as shown in Figure 4.81.

As in the case of example 1, the simulation time and the communication interval are very small and are the same as in the aforementioned example.

This experiment is then compiled and the model is simulated in Monitor. In the case of the example presented, it is normally interesting to see the evolution of the voltage

# Figure 4.81

Code of the experiment for example 2.

```txt
EXPERIMENT exp1 ON Ex2.default
DECLS
INIT
-- State variables
C1.v = 0
C2.v = 0
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 0.015
CINT = 1e-6
INTEG()
END EXPERIMENT 
```

drop in the load resistor. Thus, a new chart is created by clicking on New Plot and selecting Load.v from the variable selection dialogue box. The result of the simulation is shown in Figure 4.82.

Result of the simulation of the circuit in example 2 when $V_{e}$ is constant.

![](images/6f9df3da373b387aa9f4bb1cf2858f69a1286649c62cfd17b8226a0aa4cfb96d.jpg)  
Figure 4.82

The above figure shows the transient period in the load resistor voltage during the loading of the capacitors in the circuit.

The evolution of the voltage of the terminals of the loading resistor when input $V_{e}$ is, for example, of sine type can also be seen. For this purpose, the Input.Amp, Input. Period and Input.source data have to be inserted in the Watch Variables panel as set out before. The values for these data are shown in the following table:

The result of the simulation is shown in Figure 4.83.

Table 4.47 Data to be modified so that $Ve$ is a sinusoidal input in example 2.   

<table><tr><td>Data</td><td>Value</td></tr><tr><td>Input.Amp</td><td>1</td></tr><tr><td>Input.Period</td><td>0.005</td></tr><tr><td>Input.source</td><td>Source_Sine</td></tr></table>

![](images/766be68ce600afac3cbea6ac45a05fedecb3e2a3d75ce413d10bd9c9c18bd435.jpg)

# Figure 4.83

Result of the simulation of the circuit in example 2 when $V_{\mathrm{e}}$ is sinusoidal.

The transient period that appears with these conditions can also be seen.

![](images/48b667933a52fd8adc7a31a55e32b263617c0ca47031e119466022bd6a028cb9.jpg)

# Mathematical Handling

Chapter 5

5.1

# Handling of Equations in EcosimPro

When EcosimPro runs a simulation, it does not codify the equations as the user writes them, but transforms them in order to express the system in a more convenient form. This chapter describes these transformations and the numerical methods used in the simulation, and makes use of some typical examples for explanatory purposes.

5.1.1

# Automatic Generation of Equations

To illustrate the process of equation generation based on a user component or a schematic diagram, an example generated from the ELECTRICAL library will be used. See Figure 5.1.

After compilation as described in Chapters 2 and 3, the source code is shown in source code view in Figure 5.2 below. This code was generated automatically by Ecosim-Pro to convert the schematic diagram into a component written in EL. Some parameters have been modified with respect to the original ones, and are shown in the TOPOLOGY section as Non default value. The CONNECT statements describe how components have been connected up together.

![](images/360c8fc6bd9a29b3a40b5b224d3ca5cc45568f26d997976342c4ea0dc5b4e3bb.jpg)  
Figure 5.1 Electrical Circuit.

# Figure 5.2

Source code of the electrical circuit.

-- Generated automatically by - EcosimPro - 4.4 - 12/22/2007-   
USE ELECTRICAL   
COMPONENT ElecCircuit   
TOPOLOGY ELECTRICAL.Resistor R1( $\mathrm{R} = 1000$ --Non default value. ） ELECTRICAL.Capacitor C2( C=1e-006) ELECTRICAL.Capacitor C1( C=1e-006) ELECTRICAL.Resistor R2( $\mathrm{R} = 1000$ --Non default value. ) ELECTRICAL.Ground Ground1 ELECTRICAL.VoltageConstant Vo( V=5 -- Non default value. ) CONNECT C1.e_p TO R1.e_n CONNECT C2.e_p TO R1.e_n CONNECT R2.e_p TO R1.e_n CONNECT Ground1.e_p TO R2.e_n CONNECT C2.e_n TO Ground1.e_p CONNECT C1.e_n TO Ground1.e_p CONNECT Vo.e_p TO R1.e_p CONNECT Ground1.e_p TO Vo.e_n   
END COMPONENT

The connections form a relationship of equivalence, ie if port $u$ is connected to $\nu$ , and $\nu$ is connected to $w$ , then $u$ is connected to $w$ . Applying this relationship to the above CONNECT statements, the equivalence classes shown in Table 5.1 are obtained.

Table 5.1 Equivalent port variables.   

<table><tr><td>Class</td><td>Extremes</td></tr><tr><td>1</td><td>Vo.e_p,R1.e_p</td></tr><tr><td>2</td><td>R1.e_n,C1.e_p,C2.e_p,R2.e_p</td></tr><tr><td>3</td><td>Ground1.e_p,Vo.e_n,R2.e_n,C1.e_n,C2.e_n</td></tr></table>

To determine which equations are generated by EcosimPro, let's look at how the components used in the circuit are defined.

The elec port is analyzed as follows: in code view, click on ELECTRICAL and then in the Files tab click on ELEC_Port.el, as shown in Figure 5.3. Two real variables have been defined: $\nu$ is of type EQUAL, which means that it will take on the same value in all the connected terminals. And $i$ is of type SUM, which means that the sum of the currents of the connected instances will be zero. These concepts are analyzed in Chapter 3.

```txt
USE CONTROL   
PORT elec "Electrical port type" EQUAL REAL v "Potential at pin" SUM REAL i "Current flowing into the pin"   
END PORT 
```

Figure 5.3

Code for ELEC_Port.el.

Figure 5.4 shows the code for OnePort which is in the file ELEC_CompAbstract.el.

```txt
ABSTRACT COMPONENT OnePort "Abstract component with one electrical port = Two Pins" PORTS IN elec e_p "Positive pin" IN elec e_n "Negative pin" DECLS REAL i "Current flowing from pin e_p to pin e_n (A)" REAL v "Voltage drop between the two pins = e_p.v - e_n.v (V)" CONTINUOUS V = e_p.v - e_n.v 0 = e_p.i + e_n.i i = e_p.i   
END COMPONENT 
```

Figure 5.4

Code for OnePort.

The OnePort component has been defined as abstract and so cannot be instantiated. It has two ports $e\_p$ and $e\_n$ of type elec. The direction of entry into the port has been defined as positive by means of the IN clause. Two variables are also defined: $\nu$ for

the voltage and $i$ for the current. The CONTINUOUS section contains the following three basic equations for the entire component that derive from OnePort:

- The voltage of the component is the difference in voltage at the extremes.   
- As the positive direction of the ports has been defined as inwards, Equation 2 expresses that the current enters through $e\_p$ and exits through $e\_n$ .   
- The current of the component is the current that enters through $e\_p$ .

Figure 5.5, Figure 5.6 and Figure 5.7 show the code of the ELEC_CompBasic.el file for the resistances, capacitors and ground, respectively.

# Figure 5.5

Code for Resistor.

COMPONENT Resistor IS_A OnePort "Resistor" DATA REAL R=1 "Resistance (Ohm)" CONTINUOUS $\mathbb{R}^{*}\mathbb{i} = \mathbb{V}$ END COMPONENT

The Resistor component derives from the class OnePort (by means of the statement $IS\_A$ ), and so inherits all its variables and equations. It only defines one parameter $R$ , which is the value of the resistance and one equation (Ohm's Law).

# Figure 5.6

Code for Capacitor.

```txt
COMPONENT Capacitor IS_A OnePort "Electrical Capacitor" DATA REAL C=1e-6 "Capacitance (F)" CONTINUOUS i = C*v' END COMPONENT 
```

Capacitor, like Resistor, is derived from OnePort. It defines the parameter of the capacity of the capacitor and the constituent equation.

# Figure 5.7

Code for Ground.

```txt
COMPONENT Ground "Ground of an electrical circuit" PORTS IN elec e_p CONTINUOUS e_p.v = 0 END COMPONENT 
```

The Ground component does not inherit from any class. It only defines a port that acts as a connection with the other components called by $e\_p$ and an obvious equation: the voltage at ground is zero.

The constant source is found in the file ELEC_CompSources.el and the code is shown in Figure 5.8. The component VoltageConstant inherits from OnePort and adds one parameter, $V$ , and one equation.

```txt
COMPONENT VoltageConstant IS_A OnePort
"Source for constant voltage"
DATA
REAL V=1 "Value of constant voltage (V)"
CONTINUOUS
v = V
END COMPONENT 
```

# Figure 5.8

Code for the constant source.

Now it can be understood how the model equations are generated. This is done by following these steps:

- Step 1: all the equations of all the components are selected, including the inherited ones. The name of the component is placed before each variable and a dot is placed after it.

Equations for $R1$

$$
R 1. v = R 1. e _ {-} p. v - R 1. e _ {-} n. v
$$

$$
0 = R 1. e _ {-} p i. i + R 1. e _ {-} n. i
$$

$$
R 1. i = R 1. e _ {-} p. i \tag {5.1}
$$

$$
R 1. R \cdot R 1. i = R 1. v
$$

Equations for $R2$

$$
R 2. v = R 2. e \_ p. v - R 2. e \_ n. v
$$

$$
O = R 2. e _ {-} p i. i + R 2. e _ {-} n. i
$$

$$
R 2. i = R 2. e _ {-} p. i \tag {5.2}
$$

$$
R 2. R \cdot R 2. i = R 2. v
$$

Equations for $C1$

$$
C 1. v = C 1. e \_ p. v - C 1. e \_ n. v
$$

$$
0 = C 1. e \_ p i + C 1. e \_ n. i
$$

$$
C 1. i = C 1. e \_ p. i \tag {5.3}
$$

$$
C 1. i \cdot C 1. C = C 1. v ^ {\prime}
$$

Equations for C2:

$$
C 2. v = C 2. e _ {-} p. v - C 2. e _ {-} n. v
$$

$$
0 = C 2. e \_ p i + C 2. e \_ n. i
$$

$$
C 2. i = C 2. e \_ p. i \tag {5.4}
$$

$$
C 2. i \cdot C 2. C = C 2. v ^ {\prime}
$$

Equations for Ground1:

$$
G r o u n d 1. e \_ p. v = 0 \tag {5.5}
$$

Equations for $V_{0}$

$$
V _ {0} \cdot v = V _ {0} \cdot e _ {-} p \cdot v - V _ {0} \cdot e _ {-} n \cdot v
$$

$$
O = V o. e \_ p i + V o. e \_ n. i
$$

$$
V o. i = V o. e \_ p. i \tag {5.6}
$$

$$
V o. v = V o. V
$$

- Step 2: The following equations are generated for each set of connected ports:

- If the variable of the elec port is of EQUAL type, an equation for each pair of components of the equivalence class is added, as follows:

$$
\text {c o m p o n e n t 1 . v a r i a b l e} = \text {c o m p o n e n t 2 . v a r i a b l e}
$$

- If the variable is of type SUM, only one equation is added, with the following structure: the left-hand member holds the sum of the IN ports and the right-hand port holds the sum of the OUT ports.

In this example, the elec port has a SUM variable which is $i$ and an EQUAL variable which is $v$ . Based on Table 5-1, the equations generated for each class are the following:

Class 1:

$$
V o. e \_ p. v = R 1. e \_ p. v
$$

$$
V _ {0} e _ {-} p. i + R 1. e _ {-} p. i = 0 \tag {5.7}
$$

Class 2:

$$
R 1. e \_ n. v = C 1. e \_ p. v
$$

$$
R 1. e \_ n. v = C 2. e \_ p. v
$$

$$
R 1. e _ {-} n. v = R 2. e _ {-} p. v \tag {5.8}
$$

$$
R 1. e _ {-} n. i + C 1. e _ {-} p. i + C 2. e _ {-} p. i + R 2. e _ {-} p. i = 0
$$

Class 3:

$$
G r o u n d 1. e \_ p. v = V o. e \_ n. v
$$

$$
\text {G r o u n d} 1. e \underline {{p}}. v = R 2. e \underline {{n}}. v
$$

$$
\text {G r o u n d} 1. e _ {-} p. v = C 1. e _ {-} n. v \tag {5.9}
$$

$$
\text {G r o u n d} 1. e \_ p. v = C 2. e \_ n. v
$$

$$
G r o u n d 1. e \_ p. i + V o. e \_ n. i + R 2. e \_ n. i + C 1. e \_ n. i + C 2. e \_ n. i = 0
$$

The system comprises equations (5.1) to (5.9). There are 32 in all.

The value of the data does not vary during the entire integration process (they are always known). The states are also known at each integration step. The remaining variables (algebraic and derivative) must be solved in order in each of the system equations. After integrating the derivative equations, the values of the state variables are obtained for use in the subsequent integration step.

How many variables for calculation does the system have? Analyzing component by component results in the following:

- elec port: It has two variables, $\nu$ and $i$ .   
- OnePort component: its variables are $e\_p.v$ , $e\_p.i$ , $e\_n.v$ , $e\_n.i$ , $i$ and $v$ .   
- Resistor component: same as OnePort component, in total 6. It adds the parameter $R$ .   
- Capacitor component: same OnePort component, in total 6. As $\nu'$ is derived, $\nu$ is a state variable and therefore known. It adds the parameter $C$ .

- Ground component: Its variables are $e\_p.\nu$ and $e\_p.i$ , in total 2.   
- Constant source component: As it is derived from OnePort and as it does not add any new variables, they are the same as the ones in OnePort, in total 6. It adds the parameter $V$ .

The sum total of all the variables is: $2 \times 6$ (Resistors) + $2 \times 6$ (Capacitors) + $1 \times 6$ (Constant source) + $1 \times 2$ (Ground) = 32 variables to calculate by means of the equations. Both the parameters and the state variables are known during the entire integration process.

By creating the default partition and selecting option View Mathematical Model in the partition context menu it can be seen that there are 39 variables, as shown in Figure 5.9. These are divided into data (DATAVAR), explicit (EXPLICIT), dynamic variables (DYNAMIC) and derivatives (DERIVATIVE). What do each of these types mean?

- Data variables (DATAVAR) are those that have been defined in the DATA section of components. Thus, their value does not need to be calculated in simulation time because they remain constant over time. However it can be modified in experiments.

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>C1.C</td><td>F</td><td></td><td>REAL</td><td>DATA_var</td><td>1e-006</td><td></td><td></td></tr><tr><td>2</td><td>C1.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>3</td><td>C1.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>4</td><td>C1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>5</td><td>C1.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>6</td><td>C1.i</td><td>A</td><td>4</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>7</td><td>C1.v</td><td>V</td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>8</td><td>C1.v&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>9</td><td>C2.C</td><td>F</td><td></td><td>REAL</td><td>DATA_var</td><td>1e-006</td><td></td><td></td></tr><tr><td>10</td><td>C2.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>11</td><td>C2.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>12</td><td>C2.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>13</td><td>C2.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>14</td><td>C2.i</td><td>A</td><td>12</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>15</td><td>C2.v</td><td>V</td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>16</td><td>C2.v&#x27;</td><td></td><td>8</td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>17</td><td>Ground1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>18</td><td>Ground1.e_p.v</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>19</td><td>R1.R</td><td>Ohm</td><td></td><td>REAL</td><td>DATA_var</td><td>1000.</td><td></td><td></td></tr><tr><td>20</td><td>R1.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>21</td><td>R1.e_n.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>22</td><td>R1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>23</td><td>R1.e_p.v</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>24</td><td>R1.i</td><td>A</td><td>22</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>25</td><td>R1.v</td><td>V</td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>26</td><td>R2.R</td><td>Ohm</td><td></td><td>REAL</td><td>DATA_var</td><td>1000.</td><td></td><td></td></tr><tr><td>27</td><td>R2.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>28</td><td>R2.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>29</td><td>R2.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>30</td><td>R2.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>31</td><td>R2.i</td><td>A</td><td>29</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>32</td><td>R2.v</td><td>V</td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>33</td><td>Vo.V</td><td>V</td><td></td><td>REAL</td><td>DATA_var</td><td>5.</td><td></td><td></td></tr><tr><td>34</td><td>Vo.e_n.i</td><td></td><td>22</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>35</td><td>Vo.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>36</td><td>Vo.e_p.i</td><td></td><td>20</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>37</td><td>Vo.e_p.v</td><td></td><td>23</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>38</td><td>Vo.i</td><td>A</td><td>20</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>39</td><td>Vo.v</td><td>V</td><td>33</td><td>REAL</td><td>DATA_var</td><td>5.</td><td></td><td></td></tr></table>

Figure 5.9 Variables and their types.

- Explicit variables (EXPLICIT) need to be obtained from the component equations. Therefore, the equations need to be arranged in such a way that they are all calculated by a single equation (and only one)   
- Dynamic variables (DYNAMIC) are those that at some point are derived in the model and whose value is obtained by integrating the model by an integration algorithm   
- Derivative variables (DERIVATIVE) complement the dynamic variables, as indicated above, and show the derivative with respect to the independent system variable (normally the time variable). For example, $C1.v'$ is the derivative of $C1.v$ . These variables are calculated explicitly

Additionally, there exist other types of variables, as listed below:

- Algebraic variables (ALGEBRAIC) are those variables that have not been calculated by explicit methods and are solved iteratively by an implicit solver. They appear in all non-linear algebraic loops of the model and are calculated implicitly   
- Boundary variables (BOUNDARY) are continuous variables (REAL type) that the user has set as boundary conditions and are not calculated internally. The difference with the data variables (DATAVAR) is that they can be provided as time-dependent variables and not only as a constant   
- Discrete variables (DISCRETE) are all variables that are not REAL (that is, that are INTEGER, BOOLAN, STRING or FILEPATH) and those labelled as DISCR REAL. These variables shall never be calculated by EcosimPro as part of the equation system and the modeller shall be responsible for changing them discretely in the model (typically in the INIT and DISCRETE blocks).   
- Construction parameters. These parameters are used for components and ports when they are instantiated. They are used typically to dimension arrays or sets of equations and can never be edited later. Data variables (DATAVAR) remain constant during the calculations but can be changed between two calculations unlike construction parameters

The Jacobian is formed by the dynamic and algebraic variables. Numerical methods used to integrate the model calculate the values of the dynamic and algebraic variables. The numerical integration begins by giving the integrator the initial value of the dynamic and algebraic variables (normally in the INIT block of the experiment). The residues equations that guide the integrator are generated automatically by EcosimPro on the basis of symbolic transformations of the global equation block.

Therefore, in short, the mathematical sorting of the EcosimPro equations model only needs to rearrange the equations for solving explicitly the explicit or derivative variables. The rest are either not calculated (DATA, BOUNDARY and DISCRETE) or calculated with the solvers (DYNAMIC and ALGEBRAIC).

Going back to View Mathematical Model, the column EQUIV-TO shows which variable is equivalent to the corresponding variable in the NAME column. For example,

variable number 3 $C1.e\_ n.v$ is equivalent to variable number 18 Ground1.e_p.v. The equivalence means that both variables take on exactly the same values and therefore that one can be replaced by the other in the equations without affecting the system. This allows a reduction in the number of variables and of equations. Two equivalent variables are known as alias.

The equivalence between variables is established by means of "alias equations" which have the form: variable1 = variable2. For this example, the alias equations are the following:

For $R1:R1.i = R1.e\_ p.i$   
For $R2:R2.i = R2.e\_ p.i$   
For $C1:C1.i = C1.e\_ p.i$   
For C2: $C2.i = C2.e\_ p.i$   
- For $V_o: V_o.i = V_o.e\_p.i$ and $V_o.v = V_o.V$   
For class 1: $V_{0}.e\_ p.\nu = R1.e\_ p.\nu$   
- For class 2: $R1.e\_n.\nu = C1.e\_p.\nu = C2.e\_p.\nu = R2.e\_p.\nu$   
- For class 3: Ground $1.e\_ p.\nu = V0.e\_ n.\nu = R2.e\_ n.\nu = C1.e\_ n.\nu = C2.e\_ n.\nu$

EcosimPro assumes that $\text{Ground1.e\_p.v} = 0$ and along with the alias equations of class 3 deduces that:

$$
\begin{array}{l} V o. v = V o. e \_ p. v \\ R 2. v = R 2. e \_ p. v \\ C 1. v = C 1. e _ {-} p. v \tag {5.10} \\ C 2. v = C 2. e \_ p. v \\ \end{array}
$$

Taking into account the aliases of class 2 and the two last aliases, it is obtained:

$$
C 2. v ^ {\prime} = C 1. v ^ {\prime} \tag {5.11}
$$

EcosimPro also makes the following transformation:

equations:

$$
\theta = V o. e \_ p. i + V o. e \_ n. i
$$

$$
0 = V _ {0}. e _ {-} p. i + R 1. e _ {-} p. i \tag {5.12}
$$

$$
0 = R 1. e _ {-} p. i + R 1. e _ {-} n. i
$$

- are replaced by the following equivalent ones:

$$
\theta = V o. e \_ p. i + V o. e \_ n. i
$$

$$
R 1. e _ {-} p. i = V o. e _ {-} n. i \tag {5.13}
$$

$$
R 1. e \_ n. i = V o. e \_ p. i
$$

The sets of aliases are formed by all the equations and alias variables, and are shown in the following Table 5.2.

Table 5.2 Alias equations.   

<table><tr><td>Equations</td><td>Variables</td></tr><tr><td>R1.i = R1.e_p.i
R1.e_p.i = Vo.e_n.i</td><td>R1.i, [R1.e_p.i],Vo.e_n.i</td></tr><tr><td>R2.i = R2.e_p.i</td><td>R2.i, [R2.e_p.i]</td></tr><tr><td>C1.i = C1.e_p.i</td><td>C1.i, [C1.e_p.i]</td></tr><tr><td>C2.i = C2.e_p.i</td><td>C2.i, [C2.e_p.i]</td></tr><tr><td>Vo.i = Vo.e_p.i
Vo.e_p.i = R1.e_n.i</td><td>Vo.i,Vo.e_p.i, [R1.e_n.i]</td></tr><tr><td>Vo.v = Vo.V</td><td>[Vo.v],Vo.V</td></tr><tr><td>Vo.e_p.v = R1.e_p.v</td><td>Vo.e_p.v, [R1.e_p.v]</td></tr><tr><td>R1.e_n.v = C1.e_p.v
R1.e_n.v = C2.e_p.v
R1.e_n.v = R2.e_p.v
C1.v = C1.e_p.v
C2.v = C2.e_p.v
R2.v = R2.e_p.v</td><td>[C1.v], C1.e_p.v, C2.v, C2.e_p.v, R2.v,
R2.e_p.v, R1.e_n.v</td></tr><tr><td>C1.v&#x27; = C2.v&#x27;</td><td>[C1.v&#x27;], C2.v&#x27;</td></tr><tr><td>Ground1.e_p.v = Vo.e_n.v
Ground1.e_p.v = C1.e_n.v
Ground1.e_p.v = C2.e_n.v
Ground1.e_p.v = R2.e_n.v</td><td>[Ground1.e_p.v],Vo.e_n.v, C1.e_n.v,
C2.e_n.v, R2.e_n.v</td></tr></table>

The equations are eliminated from each set of aliases and the variables are replaced by one from the set (EcosimPro selects the one in square brackets). There are 19 equations eliminated $(\mathrm{C}1.\mathrm{v}^{\prime} = \mathrm{C}2.\mathrm{v}^{\prime}$ is not counted as it does not form part of the original set of equations). The final system will have $32 - 19 = 13$ equations. The number of variables to be solved is also reduced to 13. Figure 5.10 shows the final equations along with the replaced alias variables:

Figure 5.10

Final equations of the system.

```ini
[9] Ground1.e_p.v = 0 {E@Ground1.e_p.v@}  
[10] R1.e_p.v = Vo.v + Vo.e_n.v {E@R1.e_p.v@}  
[2] R1.v = R1.e_p.v - R2.v {E@R1.v@}  
[1] R1.e_p.i = R1.v / R1.R {E@R1.e_p.i@}  
[8] R2.e_p.i = R2.v / R2.R {E@R2.e_p.i@}  
[11] R1.e_n.i = -Vo.e_n.i {E@R1.e_n.i@}  
[3] C2.e_p.i + C1.e_p.i + R2.e_p.i + R1.e_n.i = 0. {L@C2.e_p.i@1}  
[6] C1.e_p.i = C1.C * C1.v' {L@C1.e_p.i@1}  
[4] C2.e_p.i = C2.C * C1.v' {L@C1.v'@1}  
[5] C1.e_n.i = -C1.e_p.i {E@C1.e_n.i@}  
[7] R2.e_n.i = -R2.e_p.i {E@R2.e_n.i@}  
[12] C2.e_n.i = -C2.e_p.i {E@C2.e_n.i@}  
[13] Ground1.e_p.i = 0 {E@Ground1.e_p.i@} 
```

![](images/fbd226ee31922201099f97634047b1f84b17f23cbc1c803bad53f7ce1940376e.jpg)

# Assignment of Causality

After generating the equations, the next step is to decide on the order in which the model variables will be solved. Although EcosimPro is an acausal language from the point of view of the end user, as mentioned in Chapter 1, in order to carry out a simulation with a model. The set of equations written by the user must be converted into another set of equations written in a sequence whereby each line contains variables that have been calculated previously. EcosimPro implements these equations in a causal language, which is $\mathrm{C} + +$ . This process is called assignment of causality. EcosimPro describes the system by means of equations, and the compiler decides on the required order for each equation and the variable that it is solving.

# 5.2.1

# Preliminary Example

Figure 5.11 shows a mechanical system comprising a wall, a spring, a mass and a constant force applied to the mass.

![](images/9507ec9de4e77e022b34160c4280be467926b3b4eda4db030d399fd699bc418d.jpg)  
Figure 5.11 Mechanical system.

The spring is connected to the wall on the left. The right end of the spring exerts a recovery force on the mass $m$ . The force $F_{c}$ acts on $m$ , moving it to the right. The variable $x$ represents the position of $m$ in the co-ordinate system.

The system equations are:

$$
F = F _ {k} + F _ {c} \tag {1}
$$

$$
F _ {k} = - k \cdot \left(x - x _ {0}\right) \tag {2}
$$

$$
F = m \cdot a \tag {5.14}
$$

$$
v ^ {\prime} = a \tag {4}
$$

$$
x ^ {\prime} = \nu \tag {5}
$$

$$
x _ {0} = 0 \tag {6}
$$

EcosimPro would classify the variables as follows:

Data: $F_{c}$ and $m$   
- Explicit: $F_{k}$ and $x_{0}$   
Derivative: $x^{\prime}$ $\nu^{\prime}$   
States: $x, \nu$

Assignment of causality is understood to mean the specific order in which the variables are solved in each equation. To explain this assignment of causality a bipartite graph will be used. This is the usual way to describe the assignment of variables to equations. The numbers of the equations are written in the left-hand nodes (like the ones shown in Equation 5.14), and the unknown system variables (explicit and derivative) are written in the right-hand nodes. If the variable TIME were to appear in an equation, it would be considered as known and so would not have an associated node. Figure 5.12 shows the graph of this system. The continuous line shows the variable-equation association. For example, the first equation has the following variables: $F$ and $F_{k}$ , the second equation has $F_{k}$ and $x$ , and so on.

# Figure 5.12

Bipartite graph of the system.

![](images/ff6df6b2f17bfe4156a85d34eefe3df1a656bfcff811ea4de276081ec11db537.jpg)

The criteria used to decide on the order in which the equations will be solved are as follows:

- Rule-1: If an equation only has one variable, then said variable is solved in that equation.   
- **Rule-2:** If a variable belongs to only one equation, the variable is solved in that equation. It is necessary to wait until the other variables have been solved beforehand in other equations.

Solving $x^{\prime},x_{0}$ and $\nu^\prime$

![](images/a89997fcd93b8e0d25958aa127cd2518230657a20c76e418bdcdbd3edd61d2ce.jpg)  
Figure 5.13

Applying these criteria to the graph in Figure 5.12, by Rule-1, $x'$ is solved in [5] and $x_0$ in [6], by Rule-2 it should be solved in [4]. In Figure 5.13, the dotted line shows the variable solved by each equation. For example, Equation [5] solves variable $x'$ . The dashed-and-dotted line shows the variable $v'$ , which will be solved in [4] as per Rule-2. In the next step, as $F_k$ has already been solved, Equation [2] only has one variable, $x_0$ , to solve, so as per Rule-1, $F_k$ is associated with [2]. The resulting graph is now shown in Figure 5.14.

Figure 5.14   
![](images/115fe43bbe7e1cb97b695330401a2170ec9db1c016f6ae7411474c222d569ccb.jpg)  
Solving $F_{k}$

By Rule-1, $F$ is solved in Equation [1]. Again by Rule-1, $a$ is solved in [3]. The variable on which $v'$ in [4] depended in order to be solved has now been associated. The final graph is shown in Figure 5.15.

The ordered system with the variable to be solved shown in square brackets [ ] in each equation is as follows:

$$
\begin{array}{l} \left[ x ^ {\prime} \right] = v \\ [ x _ {0} ] = 0 \\ [ F _ {k} ] = - k \cdot (x - x _ {0}) \\ [ F ] = F _ {k} + F _ {c} \tag {5.15} \\ F = m \cdot [ a ] \\ [ \nu^ {\prime} ] = a \\ \end{array}
$$

Figure 5.15   
![](images/94e32e1dceea09ea1fd0938cd291f7415c809b4563b2224640cd1942b47677c5.jpg)  
Final bipartite graph.

# 5.2.2 Assignment of Causality in EcosimPro

Section 5.2.1 contained a practical demonstration of how variables are assigned to equations. Below is another example showing the process followed by EcosimPro to determine the order in which the variables are solved. The diagram shown in Figure 5.16 will be used for this purpose.

Circuit for the causality assignment example.

![](images/5054842c3a0b3da576fb9c67e62ec0271397c37edd5365789a9dc2a6acefeb54.jpg)  
Figure 5.16

The circuit comprises a sine source at $50\mathrm{Hz}$ and 5V $(V_0)$ , 2 resistors $(R1$ and $R2)$ and 2 capacitors $(C1$ and $C2)$ . The variables $i1$ and $i2$ represent the currents that flow through the first and second grids respectively. The equations for this circuit are:

$$
v _ {0} = 5 \cdot \sin (1 0 0 \cdot \mathrm {P I} \cdot \mathrm {T I M E}) [ 1 ]
$$

$$
v _ {1} = R _ {1} \cdot i _ {1} \tag {2}
$$

$$
v _ {2} = R _ {2} \cdot i _ {2} \tag {3}
$$

$$
v _ {c 1} ^ {\prime} = \frac {i _ {1} - i _ {2}}{C _ {1}} \tag {5.16}
$$

$$
v _ {c 2} ^ {\prime} = \frac {i _ {2}}{C _ {2}} \tag {5}
$$

$$
v _ {0} = v _ {1} + v _ {c 1} \tag {6}
$$

$$
v _ {c 1} = v _ {2} + v _ {c 2} \tag {7}
$$

The classification of variables is:

- Constant: $PI$   
Data: $R_{1}, R_{2}, C_{1}$ and $C_{2}$   
- Independent: TIME   
Derivative: $\nu_{c1}^{\prime}$ and $\nu_{c2}^{\prime}$   
States: $\nu_{c1}$ and $\nu_{c2}$   
- Explicit: $\nu_{0},\nu_{1},\nu_{2},i_{1}$ and $i_{2}$

The selection of variables-equations as per the causality assignment criteria is as follows: the value of $\nu_{0}$ is obtained from Equation [1] (it is obvious that having established the value for time, it is possible to obtain the value of $\nu_{0}$ ).

$$
\left[ v _ {0} \right] = 5 \cdot \sin (1 0 0 \cdot P I \cdot T I M E) \quad [ 1 ] \tag {5.17}
$$

Knowing $\mathbf{v}_0$ , it is possible to solve variables $\nu_{1}$ in [6] and $\nu_{2}$ in [7], as both $\nu_{c1}$ and $\nu_{c2}$ are state variables and therefore they are always known at each integration step (because $\nu_{c1}'$ and $\nu_{c2}'$ are integrated at the end of each integration step, giving the values of $\nu_{c1}$ and $\nu_{c2}$ for the next step).

$$
\begin{array}{l} v _ {0} = \left[ v _ {1} \right] + v _ {c 1} (6) \\ v _ {c 1} = \left[ v _ {2} \right] + v _ {c 2} \quad [ 7 ] (5.18) \\ \end{array}
$$

Knowing $\nu_{1}$ and $\nu_{2}$ , it is possible to solve $i_{1}$ and $i_{2}$ of equations [2] and [3].

$$
\begin{array}{l} v _ {1} = R _ {1} \cdot \left[ i _ {1} \right] \quad [ 2 ] \\ v _ {2} = R _ {2} \cdot [ i _ {2} ] \quad [ 3 ] \tag {5.19} \\ \end{array}
$$

Lastly, $\nu_{c1}^{\prime}$ y $\nu_{c2}^{\prime}$ are solved in Equations [4] and [5]:

$$
\left[ v _ {c 1} ^ {\prime} \right] = \frac {i _ {1} - i _ {2}}{C _ {1}}
$$

[4]

$$
[ \nu_ {c 2} ^ {\prime} ] = \frac {i _ {2}}{C _ {2}}
$$

[5]

This system, ordered with the variables that will be solved in each equation, is as follows:

$$
\begin{array}{l} [ v _ {0} ] = 5 \cdot \sin (1 0 0 \cdot \mathrm {P I} \cdot \text {T I M E}) \quad [ 1 ] \\ v _ {0} = \left[ v _ {1} \right] + v _ {c 1} (6) \\ v _ {c 1} = \left[ v _ {2} \right] + v _ {c 2} (7) \\ v _ {1} = R _ {1} + \left[ i _ {1} \right] (2) \\ \nu_ {2} = \mathrm {R} _ {2} + [ i _ {2} ] (5.21) \\ \end{array}
$$

$$
\begin{array}{l} \left[ v _ {c 1} ^ {\prime} \right] = \frac {i _ {1} - i _ {2}}{C _ {1}} (4) \\ \left[ v _ {c 2} ^ {\prime} \right] = \frac {i _ {2}}{C _ {2}} (5) \\ \end{array}
$$

Once causality has been assigned to the system, it is easy to solve it. At the beginning of each integration step, $TIME$ , $\nu_{c1}$ and $\nu_{c2}$ are known. Using the previous equation, $\nu_{0}, \nu_{1}, \nu_{2}, i_{1}, i_{2}, \nu_{c1}^{\prime}$ and $\nu_{c2}^{\prime}$ can be calculated. Integrating the last two, obtains the value of $\nu_{c1}$ and $\nu_{c2}$ for the next integration step. The algorithm is shown in Figure 5.17.

It was seen how a simulation can be run manually. But, getting back to the original question, "What is the process followed by EcosimPro for the assignment of causality?" The following sections describe the concepts required to understand the process.

EcosimPro does not work with graphs like the ones used in the examples above; instead it works with matrices. In this way the equation-matrix association is implemented. Firstly EcosimPro establishes the original incidence matrix, $M$ , which contains all the variables present in each equation. This matrix is made up of ones and zeros. If the variable in column $c$ appears in the equation in row $f$ , then the element $M_{f,c}$ is 1. For the other variables that are not in the equation, a zero is written.

![](images/16ffec9db300f402f2942929017f1f51b2a0561c687200e03c3740b78e60d3dd.jpg)  
Figure 5.17 Simulation algorithm.

For the example of the above circuit, the original incidence matrix is as follows:

$$
\left( \begin{array}{c c c c c c c} v _ {0} & v _ {1} & v _ {2} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} & i _ {1} & i _ {2} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \end{array} \right) \tag {5.22}
$$

After assigning causality, the ordered incidence matrix is created, which in this example is as follows:

$$
\left[ \begin{array}{l l l l l l l} v _ {0} & v _ {1} & v _ {2} & i _ {1} & i _ {1} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 \end{array} \right] \tag {5.23}
$$

It can be seen that this matrix is lower triangular and that the diagonal is made up of 1's. In general, block lower triangular matrices are sought (BLT). The challenge is to start from the original incidence matrix and then by a series of permutations of columns and rows, to arrive at a BLT matrix.

The first step in obtaining a BLT matrix consists of transforming the original incidence matrix by applying the maximum transversal algorithm, which endeavours to obtain the maximum number of 1's along the diagonal by means of column permutations.

Following are some examples of matrix transformations by means of the maximum transversal algorithm.

1. Starting from the matrix: $A = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}$ and carrying out the following permutation of columns $1 \rightarrow 3, 2 \rightarrow 1$ and $3 \rightarrow 2$ , the maximum transversal is obtained:

$$
M T (A) = \left( \begin{array}{c c c} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{array} \right).
$$

2. The matrix $B$ is: $B = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ the next permutation of columns $1 \rightarrow 2, 2 \rightarrow 3$ and $3 \rightarrow 1$ applied to $B$ obtains the maximum transversal given by $MT(B) = \begin{pmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ .

3. Considering the matrix: $C = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ it can be seen that there is a column of zeros, which corresponds to a variable that is not present in any equation. It is said in this case that the system has a singularity. Its maximum transversal is:

$$
M T (C) = \left(\begin{array}{c c c}1&0&0\\0&1&0\\1&0&0\end{array}\right) \text {a n d t h e p e r m u t a t i o n :} 1 \rightarrow 3, 2 \rightarrow 1 \text {a n d} 3 \rightarrow 2.
$$

Applying this process to the incidence matrix of the example of the circuit in Figure 5.16, the maximum transversal is:

$$
M T = \left( \begin{array}{c c c c c c c} 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.24}
$$

and the permutation is $1 \to 1, 2 \to 6, 3 \to 7, 4 \to 4, 5 \to 5, 6 \to 2, 7 \to 3$ .

For the next transformation of the original incidence matrix, it is necessary to clarify a number of concepts related to Graphs.

Let matrix $A = (a_{ij})$ of order $N \times N$ , be associated to a directed graph, $G$ , as follows: the number of vertices of $G$ is $N$ . A line is drawn from vertex $i$ to vertex $j$ , as long as $a_{ij} = 1$ . The elements in the diagonal are ignored.

For the following matrix $A = \begin{pmatrix} 1 & 1 & 1 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 1 \end{pmatrix}$ the associated directed graph is shown in Figure 5.18.

# Figure 5.18

Directed graph associated to matrix $A$

![](images/d33b095dd391c618b3fc94c1f9b982eae4c54e2f8da8110159eeedbc5aa57a6d.jpg)

The next step is to find the strongly connected components of the graph and to order them. But first we must define what is meant by strongly connected. A set of vertices $V$ of the graph is considered to be strongly connected if there is a return path between any two vertices in $V$ . A strongly connected component $C$ also has the following property: if a vertex is added that is not in $C$ , the component will no longer be strongly connected. In Figure 5.18 the strongly connected components are $\{1,2,3\}$ and $\{4\}$ .

Apart from calculating the strongly connected components, they also have to be ordered: a strongly connected component $C$ is said to be before another strongly component $C'$ , if there is an arrow from some node in $C'$ to $C$ . Obviously there cannot be another arrow from a node in $C$ that goes to $C'$ (otherwise $C$ and $C'$ would form part of the same connected component). The order of the strongly connected components in Figure 5.18 is $C_1 = \{4\}$ and $C_2 = \{1,2,3\}$ .

Returning to the example of the circuit in Figure 5.16, its MT matrix is:

$$
M T = \left( \begin{array}{c c c c c c c} v _ {0} & i _ {1} & i _ {2} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} & v _ {1} & v _ {2} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.25}
$$

Its associated graph is shown in Figure 5.19

Graph of Matrix $MT$

![](images/488ff714a3640a1fcb7f4a86026efef7f07d47ff4f1d98a2dc9764d32976e98d.jpg)  
Figura 5.19

The strongly connected components are made up of individual nodes. There are several ways of ordering the strongly connected components, one of which is: $\{1\}, \{6\}, \{7\}, \{2\}, \{3\}, \{4\}, \{5\}$ . To construct the BLT matrix from the above ordering, the following permutation is applied: $1 \rightarrow 1, 6 \rightarrow 2, 7 \rightarrow 3, 2 \rightarrow 4, 3 \rightarrow 5, 4 \rightarrow 6, 5 \rightarrow 7$ . This permutation is applied to the rows and columns of the MT matrix:

$$
B L T = \left( \begin{array}{c c c c c c c} v _ {0} & v _ {1} & v _ {2} & i _ {1} & i _ {2} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \end{array} \right) \tag {5.26}
$$

Another order for the components is as follows: $\{7\}, \{3\}, \{5\}, \{1\}, \{6\}, \{2\}, \{4\}$ . Its associated permutation is: $7 \rightarrow 1, 3 \rightarrow 2, 5 \rightarrow 3, 1 \rightarrow 4, 6 \rightarrow 5, 2 \rightarrow 6, 4 \rightarrow 7$ . And the matrix in this case is:

$$
B L T ^ {\prime} = \left( \begin{array}{c c c c c c c} v _ {2} & i _ {2} & v _ {c 2} ^ {\prime} & v _ {0} & v _ {1} & i _ {1} & v _ {c 1} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 1 \end{array} \right) [ 7 ] \tag {5.27}
$$

The next point is to study the information that EcosimPro generates for this example. To this end, a new library called SAMPLES will be created. Then a new source file called sample3 containing the equations of this example will be added.

The next code is compiled, then a default partition is created and an experiment is added. The file "SAMPLES.sample3.default.txt" in the autocode folder of the library (whose path is <EcosimPro installation folder>\USERLIBS\SAMPLES), Figure 5.21, contains a description of the model as seen by EcosimPro, whose variables are summarized in Table 5.3.

It should be noted that the explicit type variables have been solved in its equation. For example, variable $i1$ was solved in equation [2]; see Figure 5.21, Line 53.

Lines 30 to 39 declare the variables, their types, the initial values, the vectors they are stored in and the corresponding indices in said vectors.

Lines 49 to 55 show how EcosimPro has assigned causality. For example, the first equation corresponds to [1] and the variable solved is $\nu_{0}\{\mathrm{E}@\mathrm{v}0@\mathrm{a}\}$ ; the next one is [7] and the variable solved is $\nu_{2}\{\mathrm{E}@\mathrm{v}2@\mathrm{a}\}$ ; the third equation is [6] which has undergone an algebraic transformation, from $\nu_{0} = \nu_{1} + \nu_{c1}$ to $\nu_{1} = \nu_{0} - \nu_{c2} - \nu_{2}$ .

# Figure 5.20

Code for sample3.

```vba
COMPONENT sample3  
DATA  
REAL PI=3.14151926  
REAL R1=1000 UNITS "Ohm"  
REAL R2=1000 UNITS "Ohm"  
REAL C1=1e-6 UNITS "F"  
REAL C2=1e-6 UNITS "F"  
DECLS  
REAL v0 UNITS "V"  
REAL v1 UNITS "V"  
REAL v2 UNITS "V"  
REAL vc1 UNITS "V"  
REAL vc2 UNITS "V"  
REAL i1 UNITS "A"  
REAL i2 UNITS "A"  
CONTINUOUS  
v0 =5*sin(100*PI*TIME)  
v1 =R1*i1  
v2 =R2*i2  
vc1'=(i1-i2)/C1  
vc2' =i2/C2  
v0 =v1+vc1  
vc1=v2+vc2  
END COMPONENT 
```

# Figure 5.21

Variables and equations of sample3.

```txt
1 Number of boxes (coupled subsystems of equations): 0  
2 Number of linear boxes: 0  
3 Number of nonlinear boxes: 0  
4 Number of EXPLICIT variables: 5  
5 Number of DERIVATIVE variables: 2  
6 Number of ALGEBRAIC variables: 0  
7 EXPLICIT + DERIVATIVE + ALGEBRAIC variables: 7  
8 Number of BOUNDARY variables: 0  
9 Size of Jacobian matrix (DYNAMIC+ALGEBRAIC): 2x2  
10 Sparsity factor in Jacobian matrix (% of zeros): 0  
11 Default integration method: DASSL  
12 TYPE VARIABLE DATA CONSTANT  
13 REAL 9 5 0  
14 INTEGER 0 0 0  
15 STRING 0 0 0  
16 TABLE 0 0 0  
17  
18 GLOBAL FLAGS:  
19 Remove derivatives FALSE  
20  
21 BOUNDARIES:  
22 ## bounds 0  
23  
24 USER DATA TYPES:  
25 ##symsSizes 0 14  
26 TYPE NAME CNAME CINDEX  
27 MODEL VARIABLES:  
28 ###startsym  
29 NUM NAME UNITS EQUIV-TO TYPE MATH-TYPE INITIAL CNAME CINDEX LRANGE RRANGE  
30 1 C1 *** 1 REAL DATAVAR 1e-006 unkR 0 0  
31 2 C2 *** 2 REAL DATAVAR 1e-006 unkR 1 0 0  
32 3 PI *** 3 REAL DATAVAR 3.14151926 unkR 2 0 0  
33 4 R1 *** 4 REAL DATAVAR 1000 unkR 3 0 0  
34 5 R2 *** 5 REAL DATAVAR 1000 unkR 4 0 0  
35 6 i1 *** 6 REAL EXPLICIT NO unkR 5 0 0  
36 7 i2 *** 7 REAL EXPLICIT NO unkR 6 0 0  
37 8 v0 *** 8 REAL EXPLICIT NO unkR 7 0 0  
38 9 v1 *** 9 REAL EXPLICIT NO unkR 8 0 0  
39 10 v2 *** 10 REAL EXPLICIT NO unkR 9 0 0  
40 11 vc1 *** 11 REAL DYNAMIC NO dyn 0 0  
41 12 vc1' *** 12 REAL DERIVATIVE NO ldr 0 0  
42 13 vc2 *** 13 REAL DYNAMIC NO dyn, 1 0 0  
43 14 vc2' *** 14 REAL DERIVATIVE NO ldr, 1 0 0  
44  
45 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear,,'F' function  
46 SORTED EQUATIONS:  
47 sorted equations:  
48 ##eqts  
49 [1] v0 = . * sin(100. * PI * TIME) {E@vO@}  
50 [7] v2 = vc1 - vc2 {E@v2@}  
51 [6] v1 = v0 - vc2 - v2 {E@v1@}  
52 [2] i1 = v1 / R1 {E@i1@}  
53 [3] i2 = v2 / R2 {E@i2@}  
54 [4] vc1' = (i1 - i2) / C1 {E@vc1'}  
55 [5] vc2' = i2 / C2 {E@vc2'}  
56 #endeqts 
```

Table 5.3 Variables of the sample3 component.   

<table><tr><td>Variable</td><td>Type</td><td>Initial Value</td><td>Vector</td><td>Contents</td></tr><tr><td>C1</td><td>Datum</td><td>1e-6</td><td>unkR</td><td>0</td></tr><tr><td>C2</td><td>Datum</td><td>1e-6</td><td>unkR</td><td>1</td></tr><tr><td>PI</td><td>Datum</td><td>3.1415926</td><td>unkR</td><td>2</td></tr><tr><td>R1</td><td>Datum</td><td>1000</td><td>unkR</td><td>3</td></tr><tr><td>R2</td><td>Datum</td><td>1000</td><td>unkR</td><td>4</td></tr><tr><td>i1</td><td>Explicit</td><td></td><td>unkR</td><td>5</td></tr><tr><td>i2</td><td>Explicit</td><td></td><td>unkR</td><td>6</td></tr><tr><td>v0</td><td>Explicit</td><td></td><td>unkR</td><td>7</td></tr><tr><td>v1</td><td>Explicit</td><td></td><td>unkR</td><td>8</td></tr><tr><td>v2</td><td>Explicit</td><td></td><td>unkR</td><td>9</td></tr><tr><td>vc1</td><td>State</td><td></td><td>dyn</td><td>0</td></tr><tr><td>vc1&#x27;</td><td>Derivative</td><td></td><td>ldr</td><td>0</td></tr><tr><td>vc2</td><td>State</td><td></td><td>dyn</td><td>1</td></tr><tr><td>vc2&#x27;</td><td>Derivative</td><td></td><td>ldr</td><td>1</td></tr></table>

# 5.3

# Algebraic Loops

Up to now only systems in which the variables could be solved explicitly have been seen. The following are some examples of when this is not possible because of the existence of an algebraic loop, whether linear or non-linear.

# 5.3.1 Linear Loops

An example system is characterized by the set of equations:

$$
x ^ {\prime} = 8 \cdot \cos (2 \cdot P I \cdot T I M E) \quad [ 1 ]
$$

$$
u + v + x = T I M E \tag {5.28}
$$

$$
2 \cdot u - 7 \cdot v = 6 \tag {3}
$$

By forming a graph that associates equations with variables and applying rules 1 and 2 of Section 5.2.1, it can be seen that $x'$ can be paired with equation [1], but both $u$ and

$\nu$ cannot be assigned, as shown in Figure 5.22. Equations [2] and [3] along with variables $u$ and $\nu$ are said to form a loop.

Bipartite graph of Example 4.

![](images/71bb221b20062079ae5a20635a664463c9b8ab98d9a38b5be04d3d810b0471d1.jpg)  
Figure 5.22

EcosimPro detects the loops by using the incidence matrix. For the above example it is as follows:

$$
\left( \begin{array}{c c c} x & u & v \\ \framebox {1} & 0 & 0 \\ 1 & \framebox {1} & 1 \\ 0 & \framebox {1} & 1 \end{array} \right) \left[ \begin{array}{l} 1 \\ 2 \\ 3 \end{array} \right] \tag {5.29}
$$

It can be seen that it is a block lower diagonal. These blocks have been marked in boxes. EcosimPro detects that there is a loop because the block containing equations [2] and [3] has dimensions $2 \times 2$ .

To simulate this example the program creates a new source file called loop in the SAMPLES library. Then it codes the loop component as shown in the following list.

Code for loop.

![](images/1271e79923449aaf6c7c7349f04c55021055429a6d65b00c5df00985ee908fc9.jpg)  
Figure 5.23

To see the causality assigned by EcosimPro: it is compiled, a default partition and an experiment for loop1 are created, and then the file SAMPLES-loop.default.txt is edited in the autocode folder (see Figure 5.24).

Equation [3] in the block has undergone an algebraic manipulation and has been transformed into an equivalent equation in which $u$ has been solved. The loop in this example is linear.

To solve this loop, the program uses a matrix system which solves numerically at each integration step. The system for this example would be (Figure 5.25).

46 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear, 'F' function
47 SORTED EQUATIONS:
48 ###eqts
49 [1] $x^{\prime} = 8$ * cos(2. * PI * TIME) {E@x'@@}
50
51
52
53
54
55
56 LINEAR VARIABLES:
57 u
58 v
59
60 Equations:
61 [2] u + x + v = TIME {L@u@1}
62 [3] u = 3. + 3.5 * v {L@v@1}
63
64
65 END OF BOX 1
66
67 endEqts

Figure 5.24

Causality assigned by EcosimPro.

$$
\left( \begin{array}{c c} 1 & 1 \\ 1 & - 3, 5 \end{array} \right) \cdot \left( \begin{array}{c} u \\ v \end{array} \right) = \left( \begin{array}{c} T I M E - x \\ 3 \end{array} \right) [ 2 ]
$$

Figure 5.25

Matrix of the linear system.

# 5.3.2 Non-Linear Loops

Non-linear loops take more computing time to solve than linear ones. They also require more complex procedures to solve. This is shown in the following example.

Let the following system be non-linear:

$$
x ^ {\prime} + 8 x = 7 \quad [ 1 ]
$$

$$
3 e ^ {y} + 7 z = x \quad [ 2 ] \tag {5.30}
$$

$$
4 y + 8 e ^ {- z} = 1 \quad [ 3 ]
$$

To study the information generated by EcosimPro, create the file loopnl in the SAMPLES library, as shown in the following list:

```txt
COMPONENT loopnl  
DECLS  
REAL x  
REAL y  
REAL z  
CONTINUOUS  
x' + 8 * x = 7  
3 * exp(y) + 7 * z = x  
4 * y + 8 * exp(-z) = 1  
END COMPONENT 
```

Figure 5.26

Code for loopnl.

Once the partition and the experiment have been created and compiled, if the file SAMPLES-loopnl.default.txt (Figure 5.27) is observed in the autocode folder, it can be seen that:

Equations [2] and [3] form a non-linear loop.   
- In Equation [2] EcosimPro has solved the variable $y$ by means of algebraic manipulations.

- Equation [3] has been transformed into a residual equation, i.e. into an expression with the following form: $f(\text{variables}) = 0$ .

Figure 5.27

Equations for loopnl.

38 NUM NAME UNITS EQUIV-TO TYPE MATH-TYPE INITIAL CNAME CINDEX LRANGE RRANGE   
39 1 x""1 REAL DYNAMIC NO dyn 0 0 0   
40 2 x""2 REAL DERIVATIVE NO ldr 0 0 0   
41 3 y""3 REAL EXPLICIT NO unkR 0 0 0   
42 4 z""4 REAL ALGEBRAIC NO dyn 1 0 0   
43   
44   
45 Note 3: In equations 'E' means explicit, I' implicit, L' linear,'F' function   
46 SORTED EQUATIONS:   
47 ###eqts   
48 [1] $x^{\prime} = 7$ . -8. \* x {E@x@}   
49   
50   
51   
52 BOX 1 IS NONLINEAR   
53   
54 ALGEBRAICS:   
55   
56   
57   
58 Equations: [2] $y = \log ((x - 7.\ast z) / 3.)$ {E@y@1}   
59 [3] $0 = 4$ . \* y + 8. \* exp(-z) - (1) {I@z@1}   
60   
61   
62 END OF BOX 1   
63   
64 endEqts

How does EcosimPro calculate the values of variables $y$ and $z$ ? First it creates a function (called $f$ ) that receives $z$ as input (this variable is called the tearing variable or algebraic variable) and returns the value of the residue of Equation [3]. Then, using the Newton method, it finds the value of $z$ which cancels $f$ . In pseudocode it would be:

Figure 5.28

Pseudocode for Tearing Method.

```txt
FUNCTION f(z)  
    y = log((x - 7 * z) / 3)  
    residue = 4 * y + 8 * exp(-z) -1  
    RETURN residue  
END FUNCTION  
FUNTION Solve  
    z = initial value  
    WHILE solution not found DO  
        calculate a new z using Newton method applied to f  
    END WHILE  
END FUNCTION 
```

What advantages do the tearing variables have over the classical Newton method? When a tearing variable is selected, a non-linear system will be reduced, which to solve would have required applying Newton to a function of $R^2$ in $R^2$ , to a function of $R$ in $R$ .

# 5.3.3 Selection of Tearing Variables

In the following example, EcosimPro will select a single tearing variable and two residue equations.

```vba
COMPONENT loopn12  
DECLS  
REAL u  
REAL x  
REAL y  
REAL z  
CONTINUOUS  
u' + u = 6  
2 * x + 2 * y + cos(x + y) = TIME  
z + exp(y + z) = u  
x + exp(x + z) = 1  
END COMPONENT 
```

Figure 5.29

Code for loopn2.

Equations [2], [3] and [4] form a non-linear algebraic loop. EcosimPro selects $x$ and $y$ as tearing variables and equations [2] and [3] as residual equations, as shown in lines 60-62 in Figure 5.30. Equation [4] is used to calculate the value of $z$ .

```txt
46 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear, 'F' function  
47 SORTED EQUATIONS:  
48 ###eqts  
49 [1] u' = 6. - u {E@u'@}  
50  
51  
52  
53 BOX 1 IS NONLINEAR  
54  
55 ALGEBRAICS:  
56 x  
57 y  
58  
59 Equations:  
60 [2] 0 = 2. * x + 2. * y + cos(x + y) - (TIME) {I@x@1}  
61 [4] z = log(1. - x) - x {E@z@1}  
62 [3] 0 = z + exp(y + z) - (u) {I@y@1}  
63  
64  
65 END OF BOX 1  
66  
67 ###endEqts 
```

Figure 5.30

Equations for loopnl2.

If the system is one in which, for some mathematical reason, it would be convenient to select some tearing variables, and not those from the default partition, is there any way to tell EcosimPro which ones could be selected as the tearing variables? Fortunately, EcosimPro provides a wizard to help the user select variables that can be used for the tearing.

Other tearing variables can be selected as follows. Starting from the loopn12 example, select a new partition in the context menu, as shown in Figure 5.31. When this option has been selected, a wizard appears which asks the user to select the tearing variables. This is shown in Figure 5.32.

In the wizard, the field Boxes indicates the number of loops in the system. In Box, the user selects which loop he wants to change (in this example, as there is only one loop, it is not possible to select another one). In categories the user can select either Suggested, to show the variables suggested by EcosimPro, or Box Vars to show all the variables in the loop and select from these. In this example, Box Vars has been selected. For the tearing variables to be $x$ and $y$ , click on them and then click on the Select button (see Figure 5.33).

Figure 5.31

Selection of a new partition.

![](images/630ea02b497f3cc1b3713bde9c46811b77e1b105c388801e8a200ea74f914f37.jpg)  
Figure 5.32

Wizard for selection of tearing variables.

ALGEBRAICS WIZARD

A non-linear algebraic equation system (a non-linear box) has been detected. This wizard helps you to select the minimum set of algebras to solve this box.

![](images/1c3f00366c9df4d071d08d9707e1471cf778fff4ed69f7b631bf3272bf93da09.jpg)  
Figure 5.33

Selection of $x$ and $\gamma$ as tearing variables.

A non-linear algebraic equation system (a non-linear box) has been detected. This wizard helps you to select the minimum set of algebras to solve this box.

![](images/4c2704a8e703a5184d886b1d19e06dfc138f64126868a960363b77177f8df626.jpg)  
ALGEBRAICS WIZARD

Once they have been selected, click on the Next button to go on to the next window. This window shows a summary of the system information. Write the name of the new partition: MyPartition, as shown in Figure 5.34. Click on the Finish to close the wizard and to create the new partition.

To see how the equation will look, right-click on MyPartition and select View Mathematical Model and a page will be shown with the model information. In Box1 it can be seen that the tearing variables are $x$ and $y$ . Equations [4] and [2] are residual equations. Equation [3] is used to calculate $y$ (see Figure 5.35).

![](images/71ad2121cde8a4a92d370164f0e1343b166c7c3fd5bb29aae499e5500e347fc4.jpg)  
Figure 5.34

Last window of the tearing variables assistant.

BOX 1 IS NONLINEAR

![](images/158e65b2f7a53c668bd1354d4fdbd8657c5febf8107012de0c9f2ea1f770133c.jpg)  
Figure 5.35

Box1 Equations.

# Equations:

[4]0=x+exp(x+z）·{1}（@x@@1}   
[3]y=log(u·z）-z{E@y@@1}   
[2]0=2.x+x+2.y+cos(x+y）·（TIME）{@z@@1}

END OF BOX1

![](images/a8ab628c7ec8086b4a5b81d155813914814a79990b470b6761434e53e9fc197a.jpg)

# Singular Systems

It is not always possible to obtain block lower triangular matrices, as seen in the previous chapters. There are systems which must be transformed before it is possible to obtain such a matrix. In these cases some parts of these systems must be differentiated and written in BLT format. The Pantelides' Algorithm [Panta 1998] is used to detect these systems.

# 5.4.1 Index of a System

An important concept when studying a singular system is its index. It will be seen that in general all singular systems are characterized by an index of greater than 1.

Given a system modeled by means of a set of differential algebraic equations (known in the literature as DAEs) $f(x', x, y, t) = 0$ where $x$ represents a vector of state variables, $x'$ its derivatives, $y$ the algebraic variables and $t$ time. The index of the system is defined as the number of times that all or part of $f$ must be differentiated until it is converted into a system of ordinary differential equations (EDOs) (see [Petzold 1996]).

If the system is already modeled as an EDO it is not necessary to differentiate at all, and so its index is zero. Some DAE systems that can be found will have an index of 1. For example, the following DAE:

$$
x ^ {\prime} = \cos (2 \cdot \pi \cdot T I M E) \tag {5.31}
$$

$$
\gamma = x + p
$$

where $x$ is a state, $x'$ is its derivative, $y$ is an explicit variable and $p$ is a parameter. To calculate its index, the variables that must appear in the system of differential equations are those differentiated from the states and the explicit variables. In this case, only the second equation needs to be differentiated, replacing $x'$ by $\cos(2\cdot \pi \cdot \mathrm{TIME})$ .

$$
x ^ {\prime} = \cos (2 \cdot \pi \cdot T I M E) \tag {5.32}
$$

$$
\gamma^ {\prime} = \cos (2 \cdot \pi \cdot T I M E)
$$

Therefore this DAE has an index of 1.

It should be noted that a DAE that has as many unknown variables (differentiated from states plus algebraic variables) as equations, which can be written directly as a BLT, always has an index of 1.

# 5.4.2 Pantelides' Algorithm

Let there be a mass on which a force acts, such that the expression of its velocity is known; the equations would be:

$$
F = m \cdot a \tag {1}
$$

$$
v ^ {\prime} = a \tag {2}
$$

$$
x ^ {\prime} = v \tag {3}
$$

$$
\nu = 5 \cdot \sin (2 \cdot P I \cdot T I M E) [ 4 ] \tag {5.33}
$$

According to the classification in Section 5.1.1, the following can be distinguished among the variables:

- Constant: $PI$   
Data: $m$   
- Explicit: $F$ and $a$

States: $x$ and $\nu$   
Derivatives: $x^{\prime}$ and $\nu^{\prime}$   
- Independent: TIME

Its original incidence matrix is:

$$
\left( \begin{array}{c c c c} F & a & v ^ {\prime} & x ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{array} \right) \left[ \begin{array}{l} 1 ] \\ 2 ] \\ 3 ] \\ 4 ] \end{array} \right. \tag {5.34}
$$

It can be seen that Equation [4] has no variable assigned to it to calculate. Only state variables form part of the equation. Whenever a system has equations of this type it is a singular system. Its ordered incidence matrix is:

$$
\left( \begin{array}{c c c c} x ^ {\prime} & v ^ {\prime} & a & F \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 4 ] \\ [ 3 ] \\ [ 2 ] \\ [ 1 ] \end{array} \right] \tag {5.35}
$$

Equation [4] is in first place. The matrix formed is not a BLT, so the system as it stands cannot be solved. Analyzing the cause, it can be seen that the problem lies in considering that $\nu'$ is a variable to be solved by integration and so $\nu$ would be known at the end of each step of the integration algorithm. However, there is an expression that calculates $\nu$ : equation [4].

The solution to this problem was provided by Constantinos Pantelides by means of the algorithm that bears his name, which is as follows:

- Differentiate the singular equation.   
- Release one state variable per each singular equation. By releasing it is understood that a state variable becomes an explicit variable.   
- The derivative of the released variable becomes an explicit variable and thus is not integrated.   
- The final system will be formed by the initial equations and by the derivatives of the singular equations.

Applying Pantelides' Algorithm to the example, the derivative of the following has to be taken:

$$
v ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) [ 5 ] \tag {5.36}
$$

To decide if it is necessary to continue taking derivatives, a new system is built in which Equation [4] has been substituted by its derivative. If this new system can be written in BLT format, then it is not necessary to continue applying Pantelides' Algorithm.

The new system is made up of Equations [1], [2], [3] and [5]. Their original and ordered incidence matrices are:

$$
\left( \begin{array}{c c c c} F & a & x ^ {\prime} & v ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 \end{array} \right) \left[ \begin{array}{l} [ 1 ] \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \end{array} \right] \quad \left( \begin{array}{c c c c} x ^ {\prime} & v ^ {\prime} & a & F \\ \framebox {1} & 0 & 0 & 0 \\ \framebox {1} & 0 & 0 & 0 \\ 0 & \framebox {1} & 1 & 0 \\ 0 & \framebox {0} & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 5 ] \\ [ 3 ] \\ [ 2 ] \\ [ 1 ] \end{array} \right] \tag {5.46}
$$

The ordered incidence matrix has two blocks: the first one has dimensions $2 \times 1$ (two equations and a sole variable); this type of block (one with more equations than variables) is the cause of the singularity of the system. The second block has dimensions $2 \times 3$ .

As it was not possible to make a BLT matrix, the Pantelides Algorithm is applied again, differentiating the equations in the singular block, [3] and [5]:

$$
\begin{array}{l} x ^ {\prime \prime} = v ^ {\prime} (6) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) [ 7 ] (5.47) \\ \end{array}
$$

The new system will be formed by the following equations:

$$
\begin{array}{l} F = m \cdot a (1) \\ v ^ {\prime} = a (2) \\ x ^ {\prime \prime} = v ^ {\prime} (5.48) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) [ 7 ] \\ \end{array}
$$

Its ordered incidence matrix (with variables $F, a, \nu'$ and $x''$ ) is:

$$
\left( \begin{array}{c c c c} x ^ {\prime \prime} & v ^ {\prime} & a & F \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{array} \right) \tag {5.49}
$$

This matrix is a BLT. As it has been differentiated twice, the system has an index of 3. The final system will be formed by the initial equations along with the derivatives of the singular equations. There are therefore 3 added equations: [5], [6] y [7]. Equation [7] adds a new algebraic variable $x^{\prime \prime}$ . It is necessary to release a state variable from equations [3] and [4] and the only ones possible are $\nu$ and $x$ respectively.

$$
\begin{array}{l} F = m \cdot a (1) \\ v ^ {\prime} = a (2) \\ x ^ {\prime} = \nu (3) \\ x = 5 \cdot \sin (2 \cdot P I \cdot T I M E) (5.50) \\ x ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) (5) \\ x ^ {\prime \prime} = v ^ {\prime} (6) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) [ 7 ] \\ \end{array}
$$

the variables are classified as follows:

- Constant: $PI$   
Data: $m$   
- Explicit: $x^{\prime \prime},\nu$ and $\nu^\prime$

The original incidence matrices is:

$$
\left( \begin{array}{c c c c c c c} F & a & x & x ^ {\prime} & x ^ {\prime \prime} & \nu & \nu^ {\prime} \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \end{array} \right) \left[ \begin{array}{l} [ 1 ] \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \\ [ 5 ] \\ [ 6 ] \\ [ 7 ] \end{array} \right. \tag {5.51}
$$

and the ordered one

$$
\left( \begin{array}{c c c c c c c} x ^ {\prime \prime} & v ^ {\prime} & a & F & x ^ {\prime} & v & x \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.52}
$$

# 5.4.4

# Example of a Pendulum Using Cartesian Coordinates

A classic example of the index problem involves simulating a pendulum using Cartesian coordinates. Figure 5.36 shows the physical system. $T$ represents tension, $P$ weight, $L$ length and $m$ the mass.

The equations for this system are as follows:

$$
x ^ {\prime \prime} = \frac {T}{L \cdot m} \cdot x \tag {1}
$$

$$
y ^ {\prime \prime} = \frac {T}{L \cdot m} y - g \quad [ 2 ] \tag {5.53}
$$

$$
x ^ {2} + \gamma^ {2} = L ^ {2} \tag {3}
$$

Pendulum using Cartesian coordinates.

![](images/d3bd245553db328c0e87315687b995b906bcd28c67cb56a18eb985dafbbb0581.jpg)  
Figure 5.36

The classification of the variables is:

Data: $g$   
- Explicit: $T$   
- State: $x, x'$ , $y$ and $y'$   
Derivatives: $x^{\prime \prime}$ and $\gamma ''$

The original and ordered incidence matrices are:

$$
\left( \begin{array}{l l l} T & x ^ {\prime \prime} & y ^ {\prime \prime} \\ 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{array} \right) [ 1 ] \quad \left( \begin{array}{l l l} 0 & 0 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{array} \right) [ 3 ] \tag {5.54}
$$

It can be seen that Equation [3] is singular, so Pantelides' Algorithm is applied. After differentiating and simplifying, the equation becomes:

$$
x \cdot x ^ {\prime} + \gamma \cdot \gamma^ {\prime} = 0 [ 4 ] \tag {5.55}
$$

The new system is formed by substituting Equation [3] by Equation [4]. The original and ordered incidence matrices with respect to variables $T, x'''$ and $y'''$ are:

$$
\begin{array}{r} { \begin{array}{l l l l} {T} & {x ^ {\prime \prime}} & {y ^ {\prime \prime}} \\ {\left( \begin{array}{l l l} {1} & {1} & {0} \\ {1} & {0} & {1} \\ {0} & {0} & {0} \end{array} \right) [ 1 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 2 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 3 ]} \end{array} } & {\left( \begin{array}{l l l} {y ^ {\prime \prime}} & {x ^ {\prime \prime}} & {T} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 4 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 5 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 6 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 7 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 8 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 9 ]} \\ {\left( \begin{array}{l l l} {0} & {0} & {0} \\ {1} & {0} & {1} \\ {0} & {1} & {1} \end{array} \right) [ 1 0 ]} \\ {\left( \begin{array}{l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l l}\right)} \end{array} } \end{array}  \end{array}  \end{array}
$$

Again the system is singular and the equation that provides the singularity is [4]. Pantelides' Algorithm is applied to Equation [4]. Therefore:

$$
(x ^ {\prime}) ^ {2} + x \cdot x ^ {\prime \prime} + (y ^ {\prime}) ^ {2} + y \cdot y ^ {\prime \prime} = 0 \quad [ 5 ] \tag {5.57}
$$

The following system is obtained from the previous one, replacing Equation [4] by Equation [5]. The original and ordered incidence matrices are:

$$
\begin{array}{r} T \quad x ^ {\prime \prime} \quad y ^ {\prime \prime} \\ \left( \begin{array}{c c c} 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 0 & 0 \end{array} \right) [ 1 ] \\ [ 2 ] [ 4 ] \end{array}
$$

$$
\left( \begin{array}{c c c} y ^ {\prime \prime} & x ^ {\prime \prime} & T \\ 0 & 0 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{array} \right) [ 4 ] \tag {5.58}
$$

The ordered matrix of this system is now in BLT format. Therefore the final system will be made up of Equations [1] to [5].

$$
x ^ {\prime \prime} = \frac {T}{L \cdot m} \cdot x \tag {1}
$$

$$
y ^ {\prime \prime} = \frac {T}{L \cdot m} y - g \tag {5.59}
$$

$$
x ^ {2} + y ^ {2} = L ^ {2} \tag {3}
$$

$$
x \cdot x ^ {\prime} + y \cdot y ^ {\prime} = 0 \tag {4}
$$

$$
(x ^ {\prime}) ^ {2} + x \cdot x ^ {\prime \prime} + (y ^ {\prime}) ^ {2} + y \cdot y ^ {\prime \prime} = 0 \quad [ 5 ]
$$

Two state variables of the singular equations [3] and [4] have to be released. Thinking about the initial conditions that the system will have, it would seem to be convenient to select the variable $y$ , because this variable indicates where the pendulum starts. It is also worthwhile to indicate the initial speed of the pendulum, normally 0, and so $x'$ is selected as the other state variable. The variables to be released are $x$ and $y'$ . The classification of the variables is as follows:

Data: $m,L$ and $g$   
- Explicit: $T, x$ and $\gamma'$   
- State: ${x}^{\prime }$ and $\gamma$   
Derivatives: $x^{\prime \prime}$ and $\gamma ''$

The original and ordered matrices of this system are respectively as follows:

$$
\left( \begin{array}{c c c c c} T & x & x ^ {\prime \prime} & y ^ {\prime} & y ^ {\prime \prime} \\ 1 & 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 1 ] \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \\ [ 5 ] \end{array} \right] \quad \left( \begin{array}{c c c c c} \framebox {1} & 0 & 0 & 0 & 0 \\ 1 & \framebox {1} & 0 & 0 & 0 \\ 0 & 1 & \framebox {1} & 0 & 1 \\ 0 & 1 & \framebox {1} & 1 & 0 \\ 1 & 0 & \framebox {0} & 0 & 1 \end{array} \right) \left[ \begin{array}{l} [ 3 ] \\ [ 4 ] \\ [ 2 ] \\ [ 5 ] \\ [ 1 ] \end{array} \right] \tag {5.60}
$$

The ordered matrix is in BLT format. Equations [2], [5] and [1] form an algebraic loop where variables $x^{\prime \prime \prime}, y^{\prime \prime}, T$ are solved.

How is EcosimPro told which variables to release? A goad example can be seen by the pendulum simulation:

# Figure 5.37

Code for pendulum.

![](images/b764dc9f9b6c1cc5fb8f9521f668ad34234baaccd4a22dffdc10cf0d92b11a44.jpg)

A new partition will be created using the context menu and selecting the option New Partition.... The dialogue box shown in Figure 5.38 appears:

# Figure 5.38

Wizard for selection of variables to be released.

![](images/58c3230ad0878424748026347e46f9f841406d77900316a40f88f3224f4d63e4.jpg)

# Figure 5.39

$x$ and $y^\prime$ have been selected as the variables to be released..

![](images/6faab000cb06061cbd0f41bd786f13a7c423a8576b4822f4ca71128022f58966.jpg)

The variables to be released are selected in the left-hand panel and the state variables are selected in the right-hand panel. Therefore, $x$ and $y'$ should appear on the left, and $x'$ and $y$ should appear on the right. See Figure 5.39.

Now select Next and write the name assigned to the partition: MyPartition and the result is shown in Figure 5.40. Now click on Finish and the partition should be created.

![](images/aeec484f3c66d7bff58a75607c318ebf4850073d0ac2c77a66fc83c24adef928.jpg)  
Figure 5.40 Last window in the wizard.

Experiment 1 is now created with initial conditions: $x = 0.70710678$ , $y = -0.70710678$ $yx' = 0$ . Thus the pendulum is assigned consistent initial conditions, as $x^2 + y^2 = L^2$ must be complied with. In this way when $x$ is set to 0.70710678, there can only be two possible values for $y$ : $-0.70710678$ $y + 0.70710678$ , which correspond to the two positions of the pendulum. The first option has been selected because the system calculates $y'$ based on the equation $x \cdot x' + y \cdot y' = 0$ , and solves it.

$$
y ^ {\prime} = - \frac {x \cdot x ^ {\prime}}{y} \tag {5.61}
$$

This avoids division by zero.

If the other position $(y = 0.70710678$ , over the line $y = 0$ ) is selected, when the ball is falling, it will pass through the $y = 0$ line, resulting in division by zero, so the simulation will be aborted.

How did EcosimPro resolve the partition? In the simulation menu, right-click on View Mathematical Model, and the results shown in Figure 5.41 appear. The variables used in the model can be seen. The variables with DATAVAR are data and are shown in the MATH-TYPE column. The EXPLICIT variables are explicit and to calculate them an equation in the form "variable = expression" is used. The variables with DYNAMIC are state variables. The derivatives are variables in the form DERIVATIVE and lastly ALGEBRAIC are implicit algebraic variables.

Observing the equations in Figure 5.42, the first one to be solved is Equation [1] created by EcosimPro to enter an internal variable $x'$ . The value of $x$ is found next by means of the residual equation [5].

# Figure 5.41

View of the variables of the pendulum.

VARIABLES:   

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>L</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>1.</td><td></td><td></td></tr><tr><td>2</td><td>T</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>3</td><td>g</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>9.81</td><td></td><td></td></tr><tr><td>4</td><td>m</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>1.</td><td></td><td></td></tr><tr><td>5</td><td>x</td><td></td><td></td><td>REAL</td><td>ALGEBRAIC</td><td>0.707106781186548</td><td></td><td></td></tr><tr><td>6</td><td>x&#x27;</td><td></td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>7</td><td>x&#x27;&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>8</td><td>y</td><td></td><td></td><td>REAL</td><td>DYNAMIC</td><td>-0.707106781186548</td><td></td><td></td></tr><tr><td>9</td><td>y&#x27;</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>10</td><td>y&#x27;&#x27;</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr></table>

# Figure 5.42

Equation for calculating $x$

###eqts

$$
[ 1 ] x ^ {\prime} = x ^ {\prime} \{E @ x ^ {\prime}, @ @ \}
$$

BOX 1 IS NONLINEAR

<table><tr><td>ALGEBRAICS</td><td>UNITS</td><td>DESCRIPTION</td><td>INITIAL</td></tr><tr><td>X</td><td></td><td></td><td>0.707106781186548</td></tr></table>

# Equations:

$$
[ 5 ] 0 = x ^ {* *} 2. + y ^ {* *} 2. - (L ^ {* *} 2.) \{1 @ x @ @ 1 \}
$$

END OF BOX1

EcosimPro then solves Equation [6], where it calculates $y'$ . It issues a warning again that variable $y$ is dividing, so in order not to divide by zero, the pendulum cannot cross the $x$ -axis. It also uses Equation [2] to calculate the internal variable $y'$ . Lastly it uses block 2, which is linear, where it calculates variables $T$ , $x''$ and $y''$ (Figure 5.43).

# Figure 5.43

Equations that solve $\gamma^{\prime},T,x^{\prime \prime},\gamma^{\prime \prime}$

$$
\begin{array}{l} [ 6 ] y ^ {\prime} = - \left(2. ^ {*} x ^ {*} x ^ {\prime}\right) / \left(2. ^ {*} y\right) \{E @ y ^ {\prime} @ @ \} \\ [ 2 ] y ^ {\prime} = y ^ {\prime} \{E @ y ^ {\prime}. @ @ \} \\ \end{array}
$$

BOX 2 IS LINEAR

<table><tr><td>LINEAR VARIABLES</td><td>UNITS</td><td>DESCRIPTION</td></tr><tr><td>I</td><td></td><td></td></tr><tr><td>x&quot;</td><td></td><td>Derivative of variable x&#x27;</td></tr><tr><td>y&quot;</td><td></td><td>Derivative of variable y&#x27;</td></tr></table>

# Equations:

$$
\begin{array}{l} [ 3 ] x ^ {\prime \prime} = - T ^ {\prime \prime} x / (m ^ {\prime \prime} L) \{L @ T @ @ 2 \} \\ [ 7 ] 2. ^ {\prime} x ^ {\prime \prime} x ^ {\prime} + 2. ^ {\prime \prime} x ^ {\prime \prime} x ^ {\prime \prime} + 2. ^ {\prime \prime} y ^ {\prime \prime} y ^ {\prime} + 2. ^ {\prime \prime} y ^ {\prime \prime} y ^ {\prime \prime} = 0 (L @ x ^ {\prime \prime} @ @ 2) \\ [ 4 ] y ^ {n} = \cdot T ^ {*} y / (m ^ {*} L) \cdot g \{L @ y ^ {n} @ @ 2 \} \\ \end{array}
$$

Block 2 is solved mathematically by the system in the following way:

$$
\left( \begin{array}{c c c} \frac {x}{m L} & 1 & 0 \\ 0 & 2 x & 2 y \\ \frac {\gamma}{m L} & 0 & 1 \end{array} \right) \cdot \left( \begin{array}{c} T \\ x ^ {\prime \prime} \\ y ^ {\prime \prime} \end{array} \right) = \left( \begin{array}{c} 0 \\ - 2 x ^ {\prime} - 2 y ^ {\prime} \\ - g \end{array} \right) \tag {5.62}
$$

5.5

# Handling of Events

As seen in Chapter 2, one of EcosimPro's strengths is its handling of events. That chapter described the syntax of the different expressions that allows this. This chapter will describe how EcosimPro handles events internally.

The following example will be used: "A ball bounces between two walls. Every time the ball hits a wall an event happens that changes the direction of the velocity". The code is as follows:

```sql
COMPONENT rebound  
DATA  
-- Walls Limits  
REAL x0=0 UNITS "m"  
REAL x1=5 UNITS "m"  
DECLS  
-- Position and speed  
REAL x UNITS "m"  
REAL v UNITS "m/s"  
DISCRETE  
--When the ball collides with any wall  
--change speed (rebound)  
WHEN (x<x0 OR x>x1) THEN  
v=-v  
END WHEN  
CONTINUOUS  
--Equation  
x'=v  
END COMPONENT 
```

Figure 5.44

Code for rebound.

Constants $x0$ and $x1$ define the limits of the bounce to the left and to the right, respectively. Section Discrete defines the conditions of the bounce. The ball bounces with $x0$ or with $x1$ . When the bounce happens, the equation $\nu = -\nu$ causes the direction of the velocity to change. When an experiment is simulated, the initial value of $x$ has to be within the two walls, as shown by the following code:

# Figure 5.45

Experiment for rebound.

```txt
EXPERIMENT exp1 ON rebound.default  
DECLS  
INIT  
    v = 2.5  
    x = 1  
BOUNDS  
BODY  
    REPORT_TABLE("reportAll", "*")  
    TIME = 0  
    TSTOP = 15  
    CINT = 0.1  
    INTEG()  
END EXPERIMENT 
```

After running the simulation, the graph obtained is shown in Figure 5.46.

# Figure 5.46

Simulation of the bounce.

![](images/ab7019a0b7b3e5bbd58546b882215a74de6bdd6a63395ca758d911a4fe81a9f8.jpg)

To analyze the information generated by EcosimPro, select the option View Mathematical Model. Figure 5.47 shows the variables in the model, their type (TYPE), and the type considered from the point of view of the simulation (MATH-TYPE).

# Figure 5.47

Description of the variables in the bouncing example.

VARIABLES:   

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>v</td><td>m/s</td><td></td><td>REAL</td><td>DISCRETE</td><td></td><td></td><td></td></tr><tr><td>2</td><td>x</td><td>m</td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>3</td><td>x&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>4</td><td>x0</td><td>m</td><td></td><td>REAL</td><td>DATAVAR</td><td>0.</td><td></td><td></td></tr><tr><td>5</td><td>x1</td><td>m</td><td></td><td>REAL</td><td>DATAVAR</td><td>5.</td><td></td><td></td></tr></table>

Figure 5.48 shows the information considered by EcosimPro on events.

# Figure 5.48

Information on events.

DISCRETE STATEMENTS:

WHEN $(x\times 1)$ THEN $v = -v$ END WHEN

Lastly, Figure 5.49 shows the model equations in the partition created by default. There is only one explicit type equation (Equation [1]) where the variable $x'$ is calculated.

# SORTED EQUATIONS:

eeee

[1]x' = v{E@x'@}

Terminology for Equations/Variable matrix:

X: Variable used in equation

E: Explicit variable

A:Algebraic variable

L: Variable solved linearly

0: Calculated as output of a function orSEQUENTIAL block

NOTE: Some internal equations are not presented (typically with variables ended in "..."

# Figure 5.49

Equations in the model.

![](images/ab9fd3a9033d0270a2c445060892147e95c19b2afb39830f7b8c4440709d4531.jpg)

# Figure 5.50

Event handling algorithm.

How does EcosimPro detect that an event has happened? Using the example in this section, EcosimPro associates to each condition a control variable called $ev$ , so that for $x < x0$ , it creates the equation $ev = x - x0$ . While the ball is between the two walls, $ev$ is positive. When the ball crosses the wall at position $x0$ , $ev$ will be negative and so EcosimPro will detect that an event has happened by looking at the sign of $ev$ ; if it has changed from + to - an event has occurred.

Once an event has been initiated, the next step is to determine the exact moment at which the crossing of the $xO$ wall took place; to do this a root search algorithm is used until the root is found (value of TIME) with a given precision.

![](images/390895d95fc614200d64be879695a72e8517764bb69b4499e74226d803c3b48c.jpg)

# Numerical Methods

Usually, simulation systems have systems of equations that have to be solved in a short time. At other times it is not possible to find the exact solution. Both problems can be solved by using numerical methods.

# 5.6.1 Solving Linear Systems: LU Method

In order to solve a system in the form $Ax = b$ , where $A$ is a square matrix with dimension $N \times N$ , and where $x$ and $b$ are column matrices with dimension $N \times 1$ , Ecosim-Pro uses the LU factorization method. This method consists of writing the matrix $A$ as the product of the two matrices $L$ and $U$ , where $L$ is the lower diagonal with all the diagonal filled with 1's and where $U$ is the upper diagonal. Once this breakdown has been done, the starting system is solved as follows:

$$
\begin{array}{l} L _ {Y} = b \quad [ 1 ] \tag {5.63} \\ U x = y [ 2 ] \\ \end{array}
$$

This will be shown by means of an example. Let the system be as follows:

$$
\left( \begin{array}{r r r} 1 & 1 & 2 \\ 2 & - 1 & 2 \\ - 1 & - 2 & 4 \end{array} \right) \left( \begin{array}{l} x _ {1} \\ x _ {2} \\ x _ {3} \end{array} \right) = \left( \begin{array}{l} 4 \\ 1 \\ - 3 \end{array} \right) \tag {5.64}
$$

First, EcosimPro calculates the LU factorization of the $3 \times 3$ matrix, using the Gauss elimination method: $a_{11}$ is selected as the pivot to make zeros under it in the first column. Multiplying the first row by $c_{21} = 2$ and subtracting it from the second row, the element at $a_{21}$ becomes zero. If the process is repeated for $a_{31}$ , then $c_{22} = -1$ . The matrix is now as follows:

$$
A ^ {\prime} = \left( \begin{array}{r r r} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & - 1 & 6 \end{array} \right) \tag {5.65}
$$

To make $a_{32}$ zero, select $a_{22}$ as pivot and then $c_{32} = 1 / 3$ . Therefore the matrix is now as follows:

$$
A ^ {\prime \prime} = \left( \begin{array}{c c c} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & 0 & \frac {2 0}{3} \end{array} \right) \tag {5.66}
$$

At this point the calculation of $L$ and $U$ is straightforward:

$$
L = \left( \begin{array}{c c c} 1 & 0 & 0 \\ c _ {2 1} & 1 & 0 \\ c _ {3 1} & c _ {3 2} & 1 \end{array} \right) \quad \text {a n d} \quad U = A ^ {\prime \prime} \tag {5.67}
$$

To solve the starting system, the following two are used:

$$
\left( \begin{array}{c c c} 1 & 0 & 0 \\ 2 & 1 & 0 \\ - 1 & \frac {1}{3} & 1 \end{array} \right) \cdot \left( \begin{array}{c} y _ {1} \\ y _ {2} \\ y _ {3} \end{array} \right) = \left( \begin{array}{c} 4 \\ 1 \\ - 3 \end{array} \right)
$$

(5.68)

$$
\left( \begin{array}{c c c} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & 0 & \frac {2 0}{3} \end{array} \right) \cdot \left( \begin{array}{c} x _ {1} \\ x _ {2} \\ x _ {3} \end{array} \right) = \left( \begin{array}{c} y _ {1} \\ y _ {2} \\ y _ {3} \end{array} \right)
$$

The first system gives $\gamma_{1} = 4, \gamma_{2} = -7$ and $\gamma_{3} = 10 / 3$ . Substituting the values of $y$ in the second system gives the values for $x: x_{1} = 1, x_{2} = 2, x_{3} = 1 / 2$ .

The following program contains the code for simulating this in EcosimPro:

```txt
COMPONENT lu DATA -- matrix coefficients REAL a[3,3]={{1,1,2},{2,-1,2},{-1,-2,4}} REAL b[3]={{4,1,-3}} DECLS --variables to be calculated REAL x[3] CONTINUOUS EXPAND (i IN 1,3) b[i]=SUM(j IN 1,3; a[i,j]*x[j]) END COMPONENT 
```

Figure 5.51

Code for $lu$ .

The $a$ variable is a $3 \times 3$ matrix which holds the coefficients of the unknown $x$ 's. The variable $b$ is a $3 \times 1$ matrix which holds the independent terms of the equations. The EXPAND clause expands the expression on the right for the values from $i = 1$ to $i = 3$ . SUM sums up from $j = 1$ to $j = 3$ in the expression $a[i,j] \cdot x[j]$ . In this case, the above is equivalent to:

$$
b [ 1 ] = a [ 1, 1 ] \cdot x [ 1 ] + a [ 1, 2 ] \cdot x [ 2 ] + a [ 1, 3 ] \cdot x [ 3 ]
$$

$$
b [ 2 ] = a [ 2, 1 ] \cdot x [ 1 ] + a [ 2, 2 ] \cdot x [ 2 ] + a [ 2, 3 ] \cdot x [ 3 ] \tag {5.69}
$$

$$
b [ 3 ] = a [ 3, 1 ] \cdot x [ 1 ] + a [ 3, 2 ] \cdot x [ 2 ] + a [ 3, 3 ] \cdot x [ 3 ]
$$

As this system does not require integration, the experiment is as follows:

```txt
EXPERIMENT exp1 ON lu.default
DECLS
INIT
BOUNDS
BODY
REPORT_TABLE("reportAll","*")
TIME = 0
STEADY()
WRITE ("x[1] = %f\n", x[1])
WRITE ("x[2] = %f\n", x[2])
WRITE ("x[3] = %f\n", x[3])
END EXPERIMENT 
```

Figure 5.52

Code for experiment exp1 of lu.

With STEADY(), solves the equations system. WRITE writes a string to the screen with format printf() in C language. Figure 5.53 shows the output in the experiment tab after clicking on

![](images/764bf0b32e9b9957dfbdb9b870b8260d7635618cb12ce2d75be08119884ade74.jpg)

"simulate experiment (F5)".

On-screen output of the simulation.

![](images/404e3dd8fd37cec046266057b9e5c664a87c8373062d77c977824529f2742447.jpg)  
Figure 5.53

# 5.6.2 Solving Non-Linear Systems: Newton Method

The Newton method, also known as the Newton-Raphson method, is the most widely used for solving non-linear equations and is the one used by EcosimPro. It is an iterative method that uses a prior point to calculate the next one. For functions with one variable, the Newton method has the following form:

$$
x _ {n + 1} = x _ {n} - \frac {f (x _ {n})}{f ^ {\prime} (x _ {n})} \tag {5.70}
$$

Where: $f$ is a real function of a real variable, $f'$ is its derivative, $x_{n}$ is the $n^{\text{th}}$ term of approximation and $x_{n+1}$ is the next one. The equation solved is $f(x) = 0$ .

The geometrical interpretation of the model is straight-forward: EcosimPro calculates the intersection point of the tangent to the function $f$ at the point $x_{n}$ with the $x$ -axis. This intersection point is $x_{n + 1}$ , as shown in Figure 5.54.

Geometrical interpretation of the Newton method.

![](images/773d681ac2664764509eadd1ab41cf65e8e0aeb1bccc1be3daf0f7d6aefd983f.jpg)  
Figure 5.54

An example is to solve the equation $x = \cos(x)$ , taking $f(x) = x - \cos(x)$ , from which $f'(x) = 1 + \sin(x)$ . If the initial point is $x_0 = 0$ , after iterating, the values shown in the following table are obtained using the method applied to the function $f$ :

Table 5.4 Newton's method applied to $f\left( x\right)$ .   

<table><tr><td>n</td><td>xn</td><td>e = |xn+1 - xn|</td><td>f(xn)</td></tr><tr><td>0</td><td>0</td><td></td><td>-1</td></tr><tr><td>1</td><td>1</td><td>1</td><td>0.45969769</td></tr><tr><td>2</td><td>0.750363868</td><td>0.24963613</td><td>0.01892307</td></tr><tr><td>3</td><td>0.739112891</td><td>0.01125098</td><td>4.6456E-05</td></tr><tr><td>4</td><td>0.739085133</td><td>2.7758E-05</td><td>2.8472E-10</td></tr><tr><td>5</td><td>0.739085133</td><td>1.7012E-10</td><td>0</td></tr></table>

The solution is $x_{5} = 0.73905133$ . It can be seen that the method, when it converges, calculates the solution in very few steps.

If $f$ is a function of $R^k \to R^k$ , then to solve the vectorial equation $f(x) = 0$ , the Newton method is used for functions of $k$ variables which takes the form:

$$
x _ {n + 1} = x _ {n} - J ^ {- 1} \left(x _ {n}\right) \cdot f \left(x _ {n}\right) \tag {5.71}
$$

where $J$ is the Jacobian matrix of $f$ . Note: a Jacobian matrix is formed by the partial derivatives of $f$ with respect to its variables. $x_{n}$ and $x_{n + 1}$ are vectors with $k$ dimensions.

The Newton method is applied to solve the system in non-linear equations:

$$
x ^ {2} + y ^ {2} = 1 \tag {5.72}
$$

$$
x - 3 y = 0
$$

Based on the above equations, the function $f$ is constructed: $\mathrm{R}^2 \to \mathrm{R}^2$ , defined as:

$$
f (x, y) = \left( \begin{array}{c} x ^ {2} + y ^ {2} - 1 \\ x - 3 y \end{array} \right) \tag {5.73}
$$

Its Jacobian matrix is:

$$
J = \left( \begin{array}{l l} \frac {\partial f _ {1}}{\partial x} & \frac {\partial f _ {1}}{\partial \gamma} \\ \frac {\partial f _ {2}}{\partial x} & \frac {\partial f _ {2}}{\partial \gamma} \end{array} \right) = \left( \begin{array}{c c} 2 x & 2 \gamma \\ 1 & - 3 \end{array} \right) \tag {5.74}
$$

The inverse is:

$$
J ^ {- 1} = \left( \begin{array}{c c} \frac {3}{6 x + 2 y} & \frac {2 y}{6 x + 2 y} \\ \frac {1}{6 x + 2 y} & \frac {- 2 x}{6 x + 2 y} \end{array} \right) \tag {5.75}
$$

The Newton method applied to this function gives:

$$
\left( \begin{array}{l} x _ {n + 1} \\ \gamma_ {n + 1} \end{array} \right) = \left( \begin{array}{l} x _ {n} \\ \gamma_ {n} \end{array} \right) - \left( \begin{array}{c c} \frac {3}{6 x _ {n} + 2 \gamma_ {n}} & \frac {2 \gamma_ {n}}{6 x _ {n} + 2 \gamma_ {n}} \\ \frac {1}{6 x _ {n} + 2 \gamma_ {n}} & \frac {- 2 x _ {n}}{6 x _ {n} + 2 \gamma_ {n}} \end{array} \right). \left( \begin{array}{l} x _ {n} ^ {2} + \gamma_ {n} ^ {2} - 1 \\ x _ {n} - 3 \gamma_ {n} \end{array} \right) \tag {5.76}
$$

The following table shows the values of the iterations:

Table 5.5 Newton's method applied to $f\left( {x,y}\right)$ .   

<table><tr><td>n</td><td>xn</td><td>yn</td><td>e = | (xn+1, yn+1) - (xn, yn) |</td><td>f1(xn, yn)</td><td>f2(xn, yn)</td></tr><tr><td>0</td><td>0.5</td><td>0.1</td><td></td><td>-0.74</td><td>0.2</td></tr><tr><td>1</td><td>1.18125</td><td>0.39375</td><td>0.741883161</td><td>0.55039063</td><td>0.55039063</td></tr><tr><td>2</td><td>0.97157738</td><td>0.32385913</td><td>0.221014346</td><td>0.04884734</td><td>0.04884734</td></tr><tr><td>3</td><td>0.94895303</td><td>0.31631768</td><td>0.023848155</td><td>0.00056873</td><td>0.00056873</td></tr><tr><td>4</td><td>0.94868334</td><td>0.31622778</td><td>0.000284286</td><td>8.0819E-08</td><td>8.0819E-08</td></tr><tr><td>5</td><td>0.9486833</td><td>0.31622777</td><td>4.04094E-08</td><td>0.00000000</td><td>0.00000000</td></tr></table>

The solution of the system is $x_{5} = 0.9486833$ , $y_{5} = 0.31622777$ .

Usually variants of the Newton method are used so as not to have to calculate $J^{-1}$ . For example, $J(x_{n})$ ( $x_{n+1} - x_{n}$ ) = $F(x_{n})$ is solved by means of an LU factorization. In addition, it is normally quite costly to calculate the Jacobian at each point, so if possible its value is held between iterations.

For example, if it is taken $x_0' = x_3$ and $y_0' = y_3$ , and keep the Jacobian in the example constant, the result is:

Table 5.6 Newton's method variation applied to $f\left( {x,y}\right)$ .   

<table><tr><td>n</td><td>xn</td><td>yn</td><td>e = | (xn+1, yn+1) - (xn, yn) |</td><td>f1(xn, yn)</td><td>f2(xn, yn)</td></tr><tr><td>0</td><td>0.94895303</td><td>0.31631768</td><td></td><td>0.00056873</td><td>-1E-08</td></tr><tr><td>1</td><td>0.94868334</td><td>0.31622778</td><td>0.000284281</td><td>8.4612E-08</td><td>-1.8E-08</td></tr><tr><td>2</td><td>0.9486833</td><td>0.31622778</td><td>3.91443E-08</td><td>6.8546E-09</td><td>-3.24E-08</td></tr></table>

In conclusion, it can be seen that similar results were obtained with much less calculation effort. Obviously, the program has to stop using the Jacobian when the error starts to grow instead of diminish.

The Achilles' heel of the Newton method is that the starting point of the algorithm must be close to the solution, or else it cannot be guaranteed that the method will converge.

The following code contains the simulation of this system.

```txt
COMPONENT newton  
DECLS -- variables to be calculated  
REAL x  
REAL y  
CONTINUOUS  
x**2 + y**2 - 1 = 0  
x - 3 * y = 0  
END COMPONENT 
```

Figure 5.55

Code for Newton.

As in the previous chapter, integration is not necessary. The code for the experiment is:

```txt
EXPERIMENT expl ON newton.default
DECLS
INIT
-- Initial values for algebraic variables
y = 0.1
x = 0.5
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
STEADY()
WRITE ("x = %f\n", x)
WRITE ("y = %f\n", y)
END EXPERIMENT 
```

Code for experiment ex.1 of Newton.

The two values of variables $x$ and $y$ are shown in the experiment tab of the output window. EcosimPro uses a more sophisticated Newton-Raphson algorithm valid for solving complex systems.

![](images/9275afdefde825042daf40aa7f4b7138753d6a836d63eb11376bfc86acdc5b4d.jpg)  
Figure 5.56

# Integration Methods in Ecosimpro

The most commonly used integration methods in EcosimPro are the following: Runge-Kutta Order 4 (abbreviated to RK4) and DASSL. DASSL is the default integration method, but any other method can be selected by means of the variable IMETHOD, assigning it the name of the integration method.

The purpose of an integration method is as follows: given an initial value problem, it calculates an approximation to the solution in a number of points, in such a way that the function is sufficiently well determined for the study in question. For example, using the following ordinary differential equation (ODE):

$$
\begin{array}{l} \gamma^ {\prime} = f (t, \gamma) \\ \gamma (t _ {0}) = \gamma_ {0} \\ \end{array}
$$

(5.77)

A numerical integration method returns a series of tuples $\{(t_i, \gamma(t_i))\}$ which are an approximation to the real solution of the ODE at $t = t_i$ . The difference $t_{i+1} - t_i$ is known as an integration step and is usually represented as $h_{i+1}$ . Integration methods can be classified as follows:

- Constant step, if $h_i$ always takes the same value, in which case $t_i = i \cdot h + t_0$ .   
- Variable step, if $h_i$ is not constant.

# 5.7.1 Runge-Kutta Methods

The classic method for solving ODEs is Runge-Kutta (or RK). This method is used in an ODE as follows:

$$
\gamma^ {\prime} = f (t, \gamma) \tag {5.78}
$$

$$
\gamma (t _ {0}) = \gamma_ {0}
$$

The 2nd order RK formula can now be deduced by approximating $\gamma (t_{i + 1})$ by means of a sum of values of $f$ . This is done by developing $\gamma (t_{i + 1})$ by using Taylor in an environment of $t_i$ :

$$
\gamma \left(t _ {i + 1}\right) = \gamma \left(t _ {i}\right) + \gamma^ {\prime} \left(t _ {i}\right) \cdot h _ {i} + \frac {1}{2} \gamma^ {\prime \prime} \left(t _ {i}\right) h _ {i} ^ {2} + \frac {1}{3 !} \gamma^ {\prime \prime \prime} (e) h _ {i} ^ {3} \tag {5.79}
$$

where:

- $t_{i + 1} = t_i + h$   
- $e$ is a number in the interval $\left( {{t}_{i},{t}_{i + 1}}\right)$ .   
- The local error is in $O(h^3)$ . When the global error is integrated it will be on the order of $O(h^2)$ .

Differentiating (5.78) with respect to $t$ , yields:

$$
\gamma^ {\prime \prime} = \frac {\partial f}{\partial t} + \frac {\partial f}{\partial y} \cdot \gamma^ {\prime} = \frac {\partial f}{\partial t} + \frac {\partial f}{\partial y} \cdot f \tag {5.80}
$$

Substituting $t$ by $t_{\mathrm{i}}$ in (5.78) and (5.80) and these expressions in [3], yields:

$$
\gamma \left(t _ {i + 1}\right) = \gamma \left(t _ {i}\right) + f \left(t _ {i}, \gamma_ {i}\right) \cdot h _ {i} + \frac {1}{2} \left\{\frac {\partial f}{\partial t} \left(t _ {i}, \gamma_ {i}\right) + \frac {\partial f}{\partial \gamma} \left(t _ {i}, \gamma_ {i}\right) \cdot f \left(t _ {i}, \gamma_ {i}\right) \right\} h _ {i} ^ {2} + \frac {1}{3 !} \gamma^ {\prime \prime \prime} (e) h _ {i} ^ {3} \tag {5.81}
$$

The method consists of approximating the factors of $h_i$ and $h_i^2$ by using an expression that is easier to calculate. To this end, the following expression is considered:

$$
p \cdot f (t _ {i}, \gamma_ {i}) + q \cdot f (t _ {i} + a, \gamma_ {i} + b) \tag {5.82}
$$

Developed at the point $(t_i,$ and $\gamma_{i})$ using Taylor, and taking only the linear factor, it results in:

$$
p \cdot f \left(t _ {i}, y _ {i}\right) + q \cdot f \left(t _ {i} + a, y _ {i} + b\right) = p \cdot f \left(t _ {i}, y _ {i}\right) + \dot {q} \left\{f \left(t _ {i}, y _ {i}\right) + \frac {\partial f}{\partial t} \left(t _ {i}, y _ {i}\right) \cdot a + \frac {\partial f}{\partial y} \left(t _ {i}, y _ {i}\right) \cdot b \right\} \tag {5.83}
$$

Comparing the terms of (5.81) and (5.83) the following equalities can be deduced:

$$
p + q = h _ {i}
$$

$$
q \cdot a = \frac {h _ {i} ^ {2}}{2} \tag {5.84}
$$

$$
q \cdot b = \frac {h _ {i} ^ {2}}{2} \cdot f (t _ {i}, y _ {i})
$$

The following tables show the second order methods according to the values of $p$ and $q$ :

Table 5.7 Average point method formulas.   

<table><tr><td>Average Point Method
(p=0,q=h)</td></tr><tr><td>a=h/2
b=f(ti,γi)·h/2</td></tr><tr><td>γi+1=γi+h·f(ti+2/h,γi+2/hf(ti,γi))</td></tr></table>

Table 5.8 Modified Euler method formulas.   

<table><tr><td>Modified Euler
(p=q=h/2)</td></tr><tr><td>a=h
b=h·f(ti,γi)</td></tr><tr><td>γi+1=γi+h/2·f(ti,γi)+h/2·f(ti+h,γi+h·f(ti,γi))</td></tr></table>

Table 5.9 Heun method formulas.   

<table><tr><td>Heun method
(p=h/4,q=3h/4)</td></tr><tr><td>a=2h/3
b=2hf(ti,yi)/3</td></tr><tr><td>γi+1=γi+4·f(ti,γi)+3h/4·f(ti+2h/3,γi+2h/3·f(ti,γi))</td></tr></table>

The following example compares these methods:

$$
\begin{array}{c} \gamma^ {\prime} = \gamma + t - 1 \\ \gamma (0) = 0. 5 \end{array} \tag {5.85}
$$

The exact solution is $\gamma = -t + 0.5e^{t}$ . Taking $h = 0$ and calculating the first 10 terms, the following data are obtained. A measurement of the error with the exact solution is also shown.

Table 5.10 Comparing exact solution with average point method.   

<table><tr><td>i</td><td>ti</td><td>Exact</td><td>P. Medium</td><td>|Exact-Average|</td></tr><tr><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td></tr><tr><td>1</td><td>0.1</td><td>0.45258546</td><td>0.45</td><td>0.002585459</td></tr><tr><td>2</td><td>0.2</td><td>0.41070138</td><td>0.4055</td><td>0.005201379</td></tr><tr><td>3</td><td>0.3</td><td>0.3749294</td><td>0.367105</td><td>0.007824404</td></tr><tr><td>4</td><td>0.4</td><td>0.34591235</td><td>0.33548655</td><td>0.010425799</td></tr><tr><td>5</td><td>0.5</td><td>0.32436064</td><td>0.311390071</td><td>0.012970565</td></tr><tr><td>6</td><td>0.6</td><td>0.3110594</td><td>0.295642978</td><td>0.015416422</td></tr><tr><td>7</td><td>0.7</td><td>0.30687635</td><td>0.289163706</td><td>0.017712648</td></tr><tr><td>8</td><td>0.8</td><td>0.31277046</td><td>0.292971714</td><td>0.019798751</td></tr><tr><td>9</td><td>0.9</td><td>0.32980156</td><td>0.308198602</td><td>0.021602954</td></tr><tr><td>10</td><td>1</td><td>0.35914091</td><td>0.336100448</td><td>0.023040466</td></tr></table>

Table 5.11 Comparing exact solution with Euler method.   

<table><tr><td>i</td><td>ti</td><td>Exact</td><td>Euler</td><td>|Exact-Euler|</td></tr><tr><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td></tr><tr><td>1</td><td>0.1</td><td>0.45258546</td><td>0.4525</td><td>8.5459E-05</td></tr><tr><td>2</td><td>0.2</td><td>0.41070138</td><td>0.4105125</td><td>0.000188879</td></tr><tr><td>3</td><td>0.3</td><td>0.3749294</td><td>0.374616313</td><td>0.000313091</td></tr><tr><td>4</td><td>0.4</td><td>0.34591235</td><td>0.345451025</td><td>0.000461324</td></tr><tr><td>5</td><td>0.5</td><td>0.32436064</td><td>0.323723383</td><td>0.000637252</td></tr><tr><td>6</td><td>0.6</td><td>0.3110594</td><td>0.310214338</td><td>0.000845062</td></tr><tr><td>7</td><td>0.7</td><td>0.30687635</td><td>0.305786844</td><td>0.00108951</td></tr><tr><td>8</td><td>0.8</td><td>0.31277046</td><td>0.311394462</td><td>0.001376002</td></tr><tr><td>9</td><td>0.9</td><td>0.32980156</td><td>0.328090881</td><td>0.001710675</td></tr><tr><td>10</td><td>1</td><td>0.35914091</td><td>0.357040423</td><td>0.002100491</td></tr></table>

Table 5.12 Comparing exact solution with Heun method.   

<table><tr><td>i</td><td>ti</td><td>Exact</td><td>Heun</td><td>|Exact-Heun|</td></tr><tr><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td></tr><tr><td>1</td><td>0.1</td><td>0.45258546</td><td>0.4525</td><td>8.5459E-05</td></tr><tr><td>2</td><td>0.2</td><td>0.41070138</td><td>0.4105125</td><td>0.000188879</td></tr><tr><td>3</td><td>0.3</td><td>0.3749294</td><td>0.374616313</td><td>0.000313091</td></tr><tr><td>4</td><td>0.4</td><td>0.34591235</td><td>0.345451025</td><td>0.000461324</td></tr><tr><td>5</td><td>0.5</td><td>0.32436064</td><td>0.323723383</td><td>0.000637252</td></tr><tr><td>6</td><td>0.6</td><td>0.3110594</td><td>0.310214338</td><td>0.000845062</td></tr><tr><td>7</td><td>0.7</td><td>0.30687635</td><td>0.305786844</td><td>0.00108951</td></tr><tr><td>8</td><td>0.8</td><td>0.31277046</td><td>0.311394462</td><td>0.001376002</td></tr><tr><td>9</td><td>0.9</td><td>0.32980156</td><td>0.328090881</td><td>0.001710675</td></tr><tr><td>10</td><td>1</td><td>0.35914091</td><td>0.357040423</td><td>0.002100491</td></tr></table>

It can be seen that the methods do not all have the same precision, even though they are all second order.

The method applied by EcosimPro is a 4th order RK, whose formulae are:

$$
k _ {1} = h \cdot f \left(t _ {i}, y _ {i}\right)
$$

$$
k _ {2} = h \cdot f \left(t _ {i} + \frac {h}{2}, y _ {i} + \frac {1}{2} k _ {1}\right)
$$

$$
k _ {3} = h \cdot f \left(t _ {i} + \frac {h}{2}, \gamma_ {i} + \frac {1}{2} k _ {2}\right) \tag {5.86}
$$

$$
k _ {1} = h \cdot f (t _ {i}, \gamma_ {i})
$$

$$
y _ {i + 1} = y _ {i} + \frac {1}{6} \left(k _ {1} + 2 k _ {2} + 2 k _ {3} + k _ {4}\right)
$$

with a local error of order $O(h^5)$ and a global error of order $O(h^4)$ .

The previous initial value problem will be solved by using EcosimPro. A new source module called rk4.el is created in the SAMPLES library, with the following code:

```txt
COMPONENT rk4  
DECLS  
REAL y  
CONTINUOUS  
y' = y + TIME - 1  
END COMPONENT 
```

Figure 5.57

Code for rk4.

First it is compiled and then the default partition is created. Then, in simulation view, an experiment with the following data are created:

# Figure 5.58

Code for experiment exp1 of rk4.

```sql
EXPERIMENT exp1 ON rk4.default
DECLS
INIT
-- State variables
y = 0.5
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
IMETHOD=RK4 --select rk4 as integration method
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

The contents of BODY can now be analyzed:

- REPORT_TABLE("reportAll", "\*") $\rightarrow =$ creates a file called reportAll in which the variables and their values are written. The asterisks (\*) indicate that the values of all the variables are required. To indicate just a list of them the names of the variables are written with a space between them.   
- IMMETHOD $= \mathrm{RK4} \rightarrow$ selects integration method RK4.   
- $TIME = 0 \rightarrow$ Start of the integration interval.   
- $TSTOP = 15 \rightarrow$ End of the integration interval.   
- $CINT = 0.1 \rightarrow \mathrm{At}$ which value of TIME the variables are written to the file reportAll.   
- INTEG() $\rightarrow$ Integrate the system.

After the simulation, if the file reportAll.rpt, whose path is USER_LIBS\SAMPLES\experiments\rk4.default\exp1, the values obtained by EcosimPro at instants TIME = 0.1 · k con $k = 0,1,2,\ldots$ can be seen. See Figure 5.59.

# Figure 5.59

Result of rk4.

```txt
Experiment: expl1 Library: SAMPLES Component: rk4 Partition: default
User: Administrator Date: 03/03/08 Time: 17:52:39
Library dependency list: SAMPLES V0.0
Programme & Version: EcosimPro V4.4
STATUS TIME Y Y'
INTEG_BEGIN 0 0.5 -0.5
IS_CINT 0.1 0.4534625 -0.4465375
IS_CINT 0.2 0.412453914 -0.387546086
IS_CINT 0.3 0.377546022 -0.322453978
IS_CINT 0.4 0.34936974 -0.25063026
IS_CINT 0.5 0.328621228 -0.171378772
IS_CINT 0.6 0.31606864 -0.0839313605
IS_CINT 0.7 0.312559571 0.0125595713
IS_CINT 0.8 0.319029274 0.119029274
IS_CINT 0.9 0.336509718 0.236509718
IS_CINT 1 0.366139598 0.366139598 
```

# 5.7.2 DASSL Method

DASSL is a more modern method for solving differential-algebraic equation systems (DAEs) (see [Petzold 1996]). Unlike in RK, the derivative does not need to be explicit and the system can be written in a more general manner:

$$
f (t, y, y ^ {\prime}) = 0
$$

$$
\gamma \left(t _ {0}\right) = \gamma_ {0} \tag {5.87}
$$

$$
\gamma^ {\prime} (t _ {0}) = \gamma_ {0} ^ {\prime}
$$

DASSL calculates $\gamma_{n + 1}$ from the $k + 1$ previous terms $\gamma_{n},\gamma_{n - 1},\gamma_{n - 2},\dots ,\gamma_{n - k}$ (with $k$ varying from 1 to 5 dynamically during the integration), in the following manner: first it calculates the interpolatory polynomial for the terms $\gamma_{n},\ldots ,\gamma_{n - k}$ which it calls $w_{n + 1}(t)$ . Then it defines:

$$
\gamma_ {n + 1} ^ {(0)} = w _ {n + 1} \left(t _ {n + 1}\right)
$$

$$
\gamma_ {n + 1} ^ {\prime (0)} = w _ {n + 1} ^ {\prime} \left(t _ {n + 1}\right) \tag {5.88}
$$

$$
\alpha_ {s} = - \sum_ {j = 1} ^ {k} \frac {1}{j}
$$

To calculate $\gamma_{n + 1}$ DASSL solves the following implicit equation using the Newton method, taking as a starting point: $\gamma_{n + 1}^{(0)}$

$$
F \left(t _ {n + 1}, \gamma_ {n + 1}, \alpha \cdot \gamma_ {n + 1} + \beta\right) = 0 \tag {5.89}
$$

where:

$$
\alpha = - \frac {\alpha_ {s}}{h _ {n + 1}} \tag {5.90}
$$

$$
\beta = \mathcal {Y} _ {n + 1} ^ {\prime (0)} - \alpha \mathcal {Y} _ {n + 1} ^ {(0)}
$$

If the following function is defined:

$$
H (\gamma) = F (t, \gamma , \alpha \gamma + \beta) \tag {5.91}
$$

$G$ is the Jacobian matrix of $H$ . The $m + 1$ iteration of the Newton method for (5.89) is:

$$
\gamma^ {(m + 1)} = \gamma^ {(m)} - c G ^ {- 1} \cdot F (t, \gamma^ {(m)}, \alpha \gamma^ {(m)} + \beta) \tag {5.92}
$$

where $c$ is a constant which is used to increase the order of convergence of the solution. If the Jacobian matrix is to be calculated a new at each step, the value of $c$ is 1.

As mentioned before, in the Newton method for non-linear equation systems, it is not usual to calculate $G^{-1}$ ; instead the system with $G$ is solved using the LU method. In addition $G$ is reused in the subsequent iterations without having to calculate it again. Therefore the system that it solves is:

$$
G \left(y ^ {(m + 1)} - y ^ {(m)}\right) = - c F (t, y ^ {(m)}, \alpha y ^ {(m)} + \beta) \tag {5.93}
$$

Using the example in the Runge-Kutta section, to integrate using DASSL, it is sufficient to delete the line IMETHOD as this is the default method. It is also possible to write IMETHOD = DASSL, and the code for exp1 would be as follows:

# Figure 5.59

Selecting DASSL method for integration.

```txt
EXPERIMENT exp1 ON rk4.default
DECLS
INIT
-- State variables
y = 0.5
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
IF METHOD=DASSL --select DASSL as integration method
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

The following table shows the results of the simulation. The data were obtained from the file reportAll.rpt. They have been compared with the value obtained in the exact solution.

Tabl3 5.13 Comparing exact solution with DASSL method.   

<table><tr><td>i</td><td>ti</td><td>Exact</td><td>DASSL</td><td>|Exact-DASSL|</td></tr><tr><td>0</td><td>0</td><td>0.5</td><td>0.5</td><td>0</td></tr><tr><td>1</td><td>0.1</td><td>0.45258546</td><td>0.45258706</td><td>1.60096E-06</td></tr><tr><td>2</td><td>0.2</td><td>0.41070138</td><td>0.410703315</td><td>1.93592E-06</td></tr><tr><td>3</td><td>0.3</td><td>0.3749294</td><td>0.374932019</td><td>2.61521E-06</td></tr><tr><td>4</td><td>0.4</td><td>0.34591235</td><td>0.345915419</td><td>3.07018E-06</td></tr><tr><td>5</td><td>0.5</td><td>0.32436064</td><td>0.324364417</td><td>3.78165E-06</td></tr><tr><td>6</td><td>0.6</td><td>0.3110594</td><td>0.311063343</td><td>3.9428E-06</td></tr><tr><td>7</td><td>0.7</td><td>0.30687635</td><td>0.306880553</td><td>4.19926E-06</td></tr><tr><td>8</td><td>0.8</td><td>0.31277046</td><td>0.312775019</td><td>4.55475E-06</td></tr><tr><td>9</td><td>0.9</td><td>0.32980156</td><td>0.329806625</td><td>5.06942E-06</td></tr></table>

EcosimPro provides also a sparse version of DASSL ready to work with systems when most of the Jacobian elements are zero.

# Connection with Other Software

Chapter 6

# 6.1 Introduction

This chapter provides examples of the possibilities afforded by EcosimPro to connect to other general purpose programming languages or external applications. This allows all the capabilities of the tool to be exploited without having to resort to the simulation environment. Its functionality can be included in independent applications developed by the user.

The chapter has been written as a tutorial so that the user can clearly follow all of the examples indicated.

# 6.2 DECK Applications

A DECK is an independent executable application that can be launched outside the simulation environment and that may or may not have a graphical environment.

Its use shall be explained with the model built in example 4.3.2.2 (component identified as Ex2_cl). This showed the simulation of a closed loop system with a controller

(Figure 4.26) and was developed with the control library incorporated into EcosimPro. The object diagram designed for this model was presented in Figure 4.27 and the configuration of the attributes for each of the instances of components introduced was set out in Table 4.1 to Table 4.3. This example shall also be used to show the rest of the possibilities for external connection of EcosimPro to other applications and languages.

Below are the necessary steps for the creation of a DECK application for this model. The External Connections manual, included in EcosimPro, provides a detailed description of each of these steps.

Firstly, an experiment needs to be available for a partition of the component. In the case of the example considered, all the necessary steps are set out in example 3.3.2.2. Once an experiment is available, click on Tools $\rightarrow$ Deck Generation $\rightarrow$ New..., as shown in Figure 6.1.

Creation of a new DECK application.

Figure 6.1   
![](images/fbf1ba990efb8fab36b385d93d35ee29d1bc3433be78eadbee826e6fb90e8ea1.jpg)  
Selecting the experiment.

A dialogue box appears requesting the component, partition and experiment for which the DECK application is to be created. For the example considered, select experiment exp1 of the default partition of component Ex2_cl (Figure 6.2).

![](images/7dfd826bb941c75469845dde36cba8333e0ebc44bcbde86d83009c40c984ebf0.jpg)  
Figure 6.2

Then, a wizard is launched. This wizard asks the user to specify the variables that can be modified before a simulation. For the example under consideration, it has been possible to freely change the constants of the controller and the characteristics of the input and of the plant (Figure 6.3).

Then, click on the Next button. The user is prompted to indicate the variables to be displayed during the execution of the simulation (experiment outputs). In the case of this example, the variables shown in Figure 6.4 are selected so as to compare the response of the system in closed loop with the setpoint.

![](images/95be5a34520f395a55d0b8d8dfd6882b0432251cdd1370e24b50547b22884e82.jpg)  
Figure 6.3

Selection of variables that can be modified before the simulation.

![](images/124a8080f33f4e64c358adc5d373138516b90f0424ed0c723448338c43c8e2be.jpg)  
Figure 6.4

Breakdown of variables selected as outputs from the experiment.

Click on the Next button and the system asks the user for additional information for the creation of the DECK application, such as whether there is to be a graphical environment, the folder where the application is generated, its identification, its version, information on the modeller, a description of the experiment in HTML and a user guide. In the example under consideration, an application with a graphical environment and whose identification has been changed to Ex2_cl_exp1 (Figure 6.5) has been configured in the dialogue box.

![](images/1bc65fdd6deac69a709a7239cc695bd9eabbe063c0c9e0e2f00a34266d45141f.jpg)  
Figure 6.5

Additional configuration of the application.

Clicking on Next displays a dialogue box with the summary of the configuration. Clicking on it again displays the summary of the generation. To make it effective, click on Generate. The process will be complete after a few seconds (Figure 6.6).

Generation of the application.

![](images/2e496b94e94b3d3e813c66513a1bc87dda1e15389e6dcde07b77c6e0bffcc61e.jpg)  
Figure 6.6

Finally, click on Finish to make the wizard disappear and return to the EcosimPro environment.

To run the application, browse through the directory tree to the folder where the executable file (the Generation Folder of Figure 6.5) has been generated. Once inside this folder (using, for example, Windows Explorer), double click on the executable file to display the window of the application, as shown in Figure 6.7. This window shows all the information provided by the user in the previous configuration.

Window of the generated DECK application.

![](images/4a757349e2792265c04164e87bd0509b722ff636d5743bae58b65172362d7cc0.jpg)  
Figure 6.7

Once the application has been launched, click on the Load menu. If the experiment has been correctly loaded it moves directly to the Simulation tab, where the specified entries may be modified and the time and outputs considered may be viewed.

If any of the values of the variables or data configured as inputs have to be modified, they have to be introduced in the User Value column (its default values are on the left, in the Model Value column). Click on Play in the menu, as indicated in Figure 6.8, to start the simulation.

![](images/13df60b901d7576bdd0e6c1addd524cbbee9945c3eb428791fd99092a1ef9925.jpg)  
Figure 6.8 Simulation window of the DECK application.

During the simulation, the Outputs panel shows the instantaneous value of the output variables, while the Status panel shows a table with the values of these variables in each communication interval (Figure 6.9).

Outputs   

<table><tr><td>Name</td><td>Value</td><td>Units</td><td>Category</td><td>Type</td></tr><tr><td>Input.s_out.signal...</td><td>1</td><td>-</td><td>EXPLICIT</td><td>REAL</td></tr><tr><td>Plant.s_out.signal...</td><td>0.999089916</td><td>-</td><td>DYNAMIC</td><td>REAL</td></tr></table>

# Figure 6.9

Results of the simulation after the execution of the DECK application.

Status   

<table><tr><td colspan="2">Calculus</td><td>Status</td><td>Error</td><td>TIME</td><td>iput.s_out.signal[1](</td><td></td></tr><tr><td>1</td><td>transient #1</td><td>INTEG_BEGIN</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td>2</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.1</td><td>1</td><td>0.0479760878</td></tr><tr><td>3</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.2</td><td>1</td><td>0.18005261</td></tr><tr><td>4</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.3</td><td>1</td><td>0.371666404</td></tr><tr><td>5</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.4</td><td>1</td><td>0.5925994</td></tr></table>

The data in the table of the Status panel may be copied to the Windows clipboard and pasted onto any application that allows the creation of charts, such as Microsoft Excel or Matlab. Figure 6.10 shows an example in Excel.

Graphical representation of the results of the simulation with Excel.

![](images/1b3718deceeaaf1a55e97ac8feaadd2071ac699db98a50c86f4da4f70c107427.jpg)  
Figure 6.10

# 6.3

# Connection with C++

Since the EcosimPro simulation environment translates from EL language to $\mathrm{C + + }$ , it is obvious that the integration with this language needs to be done naturally. The user can therefore design a custom-made application with all the capacities provided by EcosimPro.

The detail of the libraries and header files that are needed for the compilation of a source code that uses the code generated by EcosimPro appears in the corresponding manual (External Connections)

Visual $\mathrm{C}++$ 6.0 shall be used to obtain an executable application that integrates the model used in the previous point and loads the results of the simulation into a user-accessible file. To do this, Visual $\mathrm{C}++$ is launched and a new project is created with the File $\rightarrow$ New menu. The dialogue box that appears is configured as shown in Figure 6.11.

The option of a new empty project is then selected (without code incorporated by Visual C++. Initially, the Release version, that is, the one that is not for debugging, shall be used as the definitive configuration for the compilation. For this purpose, click on Build $\rightarrow$ Set Active Configuration... and then select Win32 - Release in the dialogue box that is displayed.

Right-click on the name of the project within the FileView tab and select Settings (Figure 6.12).

![](images/4376f8a840b0a0a5d2b52121208305469c21dd8d84c95fbe2a59961d9524f909.jpg)  
Figure 6.11

Configuration of the new project in Visual C++.

![](images/2bb821d906ca67fc77ca0e8e6a2d3297d598945a50222d0a0f674a4c2d7a3cc7.jpg)  
Figure 6.12

Select the project properties dialogue box.

In the configuration dialogue box that appears, in the Settings for: drop-down list select Win32 Release and then select the $C / C + +$ tab. The panel that appears with this tab includes the Category drop-down list. In it select the Preprocessor option, and then, in the Additional include directories dialogue box, enter the path of the folder where the headers provided by EcosimPro are located (normally, $\backslash$ Root_directory_of_Ecosimpro\include) and the path of the folder where the header of the partition is located ( $\backslash$ Root_directory_of_the_liberty\autocode), as shown in Figure 6.13.

In the same $C / C++$ tab, select the Code Generation category, and in drop-down list Use run-time library, select Multithreaded DLL (Figure 6.14). Additionally, select Not using precompiled headers in the Precompiled Headers category of this same tab (Figure 6.15).

Figure 6.13

Introduction of the header folder in the Visual C++ project.

![](images/65cae8c0795e4caa77b3b3ed4c6b9d3909f5943cae293560238374c719d91384.jpg)  
Figure 6.14

Configuration of the code generation.

![](images/8e5c48047862399475144c4c3f286570f819df9d2b1d759391a0e339886de13c.jpg)  
Figure 6.15

Configuration of precompiled headers.

![](images/692cf5b5e76a1bd5e530c728ad15542e17a0b58ea59b7922e584bed76b13c838.jpg)

Then click on the Link tab and select Input from the Category drop-down list. Then type in the path of the folder where the EcosimPro libraries are located (normally, \Root-directory_of_Ecosimpro\lib) in the Additional Library Path text box, as shown in Figure 6.16.

![](images/5b5ef75f4afe736dfaddc88c10c6d229747678f6030eebc3882bbbe1b6b1aadf.jpg)  
Figure 6.16

Adding the library file folder in the Visual C++ project.

Additionally, integ.lib is added to the existing list of libraries in the Object/library modules dialogue box. Finally, click on OK.

Righ-click on the Source Files in the project and select Add Files to Folder (Figure 6.17).

![](images/132226475205841fac683f4978c15b7d8cb467d61cae4b245b0eca36f5a5d33d.jpg)  
Figure 6.17

Adding source files to the Visual C++ project.

Select the file with the source code of the partition of the component to be used in the dialogue box that appears (located in \Root-directory_of_the_library\autocode)). The format of the file name is Library_name_component_name.partition_name.cpp. In the example under consideration, Figure 6.18 shows the added file in question.

Finally, the source code of the application is typed in. As set out above, a simple example shall be used to integrate the model and save the results of the simulation in a text file. For this purpose, specific functions provided by EcosimPro that allow control

Aggregation of the source file of the partition.

Figure 6.18   
![](images/049f7300623f3343a6209e730a7985890a1f8925970abd1eabefad8f21051686.jpg)  
Creation of the source code of the application.

of the model integration and access to its variables, parameters and data shall be used. A detailed description of these functions can be found in the External Connections manual, included in EcosimPro.

To create a new source file, click on File $\rightarrow$ New. When a dialogue box appears, select the Files tab and then the $C++$ Source File option. A name must then be given, as shown in Figure 6.19.

![](images/0f2acbcbcfab268df48c166305b0c4dfb2cdf36fdff5bb18649f2335389de52b.jpg)  
Figure 6.19

The source code of the application is shown in Figure 6.20.

Finally, click on the Build button to compile and link the application. The result is an executable file in the Release folder of the Visual C++ project created previously.

Before it is run, two files must be copied to the folder where the application is located for the EcosimPro simulation engine to work correctly. These two files are located in the \Root_directory_of_the_library\autocode folder and are called Library_name.elementname.partition_name.spa and Library_name.elementname.partition_name.stab.

Since this is a console application, without a graphical environment, it must be run from a command window (in Windows XP, this window is initiated by running cmd). If this is done, the output shown in Figure 6.21 is obtained and a file called data.txt will have been created in the Release folder of the VC++ project.

include <INTEG_simula.h> #include <MDL_common.h> #include <INTEG_configuration.h> #include <INTEG_configuration_local.h> #include <CONTROL_EXAMPLES.+ex2_cl.default.h> int main(void) { // Experiment initialization EJEMPLOS_CONTROL_Ej2_lc_default exp; // File handle for saving data FILE *fp; // Simulation flags initialization exp.setTraceProgramme(false); exp.setWarnProgramme(false); exp.setLogProgramme(false); exp.setPprProgramme(false); initSimula(&exp); // Simulation time and communication interval exp.TIME $= 0$ exp.TSTOP $= 80$ exp.CINT $= 0.1$ // Several data values exp setValueReal("Input.Amp",1); exp setValueReal("Controller.k[1]",1); exp setValueReal("Controller.Ti[1]",10); // Creation of data files fp $=$ fopen("data.txt","w"); // Step to step integration while (exp.INTEG_STEP() != INTEG_END){ double output $=$ exp.getValueReal("Plant.s_out.signal[1]") double input $=$ exp.getValueReal("Input.s_out.signal[1]") double myTime $=$ exp.getValueReal("TIME"); printf("Output:%lf myTime:%lf\n",output,myTime); fprintf(fp, "%lf\t%lf\t%lf\n",myTime, input,output); } // Closing file fclose(fp); return 0;

Figure 6.20

Source code of the application.

Figure 6.21

Result of the execution of the application.

```txt
Salida: 0.830750  
Salida: 0.831089  
Salida: 0.831428  
Salida: 0.831766  
Salida: 0.832104  
Salida: 0.832441  
Salida: 0.832777  
Salida: 0.833112  
Salida: 0.833447  
Salida: 0.833781  
Salida: 0.834114  
Salida: 0.834447  
Salida: 0.834779  
Salida: 0.835111  
Salida: 0.835441  
Salida: 0.835772  
Salida: 0.836101  
Salida: 0.836430  
Salida: 0.836758  
Salida: 0.837085  
Salida: 0.837412  
Salida: 0.837738  
Salida: 0.838064  
Salida: 0.838388  
Salida: 0.838713 
```

The data stored in the data.txt file may be imported into a different application that allows charts to be created, such as Microsoft Excel or Matlab. If the former is used, the following graphical representation may be obtained for the output of the closed loop system output next to the setpoint (Figure 6.22).

Graphical representation of the result of the simulation in Microsoft Excel.

![](images/5c639b723526759819302389971649dc8090139e92d743270709b217d2a3b999.jpg)  
Figure 6.22

# 6.4

# Connection with Microsoft Excel

EcosimPro provides two different ways of interacting with Microsoft Excel: with VBA (Visual Basic for Applications) or by means of the toolbar designed specifically for connection with this application (SimulationAddIn Toolbar). The first of the alternatives is equivalent to the use of the EcosimPro functionality from Microsoft Visual Basic, so it shall be dealt with in the following section. This section provides a description of the use of the aforementioned toolbar and will use the same example considered in the previous sections.

Firstly, the toolbar needs to be added to Excel. For this purpose, it is necessary to record two components (iax.dll and exceladdin.dll) by means of the tool provided by EcosimPro (ExcelRegister.exe). The External Connections manual of the tool shows the detailed procedure for this and the rest of the steps that are carried out later. If the process is completely successful, the new toolbar should be available when Excel is run, as shown in Figure 6.23.

Open the experiment that will be simulated by double-clicking on Open Experiment (Figure 6.24) and select the DLL library of the experiment from the dialogue box.

![](images/0ca82c40f8aec3b557506f28ee4a163b0ba2898b75f7b3cf6743649881b94062.jpg)  
Figure 6.23

Simulation toolbar in Microsoft Excel.

![](images/8f7a38054f25268510f9b90fdacea1086e3a9f5df8f66bd576ef0bbc2a47496b.jpg)  
Figure 6.24

Button to load the experiment.

Once the experiment has been loaded, a window called Simulation Output appears. This window is similar to the lower panel that can be found in EcoMonitor (Figure 6.25).

![](images/9a852897ca8775c238f8153aaf4045ff3cb4b5b8b50cce36b15dfbd85093c6be.jpg)  
Figure 6.25

Loading in Excel of the experiment under consideration.

The following step, which is not indispensable, is to create a diagram in the calculation sheet by means of the drawing tools provided by Excel (accessed by clicking on the Drawing button of the Standard toolbar), so as to view a representation of the model to be simulated. Then, assign a series of cells to model variables and data, so that its parameters may be modified between simulations and the instantaneous values of the outputs to be considered can be seen. This is done with the Assign Variable to Selected Cell button of the SimulationAddIn toolbar. The final result can be seen in Figure 6.26.

![](images/f232ed5bd67b4bd0f27b94becbf565533293286fb503118c6e093dd3ea3ab6db.jpg)  
Figure 6.26

Diagram of the model with the associated variables.

Finally, run the simulation with the Play Experiment button of the aforementioned toolbar. Once it is complete, the values of all the variables and data associated to cells from the above diagram shall be displayed, for each communication interval, in a new calculation sheet within the same book. In this example, it is called Report_Sheet1.

This sheet can be used to obtain the graphical representation of the variables considered adequate. For instance, a new chart like the one shown in Figure 6.27 can be created to compare the output of the system with the setpoint.

Excel chart with the results of the simulation.

![](images/f0b4c0a3e4ee0cc9b0f3a2a8cf7897ca1b5c39ac9aa4d284ada1684fdcd33144.jpg)  
Figure 6.27

6.5

# Connection with Microsoft Visual Basic

Firstly, it must be noted that the connection procedure with Visual Basic described in this section (completely set out in the External Connections manual of EcosimPro) is valid for any application that supports VBA (Visual Basic for Applications), such as Microsoft Excel. In this way, in the case of the last application, this is an alternative procedure to use the functionality of EcosimPro to the SimulationAddIn toolbar.

The same example used in previous sections and described in detail in Chapter 4 has been considered for the application to be created. It shall have a simple interface to view the status of the simulation, run it, pause it and stop it. Additionally, the instantaneous values of relevant variables shall be shown in text boxes. These variables shall be written in a file.

For connection with Visual Basic it is necessary, firstly, to have ActiveX component iax.dll registered. To do this, open a command window (with the cmd command in

Windows XP/2000) and move the current directory to \Root-directory_of_EcosimPro\bin with command $cd$ . Finally, run regsvr32 iax.dll. If no problems are encountered, a different dialogue box shall appear to show that the component has been successfully registered.

Once Visual Basic has been executed, click on Project $\rightarrow$ References... and then select the Interfaz ActiveX EcosimPro in the window that appears, as shown in Figure 6.28.

![](images/c58cb9023561d6b0f289d11f091f070a93473601f57ce0fde4d3448364524679.jpg)  
Figure 6.28

Adding the EcosimPro ActiveX to the Visual Basic project.

It will also be necessary to add an additional component to the Visual Basic tool palette, namely the Rich Textbox control. For this purpose, click on Project $\rightarrow$ Components... and then select Microsoft Rich Textbox Control 6.0 (SP4) in the dialogue box that appears, as shown in Figure 6.29.

![](images/5f981371a620856ca4528e7691f5bb0259039af5e5c5ee5e01d59081857adb66.jpg)  
Figure 6.29

Adding the Rich Textbox control to the Visual Basic project.

The graphical interface of the application is the built so that it is as shown in Figure 6.30.

Figure 6.30

Graphical interface of the application developed.

![](images/20409c04b8a3d96028abc087f7ddab89a109495254738b5761ade691bb0582a3.jpg)  
Figure 6.31

The control of the larger-sized text in the previous figure is of Rich TextBox type, whereas standard TextBoxes are used for the others.

The simplest way to codify the application is to create a class that covers all the functionalities provided by EcosimPro, that is, that incorporates calls to specific functions designed to control the simulation within its methods. Thus, the incorporation of this class module to any application would allow it to interact with EcosimPro. The corresponding code of this module is obtained from the information set out in the EcosimPro External Connections manual.

The code of this class module (known as Class1) is divided into a series of functions that are set out below:

1. Declaration of an experiment object and of the main window of the application (Figure 6.31). This portion of code only declares one EcosimPro experiment object (named Experim, in this case), a form object of the type of the main application window and a file handler. The corresponding instances of both objects shall be created later.

Code of the declaration of the experiment object and of the main window.

Option Explicit   
Public WithEvents Experim As iax.smViews   
Public frm As Form1   
Public nfich As Integer

2. Class_Initialize() function (Figure 6.32). The instances of the experiment and of the main window of the application are created in this function. The file where the data shall be sent is also created and the DLL library of the experiment under consideration is also loaded. Finally, the text boxes of the application are launched.

```vba
Private Sub Class_Initialize()
Set Experim = New smViews
Set frm = New Form1
frm.Visible = True
Dim hExperiment As Long
nfich = FreeFile
Open "d:\data.txt" For Output As #nfich
Dim DLLFile As String
DLLFile = "c:\ecosimpro\MYLIBRARIES\CNTROL_EXAMPLES\experiments\+ex2_cl.default\exp1\+ex2_cl.default.exp1.d11"
hExperiment = Experim.SMLoadDll(DLLFile, frm.state_output.hWnd, frm.hWnd)
If (hExperiment = 0) Then
    MsgBox "Error to open file: " + DLLFile
    Exit Sub
End If
frm.txtSetPoint.Text = Experim.SMGetVarValue("Input.s_out.signal[1]") 
frm.txtOutput.Text = Experim.SMGetVarValue("Plant.s_out.signal[1]") 
End Sub 
```

Figure 6.32

Source code of Class_ Initialize() function.

3. Función Class_Terminate() (Figure 6.33). Its purpose is to download the main form from memory and to close the experiment and the data file.

```vba
Private Sub Class_Terminate()  
Unload frm  
Set frm = Nothing  
Experim.SMCloseExp  
Set Experim = Nothing  
Close #nfich  
End Sub 
```

Figure 6.33

Code of the Class Terminate() function.

4. Play() function (Figure 6.34). It runs the simulation.

```vba
Public Function Play() As Boolean
Experim.SMSetGeneralStatus RUN =
Play = True
End Function 
```

Figure 6.34

Code of the Play() function.

5. $\text{Pause}()$ function (Figure 6.35). It pauses the simulation.

# Figure 6.35

Code of the Pause() function.

```txt
Public Function Pause() As Boolean  
Experim.SMSSetGeneralStatus PAUSE  
Pause = True  
End Function 
```

6. StopAll() function (Figure 6.36). It stops the simulation completely.

# Figure 6.36

Code of the StopAll() function.

```txt
Public Function StopAll() As Boolean  
Experim.SMSSetGeneralStatus STOP_  
StopAll = True  
End Function 
```

7. Experim_IntegEnd() event function (Figure 6.37). EcosimPro calls up this function when the simulation ends. In this case, it is mainly used to write in the Rich TextBox control and to display a message window to state that its integration has ended.

# Figure 6.37

Code of the Experim_IntegEnd() function.

```txt
Private Sub Experim_IntegEnd()
    frm.state_output.Text = frm.state_output.Text & "Integration End" & vbNewLine
    MsgBox "Integration Finished"
End Sub 
```

8. Experim_RefresViews() event function (Figure 6.38). EcosimPro calls up this function every time a communication instant is reached. In this case, it only calls up the WriteData function, which is described below.

# Figure 6.38

Code of the Experim_RefresViews() function.

```txt
Private Sub Experim_RefresViews()
WriteData
End Sub 
```

9. WriteData(). function (Figure 6.39). This function recovers the current values for time, the setpoint and the output from the system. It is then placed in the corresponding text boxes. Finally, these values are written in the data file.

# Figure 6.39

Code of the  
EscriBeDatos() function.

```txt
Public Sub WriteData()
Dim time As Double
frm.txtSetPoint.Text = Experim.SMGVarValue("Input.s_out.signal[1])
frm.txtOutput.Text = Experim.SMGVarValue("Plant.s_out.signal[1])
time = Experim.SMG.getTime()
Print #nfich, time & Chr$(9) & frm.txtSetPoint.Text & Chr$(9) &
frm.txtOutput.Text
End Sub 
```

The application also includes a code module that shall serve as an input point for its execution. The code of this module (identified as Module1) is shown in Figure 6.40.

```vba
Public StartingPoint As Class1  
Sub Main()  
Set StartingPoint = New Class1  
End Sub 
```

Figure 6.40 Code of Module1.

Finally, Figure 6.41 shows the most important code that corresponds to the only form of the application (the main window, called Form1). This code is formed mainly by the functions associated to the action events for each of the buttons and to the closing of the window.

```vba
Private Sub Form Ungoad(Cancel As Integer)  
Set StartingPoint = Nothing  
End Sub  
Private Sub cmdPausar_Click()  
StartingPoint.Pause  
End Sub  
Private Sub cmdSimular_Click()  
StartingPoint.Play  
End Sub  
Private Sub cmdParar_Click()  
StartingPoint_StopAll  
End Sub 
```

Figure 6.4: Code of Form1.

Then, the input point for the execution of the application needs to be configured. It shall be the Main function of the Module1 module. To do this, right-click on the project panel and select Properties of Project1 as shown in Figure 6.42.

![](images/f3082d88f938282eb57dcab4ffd4212a6243a04b8e51509ccbac982ca504fe31.jpg)  
Figure 6.42 Selecting the properties of the project.

A dialogue box will appear. In it, open the General tab and select Initial Object from the drop-down list, and then the Sub Main option, as shown in Figure 6.43.

Finally, as in the case of the Excel simulations, it is necessary to copy the .stab and .spa files from the autocode folder of the library to the folder where the Visual Basic project has been created.

# Figure 6.43

Selection of the main function as the input point.

![](images/2825e8c1cbb4f8cda3b9fea1a02e276716c26fb23f9aa344e1fa89bb59272f2d.jpg)

If the created application is run, the window of Figure 6.44 is displayed. In it, the loading of the experiment is shown. Click on the Simulate button to integrate the model until the end of the simulation time (Figure 6.45).

# Figure 6.44

Application developed in Visual Basic.

![](images/923a723abd5da75e225e6d014958f74ff6679c0e23e4c5603055e3d3ed6dfd8b.jpg)

Browsing through the C:\ folder creates a new data.txt file that can be imported to any other application for the creation of charts, such as Microsoft Excel. However, charts could also have been included from the Visual Basic application. Figure 6.46 shows the comparison between the setpoint and the system output with the latter application.

![](images/aa9ea997b622e46b472a00f0f84b8c5bfba4980869d9f0baba2cb87237ddf452.jpg)  
Figure 6.45

End of the integration with the application developed.

![](images/f085625e6241dc6f21df8d83b08446f27c4ad459d459716b3ae769c192f0ae1f.jpg)  
Figure 6.46

Results charts in Excel from the data file obtained.

![](images/1a83ee62bc5b9c34a3f477819c199e22f3d01f33ded0e49de5266b55d7d964b5.jpg)

# Connection with Matlab/Simulink

As in the case of Visual Basic, EcosimPro provides a library of functions to interact with Matlab and Simulink (known as ecoToolBox). The only input requirements are that the DLL file of the experiment to be simulated must be compiled and that the version of Matlab employed must be later than R13 with Service Pack 1 installed.

To access the aforementioned library from Matlab, the path to the folder where the .m files of the library are located needs to be indicated. This installation process is

detailed in the EcosimPro External Connections manual. There is also a complete description of all the functions included in it.

The toolbox provided is used to develop a simple $m$ folder to simulate the model considered throughout the chapter. This model shall represent the results obtained by means of the graphical capabilities available in Matlab. The code for this file is described below.

Figure 6.47 shows the first part of the code, which corresponds to the initialisation of the interface with EcosimPro (calling up the ecoLoadEcosimPro function) and the loading of the required experiment (calling up the ecoLoadExperiment function). Actuation mechanisms have been put in place in both cases in case there are errors.

Figure 6.47

Source code for the initialisation and load of the experiment.

1 Simple example about using EcosimPro from Matlab   
2 clear all;   
3 close all;   
4   
5 EcosimPro is loaded   
6 if (ecoLoadEcosimPro() == 0) disp('Error loading EcosimPro'); return;   
9 end;   
10   
11Loads experiment   
12 mypath $=$ C:\ecosimpro\USER_LIBS\EXAMPLES_CONTROL\experiments+ej2_lc.default\exp1+ej2_lc.default.exp1.dll';   
13 if (ecoLoadExperiment(mypath,EcosIMPRO_PATH) == 0) disp('Error loading experiment'); ecoUnload; return;   
17 end;

Once the experiment has been correctly loaded, the model data and variables can be modified and the simulation can be configured before it is run. For instance, some of these tasks have been included in the portion of code that is shown in Figure 6.48.

Figure 6.48

Source code for the modification of model variables and for the configuration of the simulation.

19 $\%$ Disables simulation tracing   
20 ecoSetting(1,0);   
21   
22 $\%$ Configures simulation   
23 mytime $= 0$ .   
24 tstop $= 80$ .   
25 ecoSetTIME (mytime);   
26 ecoSetTSTOP(tstop);   
27 ecoSetCINT(0.1);   
28   
29 Sets some data values of the model   
30 ecoSetValue('Input.Amp',1);   
31 ecoSetValue('Controller.k[1]'，10);   
32 ecoSetValue('Controller.Ti[1]'，10);

The ecoSetting function serves to configure a series of properties of the simulation. Specifically, the purpose of the call indicated in Figure 6.48 is to not display the messages that indicate the execution of each step of the integration in the Matlab command window. The ecoSetTIME, ecoSetTstop and ecoSetCINT functions establish the starting time, the simulation time and the communication interval, respectively. Finally, the eco-SetValue function allows the value of the specified variables to be modified.

Below is the code of the model simulation (Figure 6.49). In order to have the values of the variables that are required in all the communication intervals, the integration is performed step by step. The above values can be recovered so that they can be placed as a vector.

34 %Executes the integration step by step   
35 t(1) $= 0$ .   
36 i $= 2$ 37 while (mytime < tstop)   
38 ecoINTEG_CINT;   
39 if (ecoGetTIME $\equiv$ t(i-1))   
40 break;   
41 end;   
42 t(i) $=$ ecoGetTIME;   
43 ref(i) $=$ eco增值Value('Input.s_out.signal[1]');   
44 output(i) $=$ eco增值Value('Plant.s_out.signal[1]);   
45 mytime $=$ t(i);   
46 i $= \mathrm{i} + 1$ 47 end;

Figure 6.49

Source code for the model simulation.

The ecoINTEG_CINT function makes a step-by-step integration possible. This integration can be stopped at all communication intervals. Then, the ecoGetTIME and ecoGetValue functions recover the values for instantaneous simulation time and for the indicated variables, respectively, and stores these values in vectors that are indexed with variable $i$ . It can be clearly seen from the indicated code that the whole process repeats until the time established for the end of the simulation is reached.

Finally, Figure 6.50 shows the code needed for the graphical representation of the results, which is run once the simulation has been completed.

```matlab
49 % Shows result plots  
50 plot(t, ref, t, output);  
51  
52 % Unloads EcosimPro interface  
53 ecoUnload; 
```

Figure 6.50

Source code for the graphical representation of the results and to download the EcosimPro interface.

The plot function from Matlab is used for the joint graphical representation of the time evolution of the reference and of the output from the plant in closed loop. It can also be seen that the last line of code corresponds to the downloading of the EcosimPro interface, which is done by calling up the ecoUnload function.

The following graphical window is displayed if the .m file described above is run (Figure 6.51):

Simulink can be used to simulate models with the same library of functions that make up the interface of EcosimPro with Matlab. For this purpose, an S-Function, known as ecosimModel is used. This function is provided with the tool and can be found in the ecoSimulink.mdl model located in folder \EcosimPro_installPath\interface toolboxes\ecosimpro (Figure 6.52).

Figure 6.51

Result of the simulation using the Matlab interface.

![](images/86f904dcad815197a1a49342c75f0213d1d6287f31d0affb8a99ef9123adeaca.jpg)  
Figure 6.52

S-Function  
ecosimModel.

![](images/533a761e056b07092b7e78c1f531e5922c4ab0a6b939e84875532e8a379a4259.jpg)

To use an EcosimPro component, it is only necessary to insert the S-function block into a new model window and modify its properties. Specifically, the model that has been designed, identified as smlnk.mdl, shall allow the component that has been used throughout the chapter to be simulated. The block diagram that has been built is shown in Figure 6.53.

smlnk.mdl model, used as an example of connection between EcosimPro and Simulink

![](images/dfab485ce2603cd56a50e340abfa7f37bdbf8b2bf2c6d4287f690f71e6fc0c84.jpg)  
Figure 6.53

It can be seen that the purpose is to obtain a graphical representation of the setpoint and of the model output simultaneously. As set out below, the only input corresponds to the amplitude of the input step, whereas the only existing output is the output signal from the closed control loop.

Double-click on the S-Function block to access the configuration of the EcosimPro component. The parameters entered are shown in Figure 6.54.

![](images/d3524ed1542cc4cd3f49938178c99d94493baf436ea47ba47beaea1d5867fcd6.jpg)  
Figure 6.54

Configuration parameters of the EcosimPro component.

The Model file field is used to write the complete path of the DLL of the experiment to be simulated, while Install directory is used to specify the EcosimPro installation path. It can be seen from the Input variables and Output variables fields that the S-Function only has one input and one output (as stated previously). In this case, the only input is the amplitude of the step $(Amp)$ represented by the Input instance of component AnalogSource, added to the object diagram of component Ex2_1c (see Chapter 4 for further details). Additionally, it can be clearly seen that the only output considered has been that of the plant. Finally, 0.1 has been set as the communication interval (for further details, check the EcosimPro External Connections manual).

Once this configuration has been validated, click on the Start Simulation button of the model window. Once the integration is complete, double-click on the Scope block to create the following graphical representation:

![](images/853576452fa90337fd8f160245761685d059ed98f7bd4d4e4583655d10187648.jpg)  
Figure 6.55

Simulation by means of Simulink of component Ex2_1c.

![](images/d790b1c291ae0af212a8ab30e674c0d709e79fa109261f80d6fa8f4ae0c7947f.jpg)

# Glossary

AE: Algebraic Equations.

BLT: Block Lower Triangularisation.

DAE: Differential Algebraic Equations.

EL: EcosimPro Language.

LU: Lower (L) Triangular matrix times Upper (U) Triangular matrix.

ODE: Ordinary Differential Equations.

OOM: Object Oriented Modelling.

PDE: Partial Differential Equations.

![](images/f12692ede8833f45d1701348b01c95f6862dde385976d9c08a69fe36443cf0f5.jpg)

# References

[L. Petzold 1996] K. E. Brennan, S. L. Campbell, L. R. Petzold. "Numerical Solution of initial-value problems in Differential-Algebraic Equations". SIAM. 1996.   
[Panta1998] C. Pantelides, "The Consistent Initialization of Differential-Algebraic Systems", SIAM J. Sci. and Stat. Comput. Volume 9, Issue 2, pp. 213-231 (March 1988).

![](images/d50413dc84d4317ba9c8ff0f36ea9baeb16e887ae2fe1b2263d6c7c0c7d23dbe.jpg)

# Index

# A

Abstract component, 13, 92

Abstract components, 13

Abstraction, 15

AFTER,58

Aggregation, 15, 121, 122, 236

Algebraic variables, 71, 73, 200, 209

Alias, 181, 182

AnalogSource component, 122, 149

Arrays, 60, 63, 123

Assignment Of Causality, 183, 186

Assistant for Selection of Tearing Variables, 198

# B

Bipartite graph, 184, 194

BLT matrix, 189, 191, 204

BODY,29,38,39,40,46,60,157,224

BOUNDs,29,34,150,168

# C

Calculation, 19, 69, 70, 72, 73, 74, 178, 214, 218, 239

Capacitor component, 178

Causality, 11, 20, 24, 27, 183, 184, 186, 187, 188, 191, 194

Class, 82, 175, 178, 243

Classification of variables, 186, 202

Cntrl.PI component, 129

CodeView,23,118

Compile, 24, 37, 44, 124, 125, 127, 150

COMPONENT,23,24,75,85,86,95

Components, 21, 84, 87, 91, 94, 97, 107, 118, 119, 146, 159, 163, 241

Condenser, 81, 87, 94

CONNECT, 96, 99, 173, 175

Connection with $\mathrm{C + + }$ ,232

Connection with MATLAB, 247

Connection with Microsoft Excel, 238

Construction parameters, 14

CONTINUOUS,24,48,53,57,61,64,65,67,75 76,85,86,176

CONTINUOUS section, 61

Continuous time models, 8

CONTROL_EXAMPLES, 117, 120, 127

Current time, 50

# D

DAE, 11, 200, 203

DASSL, 219, 225, 226

DATA,24,36,48,75,85,86,179,209

Data_Var, 179

Deck Applications, 227

DECLS,24,36,38,60,85,86

Default Partition, 27

DEFAULT_LIB,22,23,25

Derivative, 9, 44, 81, 178, 184, 200, 201, 216, 225

Derivative, 179, 180

DISCRETE,40,48,57,61,65

Discrete time models, 9

Draw connector, 123, 124, 127

# E

Earth, 81

EcoSetting,248

EcoToolBox,247

EditWatch,32

EL,23,24,27,53,69,72,120,122,124,173,232

ELECTRICAL_EXAMPLES,165,168

ELSEIF,67

Encapsulation, 11, 13, 14

END COMPONENT, 23, 24

ENDSEQUENTIAL,76

END WHEN, 41

ENUM,67,127,149,153,157,160,161

ENUMERATE,67

EQUAL,82,84,97,109,175,178

Equivalence classes, 175

Events, 10, 13, 19, 20, 34, 41, 47, 48, 65, 211, 212, 213, 245

EXPAND,63,64,215

EXPAND_BLOCK,63

Experiment, 1, 2, 4, 13, 24, 28, 29, 30, 33, 34, 38, 39, 40, 41, 43, 44, 46, 47, 49, 54, 55, 56, 67, 68, 69, 71, 72, 73, 74, 96, 125, 126, 127, 128, 129, 130, 150, 154, 155, 157, 161, 162, 166, 167, 168, 169, 170, 191, 194, 195, 211, 215, 216, 219, 224, 228, 229, 231, 238, 239, 242, 243, 246, 247, 248, 251

EXPLICIT, 209

# F

Files, 26, 35, 124, 175, 235, 236

FOR, 40, 43, 46, 63, 73

FOR loop, 40, 47

Force, 35, 52, 53, 54, 107, 108, 109, 110, 111, 114, 147, 150, 183, 200

FUNCTION, 60, 196

# I

Icons, 97, 101, 113

Identification, 7

IF,67,75,76

IMETHOD,219,224,226

IN,84,85,87,88,90,91,92,97,111,175,178

Incidence matrix, 187, 188, 189, 194, 201, 203, 204

Index of a System, 200

Induction, 81, 87

Inductor component, 93

Inheritance, 13, 14, 79, 91, 116

INIT,29,38,39,44,155

Instantiation, 11, 13

Integration methods, 219

Interfaces, 14, 17, 82, 119, 146

IS_A,92,176

Items, 25, 26, 27

# L

Library, 15, 17, 18, 22, 23, 25, 26, 35, 36, 44, 79, 80, 83, 84, 94, 95, 97, 98, 102, 106, 107, 108, 113, 115, 116, 117, 118, 119, 120, 121, 122, 124, 127, 129, 146, 147, 148, 149, 159, 160, 161, 162, 163, 164, 165, 168, 173, 191, 194, 195, 223, 228, 233, 235, 236, 238, 243, 246, 247, 249

LU, 214, 218, 225

# M

Mass, 35, 36, 52, 107, 108, 109, 110, 111, 113, 114, 147, 150, 183, 200, 205

MATLAB,247

Maximumtransversalalgorithm,189

MECHANICAL_EXAMPLES,148

Menu bar, 22, 35, 44

Model, 1, 2, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 19, 23, 24, 26, 27, 28, 30, 33, 34, 35, 40, 44, 46, 47, 48, 51, 52, 53, 54, 57, 65, 67, 70, 74, 75, 76, 115, 116, 120, 121, 122, 124, 125, 126, 130, 147, 148, 150, 154, 156, 160, 162, 163, 165, 167, 168, 169, 177, 183, 191, 198, 203, 209, 212, 213, 216, 227, 228, 232, 235, 239, 246, 248, 249, 250, 251

Modelling, 1, 11, 13, 53

# N

New experiment, 39

New Plot, 31, 38, 44, 45, 48, 54, 150, 162, 170

NEW_BRANCH,47

Newton-Raphson, 216

Numerical methods, 173, 213

# 0

ODE,11,219,220

OnePort, 110, 111, 112, 175, 176, 178, 179

OOM,1,11,12,13,14,15,19,20,79,91

OpenGL, 20

OUT, 60, 84, 124, 178

# P

Pantelides' Algorithm, 199, 200, 201, 202, 206

Parameters, 5, 13, 14, 20, 60, 75, 76, 85, 86, 88, 91, 92, 95, 105, 111, 122, 123, 127, 129, 148, 150, 152, 153, 156, 157, 173, 178, 179, 209, 236, 239, 251

Partition, 12, 27, 28, 29, 37, 41, 44, 48, 54, 65, 67, 69, 75, 96, 125, 127, 129, 130, 150, 154, 157, 161, 166, 169, 191, 194, 195, 197, 198, 208, 209, 212, 224, 228, 233, 235, 236

Pendulum, 205, 206

Physical modelling, 7

Play, 28, 32, 39, 44, 128, 129, 155, 231, 239, 243

Plot, 31, 42, 46, 125, 126, 156

Polymorphism, 14

Ports, 13, 14, 15, 20, 80, 82, 85, 92, 97, 100, 103, 105, 109, 110, 111, 119, 123, 124, 146, 154, 159, 162, 175, 176, 178

$\mathrm{P r i n t f()}$ ,216

Purpose, 15, 79, 84, 115, 120, 127, 129, 130, 158, 162, 170, 186, 219, 227, 232, 235, 238, 241, 243, 248, 249, 250

# R

ReadTable1D, 56

Reports, 33, 34

RESET,39,46

Resistance, 81, 85

Resistor component, 176, 178

RETURN, 60, 196

Reuse, 11, 13, 14, 15

RK4,219,224

# S

Schematic View, 23, 102, 118

SEQUENTIAL, 76

Simulate,1,9,54,60,66,67,69,94,96,102,115 120,127,128,147,150,164,194,216,248,249

Simulate in Monitor, 30, 44, 48, 128

Simulation, 2, 3, 5, 11, 12, 13, 14, 20, 21, 23, 24, 27, 29, 30, 32, 33, 34, 35, 38, 40, 41, 44, 46, 47, 49, 50, 51, 52, 54, 55, 61, 63, 67, 75, 80, 85, 94, 97, 106, 113, 114, 120, 123, 126, 129, 130, 150, 151, 155

156, 157, 158, 159, 162, 166, 169, 170, 171, 173, 183, 187, 205, 209, 212, 213, 216, 219, 224, 226, 227, 228, 229, 231, 232, 235, 236, 238, 239, 240, 242, 243, 244, 246, 248, 249

Simulation View, 23, 28, 37, 44, 118

SimulationAddIn,238,239,240

SimulationAddIn Toolbar, 238

SIMULINK,247

Singular systems, 200, 203

Singular Systems, 199

Singularity, 189, 204, 206

Source File, 23, 35, 44, 83, 84, 236

Spring, 52, 53, 54, 108, 109, 113, 114, 147, 148, 151, 152, 154, 156, 183

States, 44, 46, 73, 178, 200

STEADY,67,216

STEADY_NOK,67

STOP,41,130

SUM,82,83,84,109,175,178,215

System, 1, 2, 3, 4, 5, 7, 9, 12, 13, 14, 15, 19, 21, 23, 24, 43, 44, 45, 46, 47, 52, 53, 54, 55, 56, 58, 65, 66, 67, 68, 80, 107, 109, 111, 113, 114, 120, 125, 126, 127, 128, 130, 147, 148, 150, 152, 153, 156, 160, 166, 173, 178, 181, 182, 183, 184, 185, 187, 189, 193, 194, 195, 196, 197, 198, 200, 201, 202, 203, 204, 205, 206, 207, 209, 211, 214, 215, 217, 218, 219, 224, 225, 227, 228, 229, 238, 240, 244, 246

# T

T_ActuatorForce component, 149

T_FixedPosition component, 148

T_Spring component, 148

T_SpringDamper component, 148

T_Stop component, 148

TABLE_1D,53,56,153,157

Tearing, 155, 196, 197, 198, 199

Tearing variables, 155, 197

Terminals, 80, 81, 82, 84, 85, 86, 87, 89, 90, 92, 100, 107, 108, 109, 166, 170, 175

TF_2ndOrder, 119, 127

THERMAL_EXAMPLES,160

TIME,29,40,42,55,58,65,80,184,186,187,201 213,224

TOPOLOGY, 76, 95, 173

TSTOP,29,38,42,46,130,157,224

Turbine, 17, 18

Type,8,10,11,19,22,43,54,56,60,67,73 75,76,79,82,83,84,92,109,110,113 115,122,124,130,146,153,157,159,162 163,170,175,178,191,201,204,212,235 242

# U

UNITS, 54, 82

USE, 95, 106, 107

# V

Validate, 28

Version.el,36,106,107

View Reports, 33, 34

Views, 23

Virtual equations, 14

Viscous friction, 52, 108, 109, 110, 114, 147, 149, 150

Visual Basic, 238, 240, 241, 246, 247

Visual C++, 232, 233, 234, 235, 236

VoltageConstant, 163, 165, 176

VoltageSignal, 163, 168, 169

# W

Watchvariables,32,50

WHEN,41,57,61,65

Workspace, 21, 35, 44, 165

WRITE,216

# Z

ZeroPole, 119

ZONE,53,54,67

![](images/f101cd35d822ba6ad67dc5bbc5ce8b1f067a33d7fa96afe4b9e9b7dccfea3f7f.jpg)

The simulation of dynamic systems has become a powerful discipline for the design of products in a variety of scientific areas. EcosimPro is a modelling and simulation tool for multidisciplinary systems based on differential-algebraic equations (DAE) and discrete events. It can be used to model any system in areas such as control, fluid, thermal, mechanical, propulsion, etc.

The focus of this book is twofold:

- Professional, because it provides an introduction to dynamic modelling with EcosimPro for industrial environments   
Educational, since it may be used as support material in subjects related with modelling and simulation

Readers will learn how to graphically model new components with libraries that are provided with the tool. They will also learn how to easily create new components with a non-causal and object-oriented modelling language.

The book also provides examples to explain the algorithms used internally by the tool to generate a robust mathematical model, as well as the solvers used in the simulation.

The last chapter shows how to connect the models developed with EcosimPro to other environments such as Excel, C++ and carry out simulations from them.

EcosimPro is currently used by many companies and research centres, and it is especially noteworthy to indicate that it is the official tool of the European Space Agency (ESA) for the simulation of space propulsion systems and environmental control systems in manned ships.

Readers can download the examples in this book, as well as a free version of EcosimPro to practice, from www.ecosimpro.com/download.php.

Prentice Hall

is an imprint of

![](images/fc65c10487fa746c46661baef80861cddd1ddd2cd3eeda9219a4ce102e23fc5c.jpg)

www.pearsoneducacion.com

![](images/677082444fa263e129ed8b2190c8ba4804c548ae5216761655ec1988e70cfcf1.jpg)