What all screen components have in common. Must read [the overview](about-apps#references) first.

##### About the `ID` 
Every component has an `ID`. Knowing the `ID` of a component is important to be able to target it in flows. The `ID` must abide to the rules defined by ASP.NET
> Only combinations of alphanumeric characters and the underscore character ( _ ) are valid values for this property. Including spaces or other invalid characters will cause an ASP.NET page parser error  

By the way they created, there are two types of components in a page:
##### Static components
are those available automatically upon creation of the screen. These are called _static_ and should always have the same [ID](#things-all-components-have-in-common)
##### Dynamic components
are created by the developer and have a different `ID`. The system generates an `ID` automatically for every dynamic component after adding it to the screen if is not defined. The `ID` should be [(re)defined by the developer](#about-the-id) to be meaningful about the role of that component on the screen and should be prefixed with the component type. E.g a form for working with an invoice general information should be named `formInvoiceInfo`

By the role in the user interface there are two types of components in a page
##### Working components. 
These are (or can become) visible to the user and the user can interact with them. Most of the time working components are also [dynamic components](#dynamic-components).

Working components store all their data in the page.  
That allows them to keep the data between multiple page requests without a database in the back end.  
The data is recovered from the page on each postback (partial or not) and is lost on navigation away from the page.

Working components have a slightly different life cycle because of how ASP.NET works. It's important to note that 
> these components are built twice during a page request, first to recover the controls values, second to re-display the screen.

The first build occurs in the _creation phase_ and the second in the _completion phase_ in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones). Consequently changes can't be done earlier than _creation phase_ (because components or their properties do not exist) and no change will be performed on the component past the _completion phase_ (because the data was already written to the page at that point).

##### Infrastructure components. 
These components are wiring LWAS onto the ASP.NET Page and are not meant to be directly interactive to the user. However each has a certain role in the user interface and are often involved in workflow. Typically infrastructure components are [static](#static-components)

All components raise milestones during LWAS lifetime. These milestone can be:  
##### Lifetime notification milestones 
are built into the component and have the purpose to notify about important steps in the lifetime, such as the creation, change or completion phases (these 3 are common to all components). Every component launches lifetime notification at its turn. The order in which components launch lifetime notification defaults to the order in which they are added to the screen and can be changed by setting `Initialization`,  `Creation`, `Change`, `Completion` properties for each component.
##### Command notification milestones 
are launched before, during or after the component performs a command. These milestones should not be confused for the commands themselves (often they share the same name). These milestones are _hooks_ that allows to chain together (e.g. cascade) multiple commands.
##### Component-specific milestones 
are unique to each component and are used to notify about special operations that a component might perform
##### Custom milestones 
are defined by the developer and are used to organize the flows (break or join jobs, chain jobs)