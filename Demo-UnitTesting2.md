**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo: UnitTesting

The sources are [here](../tree/master/Test/UnitTesting).

This NUnit project is used to test the **Net.Leksi.RuntimeAssemblyCompiler** library itself.

We try to cover as much code as possible with the test, in addition, we create a directed graph, the vertices of which are the classes whose sources are generated during the test, and the directed edges are the _aggregation_ relations. To avoid looping, which will lead to a compilation error, we first build a tree in which all internal vertices have 3 incoming edges, and then add some number of edges, making sure that there is no cycle. The terminal nodes spawn temporary projects that create NuGet packages, the other nodes spawn projects that are added to projects that contain container classes for them.
Also, to make it even scarier, each class aggregates itself. We limit ourselves to 5 levels of the initial tree (that is, from each leaf to the root - the compiled project, leads a path of 4 edges) so that the test completes in a reasonable time.

After building the project graph and compiling first the packages, then the root (for the initial tree) project, we build the object graph, limiting the number of objects of each type to avoid looping due to the fact that each class aggregates itself.

As a result, the test passes:

![Screenshot 2023-08-11 221937](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/1f28c988-4c0d-4013-8ccc-255203472eff)

and the coverage is acceptable (it cannot be increased due to the inability to test the `IsUnitTesting = false` mode).

![Screenshot 2023-08-11 222300](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/5126f593-d1e1-4eef-a3ff-d3a5a479f6ab)

We will consider as a bonus that the generated projects are fully covered)

![Screenshot 2023-08-11 222633](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/7ca3d0b7-c655-4842-9555-dfa9d55eab28)



**Before:** ([Demo:WebApp](Demo-WebApp2)) **Start:**([Overview](Overview2))