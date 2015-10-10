## Usage
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form.  
This is a [working component](About-components#working-components).  
The `form` is meant to allow the user to perform CRUD operations on data, but does not execute those operations on the database. For this to happen the operations must be chained to the database operations component [`commander`](commander).

A typical `form` looks like bellow:
[[/images/example_form.png]]

## Lifetime
Read the note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  
The `form` milestones:  

1.  `firstload` is a [specific milestone](About-components#component-specific-milestones). It occurs only when the screen is first loaded or if the screen is re-loaded, such as when a navigation to itself happens. At this point the component is ready to perform any flow.
2. `get bound sources` is a [specific milestone](About-components#component-specific-milestones) that requests for the [`DataSources`](#datasources) to be set. This milestone is raised twice, once for each time the component is built. The first time is before `firstload`. The last time is after `last-build`
3. `get bound source {field}` is a [specific milestone](About-components#component-specific-milestones) raised by `get bound sources` for each `{field}` in [`DataSources`](#datasources). At this point the [`ContextData`](#contextitem-and-contextdata) has been loaded.  
4. `item` is a [special milestone](About-components#component-specific-milestones) that notifies when a `CurrentItem` is set
5. `view` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `view`](#command) has been done. 
6. `edit` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `edit`](#command) has been done.
7. `save` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `save`](#command) has been done.
8. `save-insert` is a [special milestone](About-components#component-specific-milestones) that notifies when the save operation requires the storage to carry on the operation. It occurs after `save` command was given and when the component is in the `completion` phase and if the record is new i.e. created with `insert`. E.g. can be chained with `commander.ExecuteKey = {some table}_insert`
9. `save-update` is a [special milestone](About-components#component-specific-milestones) that notifies when the save operation requires the storage to carry on the operation. It occurs after `save` command was given and when the component is in the `completion` phase and if the record is not new i.e. was set by [`ReceiveData`](#receivedata). E.g. can be chained with `commander.ExecuteKey = {some table}_update`
10. `saved` is a [special milestone](About-components#component-specific-milestones) that notifies when the actual save operation has been performed
11. `delete` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `delete`](#command) has been done.
12. `save-delete` is a [special milestone](About-components#component-specific-milestones) that notifies when the delete operation requires the storage to carry on the operation. It occurs after the `delete` command was given and when the component is in the `completion` phase. E.g. can be chained with `commander.ExecuteKey = {some table}_delete`
13. `deleted` is a [special milestone](About-components#component-specific-milestones) that notify when the actual delete operation has been performed
14. `insert` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `insert`](#command) has been done. 
15. `reset` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `reset`](#command) has been done. 
16. `last-build` occurs in the `completion` phase right before the component is built the second time but after the CRUD operations were completed. This is the latest point when the component can change the [`CurrentItem`](#currentitem-and-currentitemdata).

## References
The following are the relevant properties of this component.

##### BoundControls
This is a list of "bound controls", resulted from the component built, that need their own set of records (e.g. `DropDownList`, `Lookup`).  
All controls in this list have a property `DataSource` that will be set to the data of the corresponding field in the [`DataSources`](#datasources) property. This will be done internally by the component _after_ `get bound source {field}`.  
This list is accessible by field and then by index, i.e.  
`form.BoundControls.{field}` will give a list of all bound controls that load from that field and  
`form.BoundControls.{field}.0` will give access to the first control and its properties. However this is not reliable as the control itself is created twice (and destroyed once) during [the LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones)

Synopsis (for a `DropDownList`):  
`form.BoundControls.{field}.0.SelectedItem.Value = some field holding an ID from the same table as {field}`  
`form.Data.{another field} = form.BoundControls.{field}.0.SelectedItem.Text`

##### Checks

##### Command
This property is used to make the `form` perform specific CRUD operations on the data.  
Has to be set by a developer in a flow. 

Synopsis:   
`form.Command = {command}`  
commands can be chained together and mixed with milestones in a single set by separating them with a comma:  
`form.Command = a {command},another {command},some milestone` 

`{command}` can be one of:

1. `view` used to reset to component and should be chained with loading / refreshing the data
2. `edit` puts the component in active state and makes editable all controls that are not locked permanently
3. `save` flags the component to require saving data. The actual save operation will be performed later in the `completion` phase
4. `delete` flags the component to require deletion of data. The actual delete operation will be performed later in the `completion` phase
5. `insert` discards the [`CurrentItem`](#currentitem-and-currentitemdata) and creates another one with all fields reset to default or empty if no default value. 
6. `reset` resets the component; used when there's no need to load / refresh the data

##### ContextItem and ContextData
In a `form` the `ContextItem` is the same as [`CurrentItem`](#currentitem-and-currentitemdata) but is loaded only before `get bound source {field}` and each time the component is built. After these operations the property is discarded i.e. `form.ContextItem = `.  
`ContextData` is a shorthand for `ContextItem.Data` thus, in a `form`, the `ContextData` holds the same record as `CurrentItem.Data` as long as `ContextItem` is not empty.  

Synopsis:  
`a view parameter = form.ContextData.{field}`
##### CurrentItem and CurrentItem.Data
The `CurrentItem` stores the data currently loaded in the form and some other properties needed internally by the component.
The important path is `CurrentItem.Data` which represents a record built from all `pull` and `push` of all properties of all controls in the `form`. This record depends solely on the component controls and not on the database record it gets in [`ReceiveData`](#receivedata). A database record must have at least the same columns to be compatible with the `form`.

Synopsis:  
> This property is usually shortened to `form.Data`. Thus `form.Data equals form.CurrentItem.Data`  
  
`form.Data.{some field} = some value or another field maybe from another component`  
or  
`another field maybe in another component = form.Data.{some field}`

The `form` should always have a current item. However `CurrentItem` can be set empty (i.e. `CurrentItem.Data` does not exists and will throw an exception) by [`ReceiveData`](#receivedata)

##### DataSources
`DataSources` holds a subset of the form record that is found in [`CurrentItem.Data`](#currentitem-and-currentitemdata).  
In `DataSources` are put those fields that are detected to be used by [`BoundControls`](#boundcontrols). Each field should be set a data source at `get bound sources` or `get bound source {field}` for the bound controls to work.   
The data source is typically provided by [`commander`](commander).

Synopsis:  
`form.DataSource.{field} = commander.LastResult`

##### Milestone
This property is used to raise [custom milestones](About-components#custom-milestones).  
Has to be set by a developer in a flow.

Synopsis:  
`form.Milestone = my notification to be chained`

##### PassLastCheck
`PassLastCheck` is used in the `form` checks mechanism that verifies if a command should be performed when called.
This property should be set when a check is set to raise a [custom milestone](About-components#custom-milestones).  
Can be set to true to signal the operation can continue.

Synopsis:  
`form.PassLastCheck = {true|false}`

##### ReceiveData
Loads the data and displays it. First it empties [`CurrentItem`](#currentitem-and-currentitemdata) and then loads the data into [`CurrentItem.Data`](##currentitem-and-currentitemdata). If set to empty will also make [`CurrentItem`](#currentitem-and-currentitemdata) empty.  
Can be set by a developer in a flow and can also be set automatically by the component if it's bound to a `DataSource` (deprecated).

Synopsis: `form.ReceiveData = commander.LastReader`  

Currently only the [`commander`](commander) component can set this property.  