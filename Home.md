## Usage

LWAS is an app engine specialized for data-centric apps. Taken very lightly it's a replacement for improper _databases_ kept in spreadsheet files (or just the file system) that many small business, teams and individuals have. Over the years LWAS has been inspired by major content platforms (drupal, wordpress) and it's aiming to be a platform rather than app for data rather than content.

Sure content _is_ data but in any other platform is a _kind_ of data, with a required structure (think of a node or an article database structure) and a required set of features. In LWAS there's no required structure for content, that is the content can have any structure. Actually in LWAS any data _is_ content powered by a set of features to easily define the workflow to produce, manage and consume the data.

Currently LWAS wraps the Page model implemented in ASP.NET WebForms, hooked to the Webparts framework that was originally developed for Sharepoint. The Webparts framework comes with powerful features to manage components in a plugin manner, things that every platform have out of the box. Although Webparts were developed *only* for Sharepoint there are ways to reuse that code for different purpose. LWAS only uses the framework and greatly extends it to be an IoC container, thus is not compatible with Sharepoint and can't run hosted in Sharepoint. However LWAS runs as an ASP.NET Web Forms app and can be easily used as a class library to build custom extensions.

Also because the Webparts framework was not ported to Mono LWAS runs only on Windows.

## Lifetime

A LWAS app is a web app thus is bound to the same restrictions imposed by the stateless nature of the web. Moreover a LWAS app is an ASP.NET Web Forms app thus it has the same [ASP.NET Page life cycle](https://msdn.microsoft.com/en-us/library/ms178472.aspx). Every screen in LWAS runs inside a Page and every component available to a LWAS app is an ASP.NET Control and _every thing_ that _happens_ in a LWAS app _may_ happen within each request, be it ```get``` or ```post``` of a webpage, full or partial postback. 

That been said, [LWAS does implement it's own lifetime](http://lwas.codeplex.com/wikipage?title=Lifecycle%20and%20milestones&referringTitle=LWAS%20explained). 

## References