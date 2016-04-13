This section of the documentation is meant for tool developers who simply want to add automatic layout capabilities to their tool. Despite of its name, the Eclipse Layout Kernel is not limited to Eclipse-based applications, but can also be used in pure Java applications and even in JavaScript applications (although this is not yet available in ELK itself).


# Three Layers of Layout Goodness

At its basic, ELK is structured in three layers, each adding more convenience functionality to lower layers:

[[graphics/layout_layers.png|alt=ELK Layers]]

Let's briefly look at each layer in turn.

## Basic Layer

The basic layer contains the basic core functionality of the Eclipse Layout Kernel:

1. The KGraph data structure. This is the data structure used by ELK to describe the graphs to compute layouts for, complete with nodes, edges, ports, and labels. Each graph element can be annotated with layout properties that influence the way the graph is laid out. Also, each graph element can be annotated with miscellaneous data that we don't care about, but you might.

2. Layout algorithms. This is what you came here for. Our layout algorithms are implemented on top of our graph data structure, and are pure Java implementations.

All of this is pure Java code, and the only library dependencies here are the _Eclipse Modeling Framework_ (which also works in pure Java applications without Eclipse) and _Google Guava_. Layout configuration is done by annotating graph elements with layout properties, nothing else. All that other configuration magic is added by the upper layers.

## Not Quite As Basic Layer

## Advanced Layer