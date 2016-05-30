What we have learned so far about how automatic layout in Eclipse works was comparatively straightforward: the diagram layout engine looks for a diagram layout connector to get its hands at a configured KGraph, invokes the recursive graph layout engine, and asks the diagram layout connector to apply the results back to the original diagram. As you will have guessed, things _can_ become quite a bit more complex than that.

On this page, we look at two more complex layout configurations:

1. Using parameters to control the layout process.
1. The layout configuration manager.


# Parameters

The `Parameters` class is used to control how layout is executed on a graph. So far, we have only looked at doing a single layout pass over a graph. Parameters allow to add further layout runs afterwards, with the result of one layout run fed into the next. To see why this may be interesting, let's take a layout algorithm that places nodes just the way you like it, but produces edge crossings or slanted edges. Parameters would allow us to add a specialized edge routing algorithm that takes care of producing proper edge routes.

Let us examine the `Parameters` class a bit more closely. Here's what it can do:

* It lets you specify layout runs. Of course, each layout algorithm may expect the graph to be configured differently, so each layout run is specified by adding a `LayoutConfigurator` that is used to configure layout options on the graph before the next layout algorithm is run. **TODO: Describe how to add layout runs and configure stuff.**

* TODO: Write about global settings.


# Layout Configuration Management



