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
The `FormViewWebPart` component (short-named `form`) is used to work with a single record at a time, displayed as a form. 
A typical `form` looks like bellow:
[[/images/example_form.png]]

A `form` may or may not have a `Title` ("Problema" in the picture above) and has the following display structure organized in sections:  
* Under the `Title` there's a row of buttons (`Afiseaza`, `Adauga` etc.) corresponding to the `Commanders` section (the buttons here are in fact `Commander` controls). Typically these `commanders` launch builtin commands that perform various operations in the form such refresh the data, unblock the record for editing, save or delete the data
* Between `Title` and `Commanders` there's a `Header` which rarely used. It has a blue background an might be used for heads up (warning and such)
* Bellow `Commanders` there's another section seldom used nowadays (deprecated): `Selectors`. This section will display the `Link.Text` for the [Selectors](https://github.com/t1b1c/lwas/wiki/Screen-components#SelectorWebPart) attached to the form

#### Lifetime
#### References

### GridViewWebPart
#### Usage
[[/images/example_grid.png]]
#### Lifetime
#### References

### SelectorWebPart
#### Usage
#### Lifetime
#### References
