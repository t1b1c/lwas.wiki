### FormViewWebPart
#### Usage
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form. This is a [working component](About-components#working-components).
A typical `form` looks like bellow:
[[/images/example_form.png]]

#### Lifetime
Read the special note regarding life cycle on [working components](About-components#working-components).  
The list bellow does not include the milestones in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones).  
The `form` milestones:  

1.  **firstload** occurs only when the screen is first loaded or if the screen is re-loaded, such as when a navigation to itself happens. At this point the component is ready to perform any flow. Typically at this milestone should be launched the flows to load data and display  
2.  **view** 

#### References