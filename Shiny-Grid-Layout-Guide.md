



### Overview ###

While Shiny's high-level component layout functions address most scenarios, some applications will have more advanced layout requirements. Page layout in Shiny is built on top of the Bootstrap web framework. This guide is a translation of the official [Bootstrap 2 grid system](http://getbootstrap.com/2.3.2/scaffolding.html) documentation (with HTML code replaced by R code).

This guide is a companion to the [[Shiny Component Layout Guide]] which describes the higher level Shiny layout functions in more detail.

Note that the functions described here require a development version of the Shiny package. You can install this version as follows:


```r
devtools::install_github("rstudio/shiny", ref = "feature/bootstrap-layout")
```


#### Fluid vs. Fixed Layout ####

One important first consideration is whether to use fluid or fixed layout. Both use a flexibly sub-dividable 12-column grid for layout. The fluid system always occupies the full width of the web page and re-sizes it's components dynamically as the size of the page changes. The fixed system occupies a fixed width of 940 pixels by default and may assume other widths when Bootstrap responsive layout kicks in (e.g. when on a tablet).

One important reason to prefer the fluid system for Shiny applications is that the Shiny high level layout functions (e.g. `sidebarLayout()`, `columnLayout()`, etc.) can be freely mixed into fluid layouts, enabling you to have the best of both worlds: high-level layout functions combined with low-level access to the Bootstrap grid when you need it. In contrast, when using fixed layout you need to use rows and columns explicitly for all layout.

### Fluid Grid System ###

The Bootstrap grid system utilizes 12 columns which can be flexibly subdivided into rows and columns. To create a layout based on the fluid system you use the `fluidPage()` function. To create rows within the grid you use the `fluidRow()` function; to create columns within rows you use the `column()` function.

For example, consider this high level page layout (the numbers displayed are columns out of a total of 12):

![Fluid Grid](Shiny-Grid-Layout-Guide-images/fluidGrid.png)

To create this layout in a Shiny application you'd use the following code (note that the column widths within the fluid row add up to 12):


```r
shinyUI(fluidPage(
  fluidRow(
    column(2,
      "sidebar"
    ),
    column(10,
      "main"
    )
  )
))
```


#### Column Offsetting ####

It's also possible to offset the position of columns to achieve more precise control over the location of UI elements. Move columns to the right by adding the `offset` parameter to the `column()` function. Each unit of offset increases the left-margin of a column by a whole column. Consider this layout:

![Fluid Offsetting](Shiny-Grid-Layout-Guide-images/fluidOffsetting.png)

To create this layout in a Shiny application you'd using the following code:


```r
shinyUI(fluidPage(
  fluidRow(
    column(4,
      "4"
    ),
    column(4, offset = 4,
      "4 offset 4"
    )      
  ),
  fluidRow(
    column(3, offset = 3,
      "3 offset 3"
    ),
    column(3, offset = 3,
      "3 offset 3"
    )  
  )
))
```



#### Column Nesting ####

When you nest columns within a fluid grid, each nested level of columns should add up to 12 columns. This is because the fluid grid uses percentages, not pixels, for setting widths. Consider this page layout:

![Fluid Nesting](Shiny-Grid-Layout-Guide-images/fluidNesting.png)

To create this layout in a Shiny application you'd use the following code:


```r
shinyUI(fluidPage(
  fluidRow(
    column(12,
      "Fluid 12",
      fluidRow(
        column(6,
          "Fluid 6",
          fluidRow(
            column(6, 
              "Fluid 6"),
            column(6,
              "Fluid 6")
          )
        ),
        column(width = 6,
          "Fluid 6")
      )
    )
  )
))
```


Note that each time a `fluidRow()` is introduced the columns within the row add up to 12.

#### Using Layout Functions ####

It's possible to combine low-level fluid grid functions with higher-level Shiny layout functions like `sidebarLayout()`. For example, here's a fluid page definition that uses `fluidRow()` to define it's header and `sidebarLayout()` to define it's main UI:


```r
shinyUI(fluidPage(
  
  title = "Application Title",
  
  fluidRow(
    column(8,
      h2("Application Title")
    ),
    column(4,
      img(src="images/logo.png")
    )
  ),
  
  sidebarLayout(  
    sidebarPanel(
      numericInput("obs", "Obervations:", 10)
    ),

    mainPanel(
      plotOutput("distPlot")
    )
  )
))
```



Note that this type of composition is only possible with fluid grids (it won't work correctly with fixed grids). Also note that because we didn't use the `titlePanel()` function within the UI definition we explicitly pass the page title as an argument to `fluidPage()`.

### Fixed Grid System ###

The fixed grid system also utilizes 12 columns, and maintains a fixed width of 940 pixels by default. If Bootstrap responsive features are enabled (they are by default in Shiny) then the grid will also adapt to be 724px or 1170px wide depending on your viewport (e.g. when on a tablet).

The main benefit of a fixed grid is that it provides stronger guarantees about how users will see the various elements of your UI laid out (this is because it's not being dynamically laid out according to the width of the browser). The main drawback is that it's a bit more complex to work with. In general we recommend using fluid grids unless you absolutely require the lower level layout control afforded by a fixed grid.

#### Using Fixed Grids ####

Using fixed grids in Shiny works almost identically to fluid grids. Here are the differences to keep in mind:

1. You use the `fixedPage()` and `fixedRow()` functions to build the grid.

2. Rows can nest, but should always include a set of columns that add up to the number of columns of their parent (rather than resetting to 12 at each nesting level as they do in fluid grids).

3. High level page layout functions like `sidebarPanel()` do not work within fixed grids.

Here's the code for a fixed grid version of the simple sidebar layout shown earlier:


```r
shinyUI(fixedPage(
  fixedRow(
    column(2,
      "sidebar"
    ),
    column(10,
      "main"
    )
  )
))
```


#### Column Nesting ####

In fixed grids the width of each nested column must add up to the number of columns in their parent. Here's a `fixedRow()` with a 9-wide column that contains two other columns of width 6 and 3:

![Fixed Nesting](Shiny-Grid-Layout-Guide-images/fixedNesting.png)

The create this row within a Shiny application you'd use the following code:


```r
fixedRow(
  column(9,
    "Level 1 column",
    fixedRow(
      column(6,
        "Level 2"
      ),
      column(3,
        "Level 2"
      )
    )
  )
)
```


Note that the total size of the nested columns is 9, the same as their parent column.

### Responsive Design ###

The Bootstrap grid system supports responsive css, which enables your application to automatically adapt it's layout for viewing on different sized devices. Responsive layout includes the following:

1. Modifying the width of columns in the grid
2. Stack elements instead of float wherever necessary
3. Resize headings and text to be more appropriate for devices

Responsive layout is enabled by default for all Shiny page types. To disable responsive layout you should pass `responsive = FALSE` to the `fluidPage()` or `fixedPage()` function.

#### Supported Devices ####

When responsive layout is enabled here is how the Bootstrap grid system adapts to various devices:

&nbsp;  | Layout width  | Column width  | Gutter width
------- | ------------- | :-------------: | :---------------:
Large display | 1200px and up	| 70px |	30px
Default |	980px and up | 60px |	20px
Portrait tablets | 768px and above | 42px | 20px
Phones to tablets |	767px and below |	Fluid (no fixed widths) | Fluid (no fixed widths)
Phones	| 480px and below	| Fluid (no fixed widths) | Fluid (no fixed widths)

Note that on smaller screen sizes fluid grid layout is automatically used even if the page uses fixed grid layout on larger screens.

