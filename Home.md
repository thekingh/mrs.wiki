**MRS: Visualizer Design Doc**

**Introduction**

Problem Statement

Our goal is to produce a 2-D visualization of the efficient reconfiguration of modular robots. Given a source robot, S, we will animate, at the unit level, the transformation to a target robot, T, shape.

Robot Description

A modular robot is, at the most basic level, composed of units with side length m and arms extending from each side of length m/2. These arms can extend or retract and connect to neighboring units. When an arm is extended and connected to a neighboring unit, this is a length m connection.

![](http://imgur.com/nVsNplA)

_Unit block representation_

The robots are broken into modules, which consist of n\*n units, and perform certain macro movements, such as sliding. The interior connections between units in the module, when expanded have the same length as an individual module.

![](http://imgur.com/73ODAWm)![](http://imgur.com/vZxwT1S)

_Expanded and contracted 2\*2 robot modules_

A robot can most easily be thought about of as a collection of modules, which through macro motions can reconfigure into another robot. The modules are a way of abstraction that also allow for moves to be defined on those modules.

![](http://imgur.com/PndYW3O)![](http://imgur.com/BhiTBxd)

_Small robot made up of 3 (2\*2) modules. and a module view of the robot, which abstracts away the units._

**Visualizer Overview**

Technology

The visualizer will be built using Processing, which gives easy 2-D representation of the shapes we need, giving more time to focus on the robot algorithms, not managing visualizations

Model/View

We have chosen to separate the model and the view of the robot, taking Processing out of the representation of the robot. The model will contain all of the logic for the representation of the robot, it's units, modules, and potential movements, as well as reconfiguration algorithms.

**Model**

**Representation**

Overview

We use both a spatial and relational representation of the robot (relative to both Modules and Units).  We represent these Modules and Units as subclasses of a Node class, and we use an edge between two nodes to allow a Graph of both Units and Modules.

We also use a Grid representation, in which we store GridObjects, either a Node (Module or Unit) or Edge and their cartesian coordinate relative to some arbitrary node "master" which is used as the origin..

The primary representation is the Graph, but the Grid proves useful for finding potential connected modules and printing of the robot, and in the future for Processing, so we created a Graph method to transform a graph of Nodes of either subtype and Edges into a Grid.

**Abstract Robot Representation**

![](http://imgur.com/d2TBVqK)

Pictured above is the basic class structure that represents the Robot and how Algorithms interact with the Units and Modules. Each Algorithm modifies the Robot through basic operations like connections, disconnections, contractions, and extensions between Modules or Units.

A robot uses two different representations, spatial and relational to reduce the overall time complexity of the visualization. It takes O(n) time to convert from a S → R and O(n) time to convert from R → S. It takes O(1) time to perform a "movement" in R, but takes O(n) time to find a node's neighbor in R. It takes O(n) time to perform a "movement" in S, but takes O(1) time to find a node's neighbors that aren't connected by an Edge, but are close enough to be, in S.

The Robot is abstractly represented by two graphs, the ModuleGraph and the UnitGraph, which both have essentially the same structure. The UnitGraph consists of Units as Nodes and their arms as Edges, which can change length depending on whether they are extended or contracted. The connections between Units are exactly that in the representation of the Robot.

The Graphs can be traversed, given their planar form, to transform them into the Grid representation. The UnitGrid and ModuleGrid are Cartesian space representation of the Robot, that map all of the pieces, including arms, to Cartesian coordinates, which are used in the visualization as well as various operations in algorithms.

A State instance can be created from this UnitGrid, which is a JSON representation of the robot, which can be saved to a file. The Visualizer then reads these files and the JSON is unpacked to produce the Robot in the space based on their Cartesian space locations.

**Movements/Parallelization**

Overview

Robot reconfiguration is most easily reasoned about and represented by macro movements at the Module level. For example, abstracting the units to the Module level:

![](http://imgur.com/kTilqHA)![](http://imgur.com/E73Ncpw)

In this case the top Module can slide to the right using a constant number of moves. The moves consist of expansions and connections/disconnections of unit arms in the Module.

In a robot with many modules, when possible macro motions will be run in parallel. Imagine a robot with a Module at one side that needs to slide down while one on the other side slides up. These movements need to be represented in parallel.

![](http://imgur.com/tNUPoRf)

In this image, modules 10 and 15 could both be slid left in parallel, given their position.

At a smaller level, macro motions consist of a series of parallel arm movements and connections of Units within Modules, and thus also need to represented as such. Looking at a slide, for example, it may consist of s1, s2, and s3 (all sub parts of the move that can be executed in parallel and should be rendered as such in the visualization), where s1 involves contracting the bottom two modules, s2 attaches the right edge of the top module to the right most bottom and disconnects the left edge, then s3 expands the bottom. Then half the slide has been performed.

![](http://imgur.com/LnOqo8W)

The image is from a paper from our sponsor, Greg Aloupis, that shows some of the steps of a Slide macro motion, at the Unit level, on an expanded and contracted robot. This illustration is just to provide a better idea of some of the sub steps of motions and how the sub steps can be parallelized.

This parallelization of movements was accomplished using the ParallelMove class, which will be described more in the next section.





**Algorithm Representation**

 ![](data:image/*;base64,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)

Pictured above is a flowchart depicting how Algorithms are built in our application. We illustrate the example with the combing reconfiguration algorithm. The Combing algorithm is an extension of the Algorithm abstract class, which allows for the running of an Algorithm. An Algorithm can be composed of subalgorithms of a series of ParallelMoves.

The Combing algorithm is comprised of the Melt algorithm and the CombToLine algorithm, which can both be reversed for the back half of the algorithm. These subalgorithms are then comprised of a series of ParallelMoves. ParallelMoves are a series of Movements, which are executed in parallel timestep by timestep.

The Melt algorithm is composed of many Sliding ParallelMoves. We can have, say, 10 slides, which all need to be run and visualized at the same time, and the ParallelMove allows step 1 of all slides to be executed, then step 2 of all slides, and so on.

The Slide is an implementation of a Movement, which modifies the Robot through functions on Units and Modules, which we described in the previous section.



**Model Class Structure**

Below we will provide a brief outline of the structure of packages and classes in the model. It is broken into three different packages:

1. 1.)ralgorithm: contains classes that directly relate to reconfiguration of the robot (i.e. Movements or Algorithms)
2. 2.)rgraph: classes that relate to the representation of the robot (i.e. Graphs and Grids)
3. 3.)rutils: utility classes for the model (i.e. Coordinate)

The macro motions and algorithms discussed and implemented were defined by Aloupis, et. Al.

**ralgorithm**

Algorithm

Abstract class, which defines a reconfiguration algorithm or a major movement within a robot. Can be made up of subalgorithms or ParallelMoves and runs by always determining the next set of moves which should be run and then running them.

CombToLine

Extends an algorithm and transforms a fully combed Robot (i.e. all possible pieces have slid down as far as possible), and uses the ExpandedOneTunnel to move all Units into a single line.

Combing

Transforms a source Robot, s, into a target robot, T using the combing algorithm, created by Greg Aloupis, et. Al.

ConnectAll

Implementation of a Movement. Connects all Units and Modules within a unit distance of each other. Normally used after a series of movements because they may bring connectable pieces close together.

ContractAll

Implementation of a Movement that contracts all arms in the Robot to create a tightly packed Robot.

Elevator

Implementation of a Movement. Defines a complex macro motion in which a "bridge" spanning two "towers" can be moved along the towers in constant time.

ExpandAll

 Implementation of a Movement that expands all of the Unit arms in the Robot.

ExpandedOneTunnel

Implementation of a movement that "tunnels" a Module through other Modules following a one turn path to end up in a new location.

MakeTunnel

Implementation of a movement that creates a disconnection of Modules in a certain direction so that the Modules may be moved relative to the root of the tunnel without breaking the Robot.





Melt

Extends the algorithm class with the melting part of the combing algorithm, where all of the Modules are slid down as far as possible in their column. The end result of this is a fully melted, or "combed" shape.

Movement

 Interface for which to define macro motions, requiring a step() and finalize() method.

ParallelMove

Allows for a list of Movements to be run in parallel, each step of a ParallelMove consists of a step of all of the Movements in the ParallelMove. This allows multiple Slides, for example, to be run in different parts of the Robot at the same time.

Slide

Implementation of a Movement that allows one module to slide in some direction relative to two others.

Staircase

Implementation of a movement that transforms a m\*n rectangle of modules into and n\*m rectangle.

Wall

Representation of a row of modules that can be moved down through the Robot, as blocks that can slide with the wall do. This makes up a key component of the melting algorithm.



**rgraph**

Edge

A connection between two Nodes that can have some length to it, either expanded or contracted.

Graph

A graph is a collection of Nodes and Edges (connection between the nodes), allowing us to represent both a graph of Modules and one of Units. The relational representation allows for the quick movement of edges and reconfiguration of modules and edges.

Grid

The Grid is a spatial representation containing a width and a height and a 2d grid of Objects that makes use of Inheritance to print properly. We also use this Grid to find Modules that are close enough together to find a potential edge between or to determine relative location of Nodes quickly



GridObject

A grid object combines an Object, which will be either a Node (Unit/Module) or an Edge and its Coordinate position, where it will be stored in the Grid and drawn.

Node

Can be thought of as a Graph object. The Node is an abstract class that will be representative of either a unit or a module in the robot. The node has a constant number of Edges (in this case 4, one on each side of the square), which can be added to the Node in any direction.

Unit

A Unit extends a Node and represents the most basic building blocks of the robot. It just uses the four Edge connections from the nodes to represent the connections to potential neighboring Units.

Module

A Module also extends a Node and therefore can have connections between neighboring modules. It has it's four units contained in the representation and a set of the interior edges (those that don't connect to other modules) between the Units. A module also has the ability to enclose another Module within itself.



Robot

A robot combines all representations of the Robot, including a UnitGraph, a ModuleGraph, a UnitGrid, and a ModuleGrid. The ModuleGraph and UnitGraph are constant representations, where the others are updated and created relative to it.

State

Represents a snapshot state of the Robot by capturing locations and objects at those locations, and can be exported to JSON.

**rutils**

Coordinate

 A pair of integers that represents a Cartesian location

Direction

Static class, which allows for operations on an integer direction, such as opposite, left, or right.

Pair

 A pair of objects



RobotStats

A debug class that prints out some statistics about the number of connections and edge types in a Robot



**Testing**

We also provide some testing utility that makes it easy to define Robots, run movements on the Robots and then compare actual states to expected states for correctness testing.

The testing functions are mostly comprised in the static **TestHelper** class. The TestHelper class allows for the creation of a robot from an integer array. Each integer will represent a Module in the Robot and all neighboring integers will be connected (the robot can either be expanded or contracted depending on parameters). The Robot is produced to look the same, visually, as the definition of an integer would on the screen. For example:

 int[][] bot = {{1,0,1},

          {1,0,1},

          {1,1,1}};

 Robot r = TestHelper.makeBot(bot);

The above code will make a connected Robot out of 7 Modules in the shape of a u, looking exactly as it does in the code.

After forming a robot like that we can then define Movements or Algorithms, etc. to happen on the Robot. The TestHelper class then provides methods for running full moves, running partial moves for n steps, and running moves and displaying the Unit representation of the Robot on the command line as the Movement is run. We also allow for Movements or Algorithms to be run to generate a list of States and then can display those states on the command line.

The command line printing is pretty primitive, and just prints an ascii representation of the units and their edges, and can also print the module representation. The command line printing offers a nice, fast way to see the States and determine if anything went wrong in testing, visually.

During the running of the Movements or Algorithms we provide methods in the Robot to check if connectedness has been maintained through every step of the operation. This ensures that we have not lost contact to any units during the disconnections and connections that are likely happening in the Robot.

Lastly, we provide a method to verify that the final shape is the expected shape. We can define the expected final Robot using the integer array again. Then perform the movement on the initial Robot to transform it and pass that Robot along with the expected final Robot to the TestHelper to verify that the Robot have the same Unit and Module shapes and connections.

We also provide a RobotStats class, which was discussed in the rutils package, that reports statistics about neighbors and connections of the Robot, which may be helpful if verification fails and the command line states are not a good enough indicator to find the bug.

**Checking For Correctness**

We will assume that our customer is well versed in the field, we assume that they will do most of the checking on what is possible and what isn't. Therefore, our visualizer will attempt to process any move given by the user (or algorithm of the user as the case may be). While simple input checking will be done for some of the more complicated functions, perform slide, push in etc., there will be many possible cases when the user gives "bad" input for some reason and the visualizer will attempt to perform it, allowing the user to break the model. In a real world application this would be less than optimal as it may allow a user to break a physical object, such as putting an arm in the same place as another node.

The program is primarily used for testing new reconfiguration algorithms. It must allow for any possible moves and preferably easily extend to other unit configurations. This is why we provide the connectedness checking, for example, so that we can allow for anything to be attempted, but can report failures on such fronts if they arise and choose to use the connectedness checker to detect them.

**Sources**

Below are the two papers that define many of the Movements and Algorithms we implemented in the reconfiguration of the modular robots.

Aloupis, Greg, et al. "Linear reconfiguration of cube-style modular robots." _Computational geometry_ 42.6 (2009): 652-663.

Aloupis, Greg, et al. "Reconfiguration of cube-style modular robots using O (logn) parallel moves." _Algorithms and Computation_. Springer Berlin Heidelberg, 2008. 342-353.