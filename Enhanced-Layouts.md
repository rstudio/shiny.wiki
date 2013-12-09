
# Enhanced Layouts for Shiny Applications #

J.J. Allaire  
December 9th, 2013

## Overview

Most Shiny applications currently use `pageWithSidebar()` as their high-level layout function. While this serves the 85% use case well going beyond it often requires wading directly into Bootstrap HTML. To close this gap we'd like to provide composable, high-level functions that:

1. Enable the easy creation of larger Shiny applications (with multiple independent interaction modes)

2. Make it more straightforward to take advantage of Bootstrap containers, rows, and columns for highly customized layouts.

This document proposes some enhancements to Shiny page layout functions to achieve both of these goals.

## Larger Shiny Applications ##

The first set of layout enhancements will make it straightforward to create Shiny applications composed of several top-level navigation components (and even sub-navigation components). 

### Navbar Pages ###

The `navbarPage()` function creates an application with a standard Bootstrap [Navbar](http://getbootstrap.com/2.3.2/components.html#navbar) at the top. Shiny tabPanels are used to specify the navigable components:

```r
shinyUI(navbarPage("My Application",
  tabPanel("Component 1"),
  tabPanel("Component 2"),
  tabPanel("Component 3"))
))
```

This would create top-level Navbar that looks like this:

![navbarPage](images/navbarPage.png)

Each top-level component could have arbitrary Shiny UI within in (sidebar and main area, etc.).

### Tabset Position ###

It might also be desirable to have a secondary level of navigation for applications (sub-components). This could be done with a `tabsetPanel()`, however the resulting navigation might be difficult to parse visually as a result of two "tabsets" being located at the top of the UI. A more natural treatment might be to locate the tabs on the right or left. To enable this a `position` argument is added to `tabsetPanel()`.

The following code could be used to create a sub-navigation within the first component:

```r
shinyUI(navbarPage("My Application",
  tabPanel("Component 1",
    tabsetPanel(position="left",
      tabPanel("Sub-Component A"),
      tabPanel("Sub-Component B")
    )
  ),
  tabPanel("Component 2"),
  tabPanel("Component 3")
))
```

This UI would render as follows:

![navbarPage](images/tabsetPosition.png)

The `position` argument supports placing the tabs above (the default), below, to the left, or to the right of the tabset content.


### Input Bar Position ###

The traditional `pageWithSidebar()` layout works well for many applications, however it's often desirable to place the input well (sidebar) in an alternate location depending on both it's desired emphasis and the location of other navigational elements. To make this construct more flexible a function named `panelWithInputBar()` is introduced that allows flexible placement of the input well. 

The input bar container is implemented as a panel rather than page so that it is composable within e.g. a `navbarPage()` or `tabsetPanel()`. The most frequent usage would be to include the panel within a generic Bootstrap page wrapper (`fluidPage()` or `fixedPage()`, see the next section for more details). For example, this code creates an application with the input well located below the main output area:

```r
shinyUI(fluidPage(

  headerPanel("My Application"),
  
  panelWithInputBar(
    
    inputBar(position = "below",
    
      selectInput("dataset", "Choose a dataset:", 
                  choices = c("rock", "pressure", "cars")),
    
      numericInput("obs", "Number of observations to view:", 10)
      
    ),
    
    verbatimTextOutput("summary"),
    
    tableOutput("view")
  ),
))
```

Two things are accomplished by switching from `pageWithSidebar()` to `panelWithInputBar()`:

1. The input bar can now appear above, below, or to either side of the main panel.
2. Using a panel as the top-level construct rather than a page makes it composable within more complex navigational structures.

Also note that the output elements are included as top-level arguments to `panelWithInputBar()` rather than within another container function (a la `mainPanel()`).

We could choose to make the code above the idiomatic example of how to build a Shiny application (e.g. replace the use of `pageWithSidebar()` in the tutorial). We should only do this however if we think that it won't affect initial comprehension and productivity with the framework.

## Custom Bootstrap Layouts ##

While it's currently possible to leverage all of Bootstrap's layout capabilities within Shiny applications the interface isn't as accessible as we'd like it to be. We propose to add several functions to remedy this:

- `fluidPage()` and `fixedPage()` -- Create a Bootstrap page using [fluid layout](http://getbootstrap.com/2.3.2/scaffolding.html#fluidGridSystem) or [fixed layout](http://getbootstrap.com/2.3.2/scaffolding.html#gridSystem)

- `gridContainer()`, `gridRow()`, and `gridColumn()` -- Create a Bootstrap container, row, or column (typically these would be created using explicit HTML constructs e.g. `div(class="span8")`).

Here are a couple examples of the R code that would be used to emulate some of the layout examples in the Bootstrap user-guide:

### Offsetting Columns ###

![offsettingColumns](images/offsettingColumns.png)

```r
shinyUI(fixedPage(
  gridRow(
    gridColumn(width = 4,
      "4"
    ),
    gridColumn(width = 3, offset = 2,
      "3 offset 2"
    )
  )
))
```

### Nesting Columns ###

![nestingColumns](images/nestingColumns.png)

```r
shinyUI(fixedPage(
  gridRow(
    gridColumn(width = 9,
      "Level 1 column"
    ),
    gridRow(
      gridColumn(width = 6, 
       "Level 2"
      ),
      gridColumn(width = 3,
       "Level 2"
      )
    )
  )
))
```

### Fluid Nesting ###

![fluidNesting](images/fluidNesting.png)

```r
shinyUI(fluidPage(
  gridColumn(width = 12,
    "Fluid 12",
    gridRow(
      gridColumn(width = 6,
        "Fluid 6",
        gridRow(
          gridColumn(width = 6,
            "Fluid 6"
          ),
          gridColumn(width = 6,
            "Fluid 6"
          )
        )     
      ),
      gridColumn(width = 6,
        "Fluid 6"
      )
    )
  )
))
```

The `gridContainer()` function is not used above--it would be used to create a new top level Bootstrap container (class "container" or "container-fluid"). The `gridContainer()`, `gridRow()`, and `gridColumn()` functions would all have have a boolean `fixed` argument that would default to the current type of page being built.

We could certainly choose to implement higher-level layout primitives. However, using a somewhat lower level approach has the benefit of mapping directly to the existing wealth of Bootstrap expertise and example code. 








