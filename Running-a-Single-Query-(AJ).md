This page will tell you how to run a single query

# Running a single query

## Why run a single query?

A `Single Query` is the simplest way to use the ET Visualizer. It provides data for a single area, over a range of selected years. The single query takes in a single `.geojson` file.

***

## The ET visualizer interface

***

_Before walking through an example query, let's take a look at the interface for the tool first._

The ET Visualizer tool interface looks like this: 

![Single-01](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/8e618afc-fb24-4eca-960e-dc06e2e08ff0)

There are five sections of the ET Visualizer.

1. `Water Rights Boundary` `Batch` `Single`

> This is where we will add the region of interest we want to take data for with our query. This could either be a `.geojson` file (`Single`) or a folder containing multiple `.geojson` files (`Batch`)

2. `Landsat Directory` `Search`

> This is where we will add the Landsat folder. This folder contains files of surface temperature satellite data. The tool uses these files to calculate ET data and create figures for analysis.

3. `Output Directory` `Search`

> This is where we will add a user-created output folder for the tool to create files for us to analyze.

4. `Start` `End`
> This is where we define the years we want to gather data from our region of interest

5. `Submit`
> Click `Submit` when all other items have been added to run the query.

***

## Let’s walk through running a single procces for with an example water right

***
We are going to use a sample `.geojson` file, `Rectangle`, located in the Water Rights Vizualizer Repository.

_First let's download this geojson file to our computer so we can add it to the ET Visualizer query_

1. Navigate to the `<> code` tab of the repository.

2. Click the blue `<> code` button next to the `About` section

3. In the drop-down menu click `download ZIP` to download the repository to your computer.

4. If the download progress appears in the bottom left of the tab, right-click the folder and click `show in folder`. Otherwise open your file browser and navigate to your `Downloads` folder.

5. Next, as this is a ZIP file, we need to unzip it to access the files within. Right-click the ZIP folder and click `Extract All...`

6. An `Extract Compressed (Zipped) folders` menu will pop up. Clicking `extract` wile extract it to downloads, however it's good practice to put these files on the desktop. Click `Browse...`.

7. A file browser should pop up. Click `Desktop` then click `Select Folder`. Now click `Extract`.

8. `Water-Rights-Visualizer-main` should now appear on your Desktop.

9. Double-click `Water-Rights-Visualizer-main`

2. Double-click `geojson_sample_files`

_You should now see four sample geojson files: `CircleN`, `CircleSE`, `CircleSW`, and `Rectangle`_

***

## Running a Single Query

***

_Now that have a file set up, let's run through a single query_

#### Adding the water rights boundary

1. To start a single query click `Single`

2. Navigate to your `Water-Rights-Visualizer-main` repository folder:
> * Click `Desktop`

> * Double-Click `Water-Rights-Visualizer-main`

3. Double-Click `geojson_sample_files`

4. Click `Rectangle`

5. Click `Open`

_The batch has been added to the query_

Video covering the 5 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/322f9490-dff8-499f-a074-71b329d7360e

#### Add the landsat directory

_the landsat directory is located in the Shared NMOSE Drive_

1. To add the landsat directory, click `Search` next to the `Landsat Directory` search bar

2. click on `This PC` to navigate to your drives

3. Double-click on the drive named after your email with access to the `NMOSE Drive`

4. Double-click `Shared Drives`

5. Double-click `NMOSE Water Rights`

6. Click `Landsat`

7. Click `Select Folder`

_The Landsat directory has been added to the query_

Video covering the 7 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/baccdd0e-97e2-4728-a5de-6922ce09fdc1

#### Add the output directory

1. To add the output directory, click `Search` next to the `Output Directory` search bar

2. Now to navigate to the `Output` folder we created on the desktop

3. Click `Desktop`

4. Double-click `ETVIS`

5. Click `Output`

6. Click `Select Folder`

_All the files have been added to the batch query_

Video covering the 6 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/a7925a3a-64f7-4ad8-a9d9-10a3ec24306c

#### Add a date range to the query

1. Double click the `Start` text box

2. Type a year into the text box. Let's enter "2001"

3. Next double-click the `End` text box

4. Type in a year greater than the year entered for `Start`. Let's enter "2002"

Video covering the 6 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/2b705f95-567e-4f76-a8d5-6f4e71b68a88

_Now that we've entered a date range for the query you can now sumbit the query_

#### Click `Submit` to run the query