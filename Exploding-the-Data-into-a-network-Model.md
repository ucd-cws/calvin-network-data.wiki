The Calvin Network Data is meant to be close to a representation of a physical water system.  This is not equivalent to the network model that is commonly employed with the CalVIN database.  In order to create a network model, certain nodes must be exploded into more basic components. 

## Sinks

There are about 100 Links or Nodes with a sink.  If the sink with a node, then 
 1) Create a new node called ```Sink<prmname><id>```, where <prmname> is the node prmname and <id> is the local identifier for the sink.
 2) create the link ```<prmname>_Sink<prmname><id>``` and use the bounds and cost associated with the sink entry.

If the sink is associated with a link, then:
 1) Create a new node called ```SinkJunction<prmname><id>```, where <prmname> is the link prmname (with the underscore removed) and <id> is the local identifier for the sink.
 2) Make the terminus of the original link this new node, and add a link from this new node to the original terminus.
 3) Create a new node called ```Sink<prmname><id>```, with underscore in prmname removed
 4) create the link ```SinkJunction<prmname><id>_Sink<prmname><id>``` and use the bounds and cost associated with the sink entry.

## Calibration Nodes



## Agricultural Demands

The Agricultural Demand node is one of the more complex components of the system.  An agricultural demand is shown as a single node.  All Ag Demands are an ```A``` followed by a three decimal number. 

 ![Ag Demand](https://docs.google.com/drawings/d/1Dz5bDC0e6UNxb5MpwXcxPk9sAWYmev3APoO2of2VPes/pub?w=960&h=720) |
 --- |
 *Agricultural Demand Node* |

But the network diagram is considerably more complex.

 ![Exploded Ag Demand](https://docs.google.com/drawings/d/1yW3_FJY-xE4RYsLGnxjHyKcfya16ueZ7Rapz8MnAphk/pub?w=960&h=720) |
 --- |
 *Exploded Agricultural Demand Node* |

To create the exploded version, we use the extra components of the *Ag Demand* node type. Let's call a particular Ag Demand node, ```aXXX```, then the following rules apply.

* The amplitude in ```HSUXXX_AXXX``` is that link's amplitude.
* The amplitude in ```AXXX_HUXXX``` is taken from ```ag.reuse```
* 
