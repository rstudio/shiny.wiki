



### Overview ###

Shiny includes a number of facilities for laying out the components of an application. The default layout is a simple page with a sidebar and main output area and this serves many applications well. However, as applications get larger, more complex, or acquire more customized presentation requirements the simple default layout is too limiting. This guide describes the Shiny features that can be used to create more sophisticated component layouts, including:

1. Creating tabsets with the `tabsetPanel()` function

2. Creating applications with multiple top-level components using the `navbarPage()` function.

3. Creating more customized application layouts using the `columnLayout()`, `verticalLayout()`, and `horizontalLayout()` functions.

Beyond what's covered in this guide there are also a set of lower level layout functions available. These facilities are described in more detail in the [[Shiny Grid Layout Guide]]. 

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

You can add a second level of navigation to the page by using the `navbarMenu()` function. This adds a menu to the top level navbar which can in turn refer to additional tabPanels.

![Navbar Menu](Shiny-Component-Layout-Guide-images/navbarMenu.png)


```r
shinyUI(navbarPage("My Application",
  tabPanel("Component 1"),
  tabPanel("Component 2"),
  navbarMenu("More",
    tabPanel("Sub-Component A"),
    tabPanel("Sub-Component B"))
))
```


#### Additional Options ####

There are several other arguments to `navbarPage()` that provide additional measures of customization:
 
Argument         | Description
---------------- | --------------------------------
header           | Tag of list of tags to display as a common header above all tabPanels.
footer           | Tag or list of tags to display as a common footer below all tabPanels
inverse          | `TRUE` to use a dark background and light text for the navigation bar
collapsable      | `TRUE` to automatically collapse the navigation elements into a menu when the width of the browser is less than 940 pixels (useful for viewing on smaller touchscreen device)

### Custom Layout Functions ###

#### Column Layout ####

The familiar `sidebarLayout()` described above is actually a specialization of the more general `columnLayout()` function. A column layout includes columns of varying widths created by the `column()` function. Column widths are based on the Bootstrap 12-wide grid system, so should add up to 12 within a `columnLayout()` container. 

To illustrate, here's the standard sidebar layout implemented using the `columnLayout()`, `column()` and `wellPanel()` functions:


```r
shinyUI(fluidPage(

  titlePanel("Hello Shiny!"),

  columnLayout(
  
    column(4,
      wellPanel(
        sliderInput("obs", "Number of observations:",  
                    min = 1, max = 1000, value = 500)
      )       
    ),

    column(8,
      plotOutput("distPlot")
    )
  )
))
```


The first parameter to the `column()` function is it's width (out of a total of 12 columns). It's also possible to offset the position of columns to achieve more precise control over the location of UI elements. You can move columns to the right by adding the `offset` parameter to the `column()` function. Each unit of offset increases the left-margin of a column by a whole column.

Here's an example of a UI with a plot at the top and three columns at the bottom that contain the inputs that drive the plot:

![Column Layout](Shiny-Component-Layout-Guide-images/columnLayout.png)

The code required to implement this UI is as follows:


```r
library(shiny)
library(ggplot2)

dataset <- diamonds

shinyUI(fluidPage(

  title = "Diamonds Explorer",
  
  # main plot output
  columnLayout(
    column(12,
      plotOutput('plot'),
      hr()
    )
  ),
  
  # input controls
  columnLayout(
    column(3,
      h4("Diamonds Explorer"),
      sliderInput('sampleSize', 'Sample Size', 
                  min=1, max=nrow(dataset), value=min(1000, nrow(dataset)), 
                  step=500, round=0),
      br(),
      checkboxInput('jitter', 'Jitter'),
      checkboxInput('smooth', 'Smooth')
    ),
    column(4, offset = 1,
      selectInput('x', 'X', names(dataset)),
      selectInput('y', 'Y', names(dataset), names(dataset)[[2]]),
      selectInput('color', 'Color', c('None', names(dataset)))
    ),
    column(4,
      selectInput('facet_row', 'Facet Row', c(None='.', names(dataset))),
      selectInput('facet_col', 'Facet Column', c(None='.', names(dataset)))
    )
  )
))
```


There are a few important things to note here:

1. The plot output is contained within a 12-wide column, which means it 
will occupy the entire width of the page.

2. The inputs are at the bottom and broken into three columns of varying widths.

3. The `offset` parameter is used on the center input column to provide custom 
spacing between the first and second columns.

4. The page doesn't include a `titlePanel()` so the title is specified as an 
explicit argument to `fluidPage()`.

Column layouts can be used anywhere within a `fluidPage()` and can even be nested within each other. 

#### Horizontal and Vertical Layout ####

The `horizontalLayout()` function can be used to ensure that the elements passed to it are lined up side-by-side (even if the standard page flow would line them top-to-bottom). You can further use the `pullLeft()` and `pullRight()` functions to request that elements be aligned to the left or right. For example, the following code implements a header with a logo on the right side:


```r
shinyUI(fluidPage(
  horizontalLayout(
    h3("Application Title"), pullRight(img(src="images/logo.png"))  
  )  
))
```


The `verticalLayout()` function can be used to ensure that the elements passed to it are stacked up vertically (even if standard page flow would line them up side-by-side):


```r
shinyUI(fluidPage(
  verticalLayout(
    a(href="http://example.com/link1", "Link One"),
    a(href="http://example.com/link2", "Link Two"),
    a(href="http://example.com/link3", "Link Three")
  )
))
```


#### Grid Layout ####

All of the layout functions described above (including the simple sidebar layout) are built on top of the Bootstrap fluid grid system. If these functions don't do quite what you need it's possible to combine them with lower-level grid layout functions for more precise layout control. The [[Shiny Grid Layout Guide]] has additional details on using the fluid grid system directly.















