## Usage

A typical `grid` looks like bellow:  
[[/images/example_grid.png]]

## Lifetime
Read the note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  

`get bound source {field}` is raised for each field and for each item and for each time the component is built.

## References
The following are the relevant properties of this component.

##### CurrentItem and CurrentItem.Data

##### ContextItem and ContextData
In a `grid` the `ContextItem` behaves differently than in a `form` because the `grid` can have more than one [`item`](#items).  
`ContextItem` is set to each [`item`](#items) before `get bound source {field}` for that item and during each build of the component, before building that item.  
By chaining `get bound source {field}` this property makes available item data, similar to [`CurrentItem`](#currentitem-and-currentitemdata) but for each [`item`](#items).  
That makes possible to set a [`DataSources`](#datasources) field with data related to other fields in the same item.  
Also `ContextData` is available to control properties expressions, as these are build during the item build. Even though the control properties expressions are evaluated later, after [`last-build`](#lifetime), they preserve the data that was set to their operands when they were built.   

##### Items