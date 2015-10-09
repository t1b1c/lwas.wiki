### FormViewWebPart
#### Usage
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form. This is a [working component](About-components#working-components).
A typical `form` looks like bellow:
[[/images/example_form.png]]

#### Lifetime
Read the special note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  
The `form` milestones:  

1.  `firstload` is a [specific milestone](About-components#component-specific-milestones). It occurs only when the screen is first loaded or if the screen is re-loaded, such as when a navigation to itself happens. At this point the component is ready to perform any flow.   
2.  `view` is a [command notification](About-components#command-notification-milestones) raised _after_ [the command `view`](#command) has been done. 

#### References

##### CurrentItem
The `form` should always have a current item. It can become empty in workflow either because of a  
`form.ReceiveData = `  
or  
`form.ReceiveData = commander.LastReader` and `LastReader` is empty.

##### Command
This property is used to make the `form` perform specific CRUD operations on the data.  
Synopsis: `form.Command = {command}` with `{command}` been one of:

1. `view` command flags the component 
