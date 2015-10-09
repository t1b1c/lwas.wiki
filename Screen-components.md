This is the screen components references page. Must read [the overview](home#references) first.

### Things all components have in common 
Every component has an `ID`. Knowing the `ID` of a component is important to be able to target it in flows. The `ID` must abide to the rules defined by ASP.NET
> Only combinations of alphanumeric characters and the underscore character ( _ ) are valid values for this property. Including spaces or other invalid characters will cause an ASP.NET page parser error  

By the way they created, there are two types of components in a page:
##### Static components
are those available automatically upon creation of the screen. These are called _static_ and should always have the same [ID](#things-all-components-have-in-common)
##### Dynamic components
are created by the developer and have a different `ID`. The system generates an `ID` automatically for every dynamic component after adding it to the screen if is not defined. The `ID` should be [(re)defined by the developer](#things-all-components-have-in-common) to be meaningful about the role of that component on the screen and should be prefixed with the component type. E.g a form for working with an invoice general information should be named `formInvoiceInfo`

By the role in the user interface there are two types of components in a page
##### Working components. 
These are (or can become) visible to the user and the user can interact with them. Most of the time working components are also [dynamic components](#dynamic-components).

Working components have a slightly different life cycle because of how ASP.NET works. It's important to note that **these components are built twice during a page request, first to recover the controls values, second to re-display the screen**. The first build occurs in the _creation phase_ and the second in the _completion phase_ in [the general LWAS lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones). Consequently no change will be performed on the component past the _completion phase_.

##### Infrastructure components. 
These components are wiring LWAS onto the ASP.NET Page and are not meant to be directly interactive to the user. However they have a certain role (specific to the component) in the user interface. Typically infrastructure components are [static](#static-components)

### FormViewWebPart
#### Usage
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form. This is a [working component](#working-components).
A typical `form` looks like bellow:
[[/images/example_form.png]]

#### Lifetime

#### References

### GridViewWebPart
#### Usage
[[/images/example_grid.png]]
#### Lifetime
#### References

### SelectorWebPart
#### Usage
[[/images/example_selector.png]]
#### Lifetime
#### References