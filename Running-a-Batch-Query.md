Reading [Running a Single Query](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/wiki/Running-a-Single-Query) first is recommended.

This page will tell you how to run a batch query

# Running a batch query

## Why run a batch query?

Many water rights contain multiple polygons. Batch provides data for multiple areas at once, over a range of selected years. Select batch when you want to run the ET tool to handle a multi-part water right. The batch process takes in a folder containing two or more `.geojson` files.

_This is an example of a multi-part water right._

<img width="452" alt="Batch-01" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/ace152b7-416a-4eea-929d-daddee77e034">

***

## Let’s walk through running a batch procces for this example water right

***

This example water right is made up of four files: `CircleN`, `CircleSE`, `CircleSW`, and `Rectangle`, located in the Water Rights Vizualizer Repository.

We downloaded this folder when walking through the single process, if you have done these steps, you can move on to **Running a Batch Query**.

<details>
<summary>Downlading the Water-Rights-Visualizer Repository</summary>
_First let's download these geojson files to our computer so we will be able to add them to the ET Visualizer query_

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

_You should now see the four sample geojson files: `CircleN`, `CircleSE`, `CircleSW`, and `Rectangle`_
</details>

***

### Running a Batch Query

***

_Now that have our batch files set up, let's run through a batch query_

#### Adding the water rights boundary

1. To start a batch query click `Batch`

2. Navigate to your `Water-Rights-Visualizer-main` repository folder.
> Click `Desktop`

> Double-Click `Water-Rights-Visualizer-main`

3. Click `geojson_sample_files`

4. Click `Select Folder`

_The batch has been added to the query_

Video covering the 4 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/19ccd310-be6e-4686-a556-629dd2d8f4e7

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

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/e3ffd86d-3bb6-40fb-88f2-8cd0f7d03724

#### Add the output directory

1. To add the output directory, click `Search` next to the `Output Directory` search bar

2. Now to navigate to the `Output` folder we created on the desktop

3. Click `Desktop`

4. Double-click `ETVIS`

5. Click `Output`

6. Click `Select Folder`

_All the files have been added to the batch query_

Video covering the 6 steps outlined above:

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/366e70ab-6ac2-4377-992f-31013c4c1be7

#### Add a date range to the query

1. Double click the `Start` text box

2. Type a year into the text box. Let's enter "2001"

3. Next double-click the `End` text box

4. Type in a year greater than the year entered for `Start`. Let's enter "2002"

Video covering the 4 steps outlined above:

_Now that we've entered a date range for the query you can now sumbit the query_

https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/d37efe53-cc4e-4ae2-8fdc-3e8e8b5c4aec

#### Click `Submit` to run the query
