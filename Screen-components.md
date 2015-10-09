This is the screen components references page. Must read [the overview](https://github.com/t1b1c/lwas/wiki#references) first.

### Things all components have in common 
Every component has an `ID`. Knowing the `ID` of a component is important to be able to target it in flows. The `ID` must abide to the rules defined by ASP.NET
> Only combinations of alphanumeric characters and the underscore character ( _ ) are valid values for this property. Including spaces or other invalid characters will cause an ASP.NET page parser error  

There are two types of components in a page:
##### Static components
are those available automatically upon creation of the screen. These are called _static_ and should always have the same `ID`
##### Dynamic components
are created by the developer and have a different `ID`. The system generates an `ID` automatically for every dynamic component after adding it to the screen if is not defined. The `ID` should be (re)defined by the developer to be meaningful about the role of that component on the screen and should be prefixed with the component type. E.g a form for working with an invoice general information should be named `formInvoiceInfo` 

### FormViewWebPart
#### Usage
The `FormViewWebPart` component is used to work with a single record at a time, displayed as a form and is short-named `form`. 
#### Lifetime
#### References

### GridViewWebPart
#### Usage
#### Lifetime
#### References

