The DVF module is extremely flexible with the different ways data can be visualised. This page covers a number of
different examples utilising the out-of-the-box visualisations that come packaged with DVF. Of course, you can always
[develop your own visualisation style](Adding-New-Visualisations) and present the data whatever way you like.

### Example data

For all the below examples we will use this CSV as our datasource, let's call it `fruits-harvested.csv`

```
Fruits,Region,2001,2002,2003,2004,2005,2006,2007,2008,2009,2010
Apple,Australia,30,43,51,45,40,59,68,30,45,83
Orange,UK,70,48,21,18,25,67,60,43,59,120
Banana,USA,35,93,58,55,59,42,85,81,76,86
Peach,Africa,55,41,105,95,81,73,82,63,51,43
Blueberry,Australia,153,41,62,73,88,93,112,115,110,140
```

## Data tables

Datatables utilise the [Datatables.js library](https://datatables.net/) and is the most basic method of displaying 
the data.

![Data table](images/examples/data-table.png)

#### Changed settings 

* The only fields selected are `Fruits`, `Region`, `2001`, `2005` and `2010`

## Bar charts

### Basic bars

![Basic bars](images/examples/bar-chart-default.png)

#### Changed settings 

* Visualisation style `Bar chart`
* Only fields selected are the years
* Axis settings > X axis settings
  * Tick values field = `Fruits` (Uses fruit names in the legend)
  * X axis groupting = `Group by label values` (Displays the years along bottom axis)

### Stacked chart

![Stacked chart](images/examples/bar-chart-stacked.png)

#### Changed settings

* Bar chart settings
  * Stacked = `checked`
  * Stacked data order = `decending`

## Mixed charts

These charts utilise the "Column overrides" to mix together multiple chart types

### Bar with area spline
![Bar with area spline](images/examples/bar-chart-with-area.png)

#### Changed settings

* Bar chart settings
  * Stacked = `unchecked`
* Column/Group override  
  * Under the `Apple` field, the following has been added
    ```
    type|area-spline
    weight|20
    color|#aaaaaa
    label|Average Apples
    ```
  * Using these overrides we have are able to change how a specific dataset is displayed. Eg changing the type,
    order (weight), colour and label.

### Bar with area spline and bubble
![Bar with area spline and bubble](images/examples/bar-chart-with-area-bubble.png)

#### Changed settings
* Column/Group override
  * Under the `Peach` field, the following has been added
    ```
    type|bubble
    color|#FF6387
    label|Amazing peaches
    ```

### Spline with bar and bubble
![Spline with bar and bubble](images/examples/spline-chart-with-bar-bubble.png)

#### Changed settings
* Visualisation style changed to `Spline chart`
* Column/Group override
  * Under the `Apple` field, the following has been changed
    ```
    type|bar
    color|#b00b69
    ```

## Chart options

### Rotate a chart

![Rotated chart](images/examples/bar-chart-rotated.png)

#### Changed settings
* Axis settings > Axis styles
  * Check `Rotate orientation`

### Grid lines

![Grid lines](images/examples/bar-chart-grid.png)

#### Changed settings
* Grid settings
  * Check `Show X axis grid`
  * Check `Show Y axis grid`
  
## Line charts

### Line chart

![L:ine chart](images/examples/line-chart-default.png)

#### Changed settings
* Visualisation style changed to `Line chart`

### Spline chart

![Spline chart](images/examples/spline-chart-default.png)

#### Changed settings
* Visualisation style changed to `Spline chart`

### Spline chart with area

![Spline chart](images/examples/spline-chart-area.png)

#### Changed settings
* Visualisation style changed to `Spline chart`
* Spline chart settings
  * Uncheck `Show data points`
  * Check `Enable area`

## Scatter plot and bubble charts

### Scatter plot chart

![Scatter plot](images/examples/scatter-plot-chart-default.png)

#### Changed settings
* Visualisation style changed to `Scatter plot`

### Bubble chart

![Bubble chart](images/examples/bubble-chart-default.png)

#### Changed settings
* Visualisation style changed to `Bubble chart`

## Radar chart

![Radar chart](images/examples/radar-chart-default.png)

#### Changed settings
* Visualisation style changed to `Radar chart`

## Split chart

You can turn one dataset into many charts using the `Split field`. This will datasets together based on the value of 
a field in the dataset. In this example we are splitting on the `Region` field, which if you look back to the sample
dataset we are using has 2 fruits with the region set to Australia, with all the rest having unique regions.

![Split field](images/examples/bar-chart-split.png)

#### Changed settings
* `Split field` set to `Region`