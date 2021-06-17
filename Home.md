## Overview

Data Visualisation Framework (DVF) is a Drupal 8/9 module designed to turn data sets into visualisations. In summary,
it reads data from a source, such as CSV, JSON or even a remote CKAN instance. It then provides the tools for content 
authors to turn that data into a visualisation that is easily digestible for the website users.

DVF is essentially a "middle man" API, providing an extendable way to add both data sources and visualisation formats.
Included visualisations are largely provided via [C3JS](https://c3js.org/) however additional plugins can be developed
to display the data however you like.

Out of the box data sources and visualisations

**Data sources**
* Uploaded/remote CSV/JSON files
* CKAN data sources via [CKAN Data Visualisation (dvf_ckan)](https://www.drupal.org/project/dvf_ckan)

**Visualisation formats**
* [Data tables](https://datatables.net/)
* [Bar charts](https://c3js.org/samples/chart_bar.html)
* [Spline charts](https://c3js.org/samples/chart_spline.html)
* [Scatter plot charts](https://c3js.org/samples/chart_scatter.html)
* [Line charts](https://c3js.org/samples/simple_multiple.html)
* [Gauge charts](https://c3js.org/samples/chart_gauge.html)

## How it works

DVF provides 2 new field types `Visualisation File` and `Visulatisation URL`. These can be added to any entity in 
Drupal (similar to how you would add a text field). Once added, a content author can upload a file or provide a url 
which will then be read by DVF. The author will then be presented with a range of options for how they want that data
to look.

### Example use case

I have a CSV containing raw data I want display as a bar chart, I can upload the CSV, select `bar chart` as the 
visualisation style, choose what columns I want to display, define which labels should appear on each axis, configure
colours of bars and even split the chart into multiple charts based on the value of a column. 

When a user visits the page with this chart on it, they can interact with it, disabling/enabling data they are focused
on, export it to a PNG or CSV or just download the raw CSV source.

## Designed to be extended

DVF uses drupal plugin architecture to allow developers to easily add new data sources or visualisations, so if the
current functionality isn't enough for your needs, you can create a module that will add what you need.

## Supporting organizations

### Primary Developers

[Doghouse Agency](http://doghouse.agency)

### Sponsors

* [govCMS](https://www.govcms.gov.au/)
* [Department of the Environment and Energy](http://www.environment.gov.au/)
* [Essential Services Commission (Victoria)](https://www.esc.vic.gov.au/)



