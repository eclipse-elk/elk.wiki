While layout algorithms [[can be called directly|Using Algorithms Directly]], it is usually a better idea not to do so except in the simplest of cases. There are several reasons for that:

1. When calling a layout algorithm directly, your code is hardwired to that implementation and looses a bit of flexibility.

1. Most importantly, as graphs get more complex there are more and more details to be aware of when executing layout. This is especially true for compound graphs: graphs with nodes that contain further graphs themselves.

The best way to invoke automatic layout is through a fully-fledged implementation of `IGraphLayoutEngine`. ELK provides a convenient implementation: the `RecursiveGraphLayoutEngine`.
