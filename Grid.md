## Usage
The `GridViewWebPart` (short-named `grid`) is used to work with multiple records at a time, displayed as a table with columns and rows. The data is typically displayed in rows with the columns holding labels to identify each field. Data can be filtred and displayed in multiple pages.  
This is a [working component](About-components#working-components).  
The `grid` is meant to allow the user to perform CRUD operations on data, but does not execute those operations on the database. For this to happen the operations must be chained to the database operations component [`commander`](commander).

A typical `grid` looks like bellow:  
[[/images/example_grid.png]]

## Lifetime
Read the note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  

The `grid` has the same lifetime as `form`. The specifics are bellow:

* `get bound source {field}` is raised for each field and for each [item](#items) and for each time the component is built.
* `select` is a [command notification milestone](About-components#command-notification-milestones) specific to `grid`. Occurs _after_ [the command select](grid#command) has been done
* `item` is raised by the `grid` _after_ `select` if it has set a `CurrentItem`

## References
The following are the relevant properties of this component.

##### Checks
Same as in [`form`](form#checks)

##### Command
Same as in [`form`](form#command) with some changes.  

The `insert` command doesn't discard the `CurrentItem` (as the [`form`](form#currentitem-and-currentitemdata) does) but instead deactivates it and creates a new [`item`](#items) with an empty record and sets it to `CurrentItem`.

The `grid` has a special `command` called `select` that sets internally the `CurrentItem`.  
The `select` command has to be raised from a control in a `grid` row with `CommandName` property (e.g. `Button`, `LinkButton`, `ImageButton`).  
The `select` command has no effect if sent from flows.  
The `select` command will activate the [`item`](#items) corresponding to the `grid` row that has the control that sent it and set that `item` as `CurrentItem`.  
The `select` command doesn't de-activate the previously activated `items`.

##### ContextItem and ContextData
In a `grid` the `ContextItem` behaves differently than in a [`form`](form) because the `grid` can have more than one [`item`](#items).  
`ContextItem` is set to each [`item`](#items) before `get bound source {field}` for that item and during each build of the component, before building that item.  
By chaining `get bound source {field}` this property makes available item data, similar to [`CurrentItem`](#currentitem-and-currentitemdata) but for each [`item`](#items).  
That makes possible to set a [`DataSources`](#datasources) field with data related to other fields in the same item.  
Also `ContextData` is available to control properties expressions, as these are build during the item build. Even though the control properties expressions are evaluated later, after [`last-build`](#lifetime), they preserve the data that was set to their operands when they were built.   

##### CurrentItem and CurrentItem.Data
Same as in [`form`](form#currentitem-and-currentitemdata) except the `grid` doesn't always have a `CurrentItem`.

In a `grid` the `CurrentItem` is set internally by a [`select` command](#command) or an [`insert` command](#command).

##### DisablePaginater
If set to `true` will hide the [`Paginater`](#paginater)

Synopsis:  
`grid.DisablePaginater = true`

##### DisableFilters
If set to `true` will hide the filters row, thus the [`Filter`](#filter) won't work.

Synopsis:  
`grid.DisableFilter = true`

##### Filter
Should be a comma separated list of fields from the [`item` record](#items).  
Each time is set it adds a [`filter item`](#filteritems).

Synopsis:  
`grid.Filter = {a field},{another field},{some field}`

##### FilterItems
A `FilterItem` has the same structure as an [`Item`](#items) but `FilterItems.Data` holds a record set by the [`Filter`](#filter) property.  
`FilterItem.Data` is changed automatically by the controls that bind (pull and push) to its fields whenever an user interacts with them.

##### Items
`Items` is a list of all `item` the `grid` knows at a certain time.  
This list can be changed by CRUD operations (`insert`, `update`, `delete`) or by [`ReceiveData`](#receivedata).

`Items` is accessible by index e.g.:  
`grid.Items.0.Data.{some fields} = some value or other field`

An `item` has a set of properties which are set internally but are also available in flows:  
* `{item}.BoundControls` is similar to [form bound controls](Form#currentitemboundcontrols) except it's accessible by `grid.Items.{index}.BoundControls` instead of `form.CurrentItem.BoundControls`
* `{item}.Data` is a record built from all `pull` and `push` from all controls from the `Template` section of the `grid`
* `{item}.IsCurrent` sets if the `item` is the `CurrentItem`(#currentitem).
* `{item}.IsGrouping` if set to `true` will be rendered by the `grid` as defined by `Grouping` section 
* `{item}.IsReadOnly` if set to `false` makes the `item` active; `true` makes the `item` inactive
* `{item}.IsNew` if set to `true` will make the `grid` raise [`save-insert`](#lifetime); `false` will raise [`save-update`](#lifetime)
* `{item}.IsTotals` if set to `true` will be rendered by the `grid` as defined by `Totals` section and will hold a sum of values of its `Data` fields as computed by the `grid`.
* `{item}.IsValid` if set to `false` will make the corresponding `grid` row(s) that contain controls that have `pull` and `push` in `{item}.Data` to be mark the `InvalidMember`.
* `{item}.InvalidMember` sets the field from `{item}.Data` that is erroneous and will be visually marked if `{item}.IsValid equals false`
* `{item}.HasChanges` only if this property is set to `true` the `grid` will raise [`save-insert` or `save-update`](#lifetime) upon [the `save` command](#command) for that `item`

Each `item` is rendered in one or more `grid` rows, depending on the Template section of the `grid`.  
An `Item.Data` is changed automatically by the controls that bind (`pull` and `push`) to its fields whenever an user interacts with them.  
The grid can have multiple `items` active although only one is the [`CurrentItem`](#currentitem).  
Any [`command`](#command) will be run against all active `items`.

##### Paginater
The `paginater` property controls the `grid` pagination through several properties and internal operations launched by the VCR-like buttons (`<|`, `<<`, `>>`, `|>`).  
  
`grid.Paginater.CurrentPage` sets what page the `grid` is on.  
`grid.Paginater.IsFrozen` if set to `true` will hide the VCR-like buttons.  
`grid.Paginater.PagesCount` is set by `grid` in [`ReceiveData`](#receivedata).  
`grid.Paginater.PageSize` sets how many records are in a page.  
`grid.Paginater.ResultsCount` is set by `grid` in [`ReceiveData`](#receivedata).   
`grid.Paginater.StartIndex` is computed from `CurrentPage` and `PageSize` and used by the `grid` in each [`ReceiveData`](#receivedata) to determine the data that is loaded into [`items`](#items)

##### ReceiveData
Same as in [`form`](form#receivedata) except the `grid` doesn't set the `CurrentItem` but instead loads the data in [`items`](#items).  
For each data record it adds an [`item`](#items) and sets 
```
item.IsCurrent = false
item.IsReadonly = true
item.IsNew = false
item.IsValid = true
item.HasChanges = false
```

Not all data set to `ReceiveData` is loaded into [`items`](#items). Only the data that match the [`grid` filters](#filter) and [`Paginater.CurrentPage`](#paginater) is loaded, the rest is skipped.