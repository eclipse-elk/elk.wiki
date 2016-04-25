Once everything is set up, it is time to actually implement your algorithm. The problem your layout algorithm has to solve can be summarized as follows: given an input graph (possibly with existing coordinates), compute coordinates for all graph elements and routings for all edges (subject to layout properties the graph is annotated with) and annotate the layout graph accordingly. Note that the input graph defines the layout problem, but also carries the resulting coordinate assignment after your algorithm has executed.

While developing your algorithm, you will regularly switch back and forth between doing that and changing [[your metadata|ELK Metadata Language]].


# Your Algorithm's Main Class

However many classes a layout algorithm consists of, it always provides one entry class that inherits from `AbstractLayoutProvider` and implements the single most important method for your algorithm:

```java
void layout(KNode layoutGraph, IElkProgressMonitor progressMonitor);
```

The `layoutGraph` parameter defines the layout problem to be solved and will be annotated by your algorithm with the resulting coordinates. The `progressMonitor` parameter should be used to track progress and check if the user wants to cancel the layout operation.

There are two more methods your algorithm can, but does not have to implement:

* `void initialize(String parameter);`

    This method can be used to initialize data structures and prepare things. This method is called exactly once when an instance of your `AbstractLayoutProvider` subclass is created. Note that a single instance of your class can be used for multiple layout runs.

    The `parameter` parameter is a bit tricky. Most layout algorithms won't have any need for it, but some may adjust their behavior depending on its value. One example is our interface to the [Graphviz](http://www.graphviz.org/) library that provides different layout algorithms. We only implement a single subclass of `AbstractLayoutProvider`, but each instance is passed a parameter value that indicates which of the Graphviz algorithms it will execute when the `layout(...)` method is called. Of course, which parameter to pass must be defined in [[your metadata file|ELK Metadata Language]] (see the metadata documentation for details).

* `void dispose();`

    Called before your `AbstractLayoutProvider` subclass is thrown towards the garbage collector.


# Accessing Layout Options


