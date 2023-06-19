This page will tell you how to run a single query

# Running a single query

## Why run a single query?

A `Single Query` is the simplest way to use the ET Visualizer. It provides data for a single area, over a range of selected years. The single query takes in a single `.geojson` file.

# The ET visualizer interface
_Before walking through an example query, let's take a look at the interface for the tool first._

The ET Visualizer tool interface looks like this: 

<img width="470" alt="Screen Shot 2023-05-30 at 3 34 46 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/8b8a6398-1409-4034-b991-c82462585c82">

There are five items we need to add to our query in order to sumbit.

1. `Water Rights Boundary` `Batch` `Single`
> This is where we will add the region of interest we want to take data for with our query. This could either be a `.geojson` file (`Single`) or a folder containing multiple `.geojson` files (`Batch`)

2. `Landsat Directory` `Search`
> This is where we will add the Landsat folder. This folder contains files of surface temperature satellite data. The tool uses these files to calculate ET data and create figures for analysis.

3. `Output Directory` `Search`
> This is where we will add a user-created output folder for the tool to create files for us to analyze.

4. `Start` `End`
> This is where we define the years we want to gather data from our region of interest

5. `Submit` `Clear Board`
> Click `Submit` when all other items have been added to run the query. Click `Clear Board` to clear all items from the query.
