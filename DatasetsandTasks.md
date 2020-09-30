# Datasets and Tasks
## Definition
The MWV defines a dataset as a container of information in which we can create new tasks from, or create visualizations of. For example, using a vtk vector field dataset, we can create various tasks such as streamline tracing and volume rendering, or we can render a bounding box based on the vectorfield data.

A task is a collection of parameters that will be sent to the server for processing. The successful result of executing a task will be another dataset that you can use to visualize or create a new task from. For example, when a trace streamline task is created, the result will be a streamlines dataset. You can visualize the dataset to see the streamlines, or use the dataset to create new tasks such as streamline analysis.

## How to know which is which?

The treeview will show the dataset and task as one and the same.

![treeview](treeview.png)

For the above example, cylinder3D.vtk is a root node, so it is only a dataset, but all of its children are both a dataset and a task. The streamline_trace_vtk node is the streamline task derived from the cylinder3D.vtk dataset, and it is also represent the streamlines dataset resulted from executing the task. By selecting the streamline_trace_vtk node you are telling the MWV to select both the streamline trace task and the streamline dataset it creates!