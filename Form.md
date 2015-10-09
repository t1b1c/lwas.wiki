## Usage
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form. This is a [working component](About-components#working-components). The `form` is meant to allow the user to perform CRUD operations on data, but does not execute those operations on the database. For this to happen the operations must be chained to the database operations component [`commander`](commander).

A typical `form` looks like bellow:
[[/images/example_form.png]]

## Lifetime
Read the note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  
The `form` milestones:  

1.  `firstload` is a [specific milestone](About-components#component-specific-milestones). It occurs only when the screen is first loaded or if the screen is re-loaded, such as when a navigation to itself happens. At this point the component is ready to perform any flow.
2. `get bound sources` is a [specific milestone](About-components#component-specific-milestones) that requests for the [`DataSources`](#datasources) to be set. This milestone is raised twice, once for each time the component is built. The first time is before `firstload`. The last time is after `last-build`
3. `get bound source {field}` is a [specific milestone](About-components#component-specific-milestones) raised by `get bound sources` for each `{field}` in [`DataSources`](#datasources). At this point the [`ContextData`](#contextdata) has been loaded.  
4.  `view` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `view`](#command) has been done. 
5. `edit` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `edit`](#command) has been done.
6. `save` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `save`](#command) has been done.
7. `save-insert` is a [special milestone](About-components#component-specific-milestones) that notifies when the save operation requires the storage to carry on the operation. It occurs after `save` command was given and when the component is in the `completion` phase and if the record is new i.e. created with `insert`. E.g. can be chained with `commander.ExecuteKey = {some table}_insert`
8. `save-update` is a [special milestone](About-components#component-specific-milestones) that notifies when the save operation requires the storage to carry on the operation. It occurs after `save` command was given and when the component is in the `completion` phase and if the record is not new i.e. was set by [`ReceiveData`](#receivedata). E.g. can be chained with `commander.ExecuteKey = {some table}_update`
9. `saved` is a [special milestone](About-components#component-specific-milestones) that notify when the actual save operation has been performed
10. `delete` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `delete`](#command) has been done.
11. `save-delete` is a [special milestone](About-components#component-specific-milestones) that notifies when the delete operation requires the storage to carry on the operation. It occurs after the `delete` command was given and when the component is in the `completion` phase. E.g. can be chained with `commander.ExecuteKey = {some table}_delete`
12. `deleted` is a [special milestone](About-components#component-specific-milestones) that notify when the actual delete operation has been performed
13. `insert` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `insert`](#command) has been done. 
14. `reset` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `reset`](#command) has been done. 
15. `last-build` occurs in the `completion` phase right before the component is built the second time but after the CRUD operations were completed. This is the latest point when the component can change the [`CurrentItem`](#currentitem-and-currentitemdata).

## References
The following are the relevant properties of this component.
##### CurrentItem and CurrentItem.Data
The `CurrentItem` stores the data currently loaded in the form and some other properties needed internally by the component.
The important path is `CurrentItem.Data` which represents a record built from all `pull` and `push` of all properties of all controls in the `form`. The structure of the record depends solely on the component controls and not on the database record it gets in [`ReceiveData`](#receivedata). A database record must have at least the same columns to be compatible with the `form`.

Synopsis:  
`form.CurrentItem.Data.{some field} = some value or another field maybe from another component`  
or  
`another field maybe in another component = form.CurrentItem.Data.{some field}`

The `form` should always have a current item. However it can become empty in workflow either because of a  
`form.ReceiveData = `  
or  
`form.ReceiveData = commander.LastReader` and `LastReader` is empty.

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

##### ContextData

##### DataSources

##### Milestone

##### PassLastCheck

##### ReceiveData
Loads the data and displays it. First it empties [`CurrentItem`](#currentitem-and-currentitemdata) and then loads the data into [`CurrentItem.Data`](##currentitem-and-currentitemdata). If set to empty will also make [`CurrentItem`](#currentitem-and-currentitemdata) empty.  
Can be set by a developer in a flow and can also be set automatically by the component if it's bound to a `DataSource` (deprecated).

Synopsis: `form.ReceiveData = commander.LastReader`  

Currently only the [`commander`](commander) component can set this property.  