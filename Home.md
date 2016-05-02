***MRS: Visualizer Design Doc***

**Introduction**

*Problem Statement*

Our goal is to produce a 2-D visualization of the efficient reconfiguration of modular robots. Given a source robot, S, we will animate, at the unit level, the transformation to a target robot, T, shape.

*Robot Description*

A modular robot is, at the most basic level, composed of units with side length m and arms extending from each side of length m/2. These arms can extend or retract and connect to neighboring units. When an arm is extended and connected to a neighboring unit, this is a length m connection.

![](http://i.imgur.com/nVsNplA.png)

_Unit block representation_

The robots are broken into modules, which consist of n\*n units, and perform certain macro movements, such as sliding. The interior connections between units in the module, when expanded have the same length as an individual module.

![](http://i.imgur.com/73ODAWm.png)![](http://i.imgur.com/vZxwT1S.png)

_Expanded and contracted 2\*2 robot modules_

A robot can most easily be thought about of as a collection of modules, which through macro motions can reconfigure into another robot. The modules are a way of abstraction that also allow for moves to be defined on those modules.

![](http://i.imgur.com/PndYW3O.png)![](http://i.imgur.com/BhiTBxd.png)

_Small robot made up of 3 (2\*2) modules. and a module view of the robot, which abstracts away the units._

**Visualizer Overview**

*Technology*

The visualizer will be built using Processing, which gives easy 2-D representation of the shapes we need, giving more time to focus on the robot algorithms, not managing visualizations

*Model/View*

We have chosen to separate the model and the view of the robot, taking Processing out of the representation of the robot. The model will contain all of the logic for the representation of the robot, it's units, modules, and potential movements, as well as reconfiguration algorithms.

**Model**

**Representation**

*Overview*

We use both a spatial and relational representation of the robot (relative to both Modules and Units).  We represent these Modules and Units as subclasses of a Node class, and we use an edge between two nodes to allow a Graph of both Units and Modules.

We also use a Grid representation, in which we store GridObjects, either a Node (Module or Unit) or Edge and their cartesian coordinate relative to some arbitrary node "master" which is used as the origin..

The primary representation is the Graph, but the Grid proves useful for finding potential connected modules and printing of the robot, and in the future for Processing, so we created a Graph method to transform a graph of Nodes of either subtype and Edges into a Grid.

**Abstract Robot Representation**

![](http://i.imgur.com/d2TBVqK.png)

Pictured above is the basic class structure that represents the Robot and how Algorithms interact with the Units and Modules. Each Algorithm modifies the Robot through basic operations like connections, disconnections, contractions, and extensions between Modules or Units.

A robot uses two different representations, spatial and relational to reduce the overall time complexity of the visualization. It takes O(n) time to convert from a S → R and O(n) time to convert from R → S. It takes O(1) time to perform a "movement" in R, but takes O(n) time to find a node's neighbor in R. It takes O(n) time to perform a "movement" in S, but takes O(1) time to find a node's neighbors that aren't connected by an Edge, but are close enough to be, in S.

The Robot is abstractly represented by two graphs, the ModuleGraph and the UnitGraph, which both have essentially the same structure. The UnitGraph consists of Units as Nodes and their arms as Edges, which can change length depending on whether they are extended or contracted. The connections between Units are exactly that in the representation of the Robot.

The Graphs can be traversed, given their planar form, to transform them into the Grid representation. The UnitGrid and ModuleGrid are Cartesian space representation of the Robot, that map all of the pieces, including arms, to Cartesian coordinates, which are used in the visualization as well as various operations in algorithms.

A State instance can be created from this UnitGrid, which is a JSON representation of the robot, which can be saved to a file. The Visualizer then reads these files and the JSON is unpacked to produce the Robot in the space based on their Cartesian space locations.

**Movements/Parallelization**

*Overview*

Robot reconfiguration is most easily reasoned about and represented by macro movements at the Module level. For example, abstracting the units to the Module level:

![](http://i.imgur.com/kTilqHA.png)
In this case the top Module can slide to the right using a constant number of moves. The moves consist of expansions and connections/disconnections of unit arms in the Module.

![](http://i.imgur.com/E73Ncpw.png)
This is an example of how some movements are defined. For, example the expanded and contracted slides are outlined above.

In a robot with many modules, when possible macro motions will be run in parallel. Imagine a robot with a Module at one side that needs to slide down while one on the other side slides up. These movements need to be represented in parallel.

![](http://i.imgur.com/tNUPoRf.png)

In this image, modules 10 and 15 could both be slid left in parallel, given their position.

At a smaller level, macro motions consist of a series of parallel arm movements and connections of Units within Modules, and thus also need to represented as such. Looking at a slide, for example, it may consist of s1, s2, and s3 (all sub parts of the move that can be executed in parallel and should be rendered as such in the visualization), where s1 involves contracting the bottom two modules, s2 attaches the right edge of the top module to the right most bottom and disconnects the left edge, then s3 expands the bottom. Then half the slide has been performed.

![](http://i.imgur.com/LnOqo8W.png)

The image is from a paper from our sponsor, Greg Aloupis, that shows some of the steps of a Slide macro motion, at the Unit level, on an expanded and contracted robot. This illustration is just to provide a better idea of some of the sub steps of motions and how the sub steps can be parallelized.

This parallelization of movements was accomplished using the ParallelMove class, which will be described more in the next section.





**Algorithm Representation**

![](http://i.imgur.com/LnOqo8W.png)

Pictured above is a flowchart depicting how Algorithms are built in our application. We illustrate the example with the combing reconfiguration algorithm. The Combing algorithm is an extension of the Algorithm abstract class, which allows for the running of an Algorithm. An Algorithm can be composed of subalgorithms of a series of ParallelMoves.

The Combing algorithm is comprised of the Melt algorithm and the CombToLine algorithm, which can both be reversed for the back half of the algorithm. These subalgorithms are then comprised of a series of ParallelMoves. ParallelMoves are a series of Movements, which are executed in parallel timestep by timestep.

The Melt algorithm is composed of many Sliding ParallelMoves. We can have, say, 10 slides, which all need to be run and visualized at the same time, and the ParallelMove allows step 1 of all slides to be executed, then step 2 of all slides, and so on.

The Slide is an implementation of a Movement, which modifies the Robot through functions on Units and Modules, which we described in the previous section.



**Model Class Structure**

Below we will provide a brief outline of the structure of packages and classes in the model. It is broken into three different packages:

1. ralgorithm: contains classes that directly relate to reconfiguration of the robot (i.e. Movements or Algorithms)
2. rgraph: classes that relate to the representation of the robot (i.e. Graphs and Grids)
3. rutils: utility classes for the model (i.e. Coordinate)

The macro motions and algorithms discussed and implemented were defined by Aloupis, et. Al.

**ralgorithm**

*Algorithm*

-Abstract class, which defines a reconfiguration algorithm or a major movement within a robot. Can be made up of subalgorithms or ParallelMoves and runs by always determining the next set of moves which should be run and then running them.

*CombToLine*

-Extends an algorithm and transforms a fully combed Robot (i.e. all possible pieces have slid down as far as possible), and uses the ExpandedOneTunnel to move all Units into a single line.

*Combing*

-Transforms a source Robot, s, into a target robot, T using the combing algorithm, created by Greg Aloupis, et. Al.

*ConnectAll*

-Implementation of a Movement. Connects all Units and Modules within a unit distance of each other. Normally used after a series of movements because they may bring connectable pieces close together.

*ContractAll*

-Implementation of a Movement that contracts all arms in the Robot to create a tightly packed Robot.

*Elevator*

-Implementation of a Movement. Defines a complex macro motion in which a "bridge" spanning two "towers" can be moved along the towers in constant time.

*ExpandAll*

-Implementation of a Movement that expands all of the Unit arms in the Robot.

*ExpandedOneTunnel*

-Implementation of a movement that "tunnels" a Module through other Modules following a one turn path to end up in a new location.

*MakeTunnel*

-Implementation of a movement that creates a disconnection of Modules in a certain direction so that the Modules may be moved relative to the root of the tunnel without breaking the Robot.


*Melt*

-Extends the algorithm class with the melting part of the combing algorithm, where all of the Modules are slid down as far as possible in their column. The end result of this is a fully melted, or "combed" shape.

*Movement*

-Interface for which to define macro motions, requiring a step() and finalize() method.

*ParallelMove*

-Allows for a list of Movements to be run in parallel, each step of a ParallelMove consists of a step of all of the Movements in the ParallelMove. This allows multiple Slides, for example, to be run in different parts of the Robot at the same time.

*Slide*

-Implementation of a Movement that allows one module to slide in some direction relative to two others.

*Staircase*

-Implementation of a movement that transforms a m\*n rectangle of modules into and n\*m rectangle.

*Wall*

-Representation of a row of modules that can be moved down through the Robot, as blocks that can slide with the wall do. This makes up a key component of the melting algorithm.



**rgraph**

*Edge*

-A connection between two Nodes that can have some length to it, either expanded or contracted.

*Graph*

-A graph is a collection of Nodes and Edges (connection between the nodes), allowing us to represent both a graph of Modules and one of Units. The relational representation allows for the quick movement of edges and reconfiguration of modules and edges.

*Grid*

-The Grid is a spatial representation containing a width and a height and a 2d grid of Objects that makes use of Inheritance to print properly. We also use this Grid to find Modules that are close enough together to find a potential edge between or to determine relative location of Nodes quickly


*GridObject*

-A grid object combines an Object, which will be either a Node (Unit/Module) or an Edge and its Coordinate position, where it will be stored in the Grid and drawn.

*Node*

-Can be thought of as a Graph object. The Node is an abstract class that will be representative of either a unit or a module in the robot. The node has a constant number of Edges (in this case 4, one on each side of the square), which can be added to the Node in any direction.

*Unit*

-A Unit extends a Node and represents the most basic building blocks of the robot. It just uses the four Edge connections from the nodes to represent the connections to potential neighboring Units.

*Module*

-A Module also extends a Node and therefore can have connections between neighboring modules. It has it's four units contained in the representation and a set of the interior edges (those that don't connect to other modules) between the Units. A module also has the ability to enclose another Module within itself.


*Robot*

-A robot combines all representations of the Robot, including a UnitGraph, a ModuleGraph, a UnitGrid, and a ModuleGrid. The ModuleGraph and UnitGraph are constant representations, where the others are updated and created relative to it.

*State*

-Represents a snapshot state of the Robot by capturing locations and objects at those locations, and can be exported to JSON.

**rutils**

*Coordinate*

-A pair of integers that represents a Cartesian location

*Direction*

-Static class, which allows for operations on an integer direction, such as opposite, left, or right.

*Pair*

-A pair of objects


*RobotStats*

-A debug class that prints out some statistics about the number of connections and edge types in a Robot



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