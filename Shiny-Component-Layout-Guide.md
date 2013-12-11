



### Overview ###

Shiny includes a number of facilities for laying out the components of an application. The default layout is a simple page with a sidebar and main output area and this serves many applications well. However, as applications get larger, more complex, or acquire more customized presentation requirements the simple default layout is too limiting. This guide describes the Shiny features that can be used to create more sophisticated component layouts, including:

1. Creating tabsets with the `tabsetPanel()` function

2. Creating applications with multiple top-level components using the `navbarPage()` function.

3. Creating more customized application layouts using the `columnLayout()`, `verticalLayout()`, and `horizontalLayout()` functions.

Beyond what's covered in this guide there are also a set of lower level layout functions available. These facilites are described in more detail in the [[Shiny Grid Layout Guide]]. 

Note that the functions described here require a development version of the Shiny package. You can install this version as follows:


```r
devtools::install_github("rstudio/shiny", ref = "feature/bootstrap-layout")
```


### Sidebar Layout ###

The sidebar layout is a useful starting point for considering more complex layouts. This layout provides a sidebar for inputs and a large main area for output:

![Sidebar Layout](Shiny-Component-Layout-Guide-images/sidebarLayout.png)

Here's the code used to create this layout:


```r
shinyUI(fluidPage(

  titlePanel("Hello Shiny!"),

  sidebarLayout(

    sidebarPanel(
      sliderInput("obs", "Number of observations:",  
                  min = 1, max = 1000, value = 500)
    ),

    mainPanel(
      plotOutput("distPlot")
    )
  )
))
```


Note that the sidebar can be positioned to the left (the default) or right of the main area. For example, to position the sidebar to the right you would use this code:


```r
sidebarLayout(position = "right",
              
  sidebarPanel(
    # Inputs excluded for brevity
  ),
  mainPanel(
    # Outputs excluded for brevity 
  )
)
```



### Tabsets ###

Often applications need to subdivide their user-interface into discrete sections. This can be accomplished using the `tabsetPanel()` function. For example:

![Tabsets](Shiny-Component-Layout-Guide-images/tabsets.png)

The code required to create this UI is:


```r
shinyUI(fluidPage(

  titlePanel("Tabsets"),

  sidebarLayout(
    
    sidebarPanel(
      # Inputs excluded for brevity
    ),
  
    mainPanel(
      tabsetPanel(
        tabPanel("Plot", plotOutput("plot")), 
        tabPanel("Summary", verbatimTextOutput("summary")), 
        tabPanel("Table", tableOutput("table"))
      )
    )
  )
))
```


Tabs can be located above (the default), below, left, or to the right of tab content. For example, to position the tabs below the tab content you would use this code:


```r
tabsetPanel(position = "below",
  tabPanel("Plot", plotOutput("plot")), 
  tabPanel("Summary", verbatimTextOutput("summary")), 
  tabPanel("Table", tableOutput("table"))
)
```


### Navbar Pages ###

You may want to create a Shiny application that consists of multiple distinct sub-components (each with their own sidebar, tabsets, or other layout constructs). The `navbarPage()` function creates an application with a standard Bootstrap [Navbar](http://getbootstrap.com/2.3.2/components.html#navbar) at the top. For example:

![Navbar Page](Shiny-Component-Layout-Guide-images/navbarPage.png)


```r
shinyUI(navbarPage("My Application",
  tabPanel("Component 1"),
  tabPanel("Component 2"),
  tabPanel("Component 3")
))
```


Note that the Shiny `tabPanel()` is used to specify the navigable components. 

#### Secondary Navigation ###

You can add a second level of navigation to the page by using an embedded `tabsetPanel()`, for example:

![Navbar with Tabset](Shiny-Component-Layout-Guide-images/navbarWithTabset.png)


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


#### Additional Options ####

There are several other arguments to `navbarPage()` that provide additional measures of customization:
 
Argument        | Description
--------------- | --------------------------------
head            | Tag or list of tags to be inserted into the head of the document (for example, addition of required Javascript or CSS resources via tags$script or tags$style)
header          | Tag of list of tags to display as a common header above all tabPanels.
footer          |	Tag or list of tags to display as a common footer below all tabPanels
fluid	          | `TRUE` to use a fluid layout. `FALSE` to use a fixed layout.
collapsable	    | `TRUE` to automatically collapse the navigation elements into a menu when the width of the browser is less than 940 pixels (useful for viewing on smaller touchscreen device)
inverse	        | `TRUE` to use a dark background and light text for the navigation bar


### Custom Layout Functions ###

#### Column Layout ####


#### Vertical Layout ####


#### Horizontal Layout ####

#### Grid Layout ####

All of the layout functions described above (including the simple sidebar layout) are built on top of the Bootstrap fluid grid system. If these functions don't do quite what you need it's possible to combine them with lower-level grid layout to achieve exactly the results you intend. The [[Shiny Grid Layout Guide]] has additional details on using the fluid grid system directly.















