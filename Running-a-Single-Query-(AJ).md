This page will tell you how to run a single query

# Running a single query

## Why run a single query?

A `Single Query` is the simplest way to use the ET Visualizer. It provides data for a single area, over a range of selected years. The single query takes in a single `.geojson` file.

***

## The ET visualizer interface

***

_Before walking through an example query, let's take a look at the interface for the tool first._

The ET Visualizer tool interface looks like this: 

<img width="470" alt="Screen Shot 2023-05-30 at 3 34 46 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/8b8a6398-1409-4034-b991-c82462585c82">

There are five sections of the ET Visualizer.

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

2. Navigate to your `Water-Rights-Visualizer-main` repository folder.
> Click `Desktop`

> Double-Click `Water-Rights-Visualizer-main`

3. Double-Click `geojson_sample_files`

4. Click `Rectangle`

5. Click `Open`

_The batch has been added to the query_

Video covering the 5 steps outlined above:

`video link`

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

`video link`

#### Add the output directory

1. To add the output directory, click `Search` next to the `Output Directory` search bar

2. Now to navigate to the `Output` folder we created on the desktop

3. Click `Desktop`

4. Double-click `ETVIS`

5. Click `Output`

6. Click `Select Folder`

_All the files have been added to the batch query_

Video covering the 6 steps outlined above:

`video link`

#### Add a date range to the query

1. Double click the `Start` text box

2. Type a year into the text box. Let's enter "2001"

3. Next double-click the `End` text box

4. Type in a year greater than the year entered for `Start`. Let's enter "2002"

_Now that we've entered a date range for the query you can now sumbit the query_

Video covering the 6 steps outlined above:

`video link`

#### Click `Submit` to run the query




















<details>
<summary> HH </summary>

## Completing a Single Process

<details>
<summary>Adding a Water Rights Boundary</summary>

#### Adding a Water Rights Boundary will define the area the ET-Visualizer tool requests and produces data for.  This file must be in the geojson format.

| Click `Single` | <img width="452" alt="Screen Shot 2023-05-30 at 4 01 15 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/d2f01c6f-62f5-4134-b87e-9a3738e7221e"> |
|-----:|---------------|

#### This will open a pop-up window:

<img width="462" alt="Screen Shot 2023-05-30 at 4 07 28 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/7fefafaf-6b4c-47c6-b61c-94f9d315b601">

#### In this window, we will navigate to the ETVIS folder to select our desired Water Right geojson file

#### `Example_geojson` is located in the `ETVIS` folder

<img width="421" alt="Screen Shot 2023-06-09 at 10 43 41 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/0aa03abc-f40c-4e7d-a94d-1ca13a740114">

| Click `Desktop` | <img width="81" alt="Screen Shot 2023-05-30 at 4 07 51 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/362a6d92-3d55-4d91-aef9-9afe9b022d15"> |
|-----:|---------------|

<img width="422" alt="Screen Shot 2023-06-09 at 10 44 44 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/95156f80-d68f-40c2-a196-6579205b7b09">

| Next, double-click on `ETVIS` | <img width="192" alt="Screen Shot 2023-06-01 at 9 58 55 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/d23594d2-9941-48c5-abb1-fa40768f3c46"> |
|-----:|---------------|

<img width="422" alt="Screen Shot 2023-06-09 at 10 45 14 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/bd6383d7-37fd-4873-ba4e-92a2cfa2254f">

| Click `Example.geojson` | <img width="128" alt="Screen Shot 2023-06-01 at 10 08 59 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/56ad0a42-71bb-4600-ad3d-e100009872d2"> |
|-----:|---------------|

| Then click `Open` | <img width="354" alt="Screen Shot 2023-06-01 at 10 10 01 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/ef358637-6fdb-45c3-8fd0-343a60fb09af"> |
|-----:|---------------|


</details>

<details>
<summary>Adding a Landsat Directory</summary>

#### The Landsat Directory is

| Click `Search` | <img width="425" alt="Screen Shot 2023-06-01 at 3 06 59 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/9d46fe10-9fec-4a43-8a75-bbde02078fcd"> |
|-----:|---------------|

#### This will open a pop-up window: 

<img width="435" alt="Screen Shot 2023-06-01 at 3 24 01 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/6439f8e3-b96a-4f20-aef5-fe977f5f1ee0">


| Click `This PC` | <img width="83" alt="Screen Shot 2023-06-01 at 3 09 39 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/25bd06a1-fcdf-4ac4-bb62-b1e2766b7c89"> |
|-----:|---------------|

#### We want to locate the Google Drive with access to the Landsat Directory on this PC: 

<img width="432" alt="Screen Shot 2023-06-01 at 3 27 39 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/303f7f1b-fb78-4703-a4e3-0a56e20fbfdf">

| Double-click the drive with access to the `Landsat Directory` | <img width="325" alt="Screen Shot 2023-06-01 at 3 16 41 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/947cacfe-c519-4e04-a4e8-0e03f79d21ee"> |
|-----:|---------------|

<img width="431" alt="Screen Shot 2023-06-01 at 3 31 25 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/94b25525-8586-496c-904d-daf5873dc0cc">

| Next, double-click `Shared Drives` | <img width="97" alt="Screen Shot 2023-06-01 at 3 18 37 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/e123ce7e-da0a-48d2-9d84-7d7339a8ef3a"> |
|-----:|---------------|

<img width="423" alt="Screen Shot 2023-06-09 at 10 48 10 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/5218f995-cc3a-4886-8363-1c482798e09c">

| Double-click `NMOSE Water Rights` | <img width="110" alt="Screen Shot 2023-06-01 at 3 19 28 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/e22a258d-aedb-4c8d-ba17-54fdf6e514cd"> |
|-----:|---------------|

<img width="423" alt="Screen Shot 2023-06-09 at 10 48 34 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/63d4fec0-1202-48d3-ad94-c0a5ea0b7508">

| Click on `Landsat` | <img width="74" alt="Screen Shot 2023-06-01 at 3 20 44 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/b5c65f57-66ef-472d-91ab-48b4e2248eca"> |
|-----:|---------------|

| Click `Select Folder` | <img width="351" alt="Screen Shot 2023-06-01 at 3 21 39 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/7a533218-12f3-471e-a5df-0e7eca2f69d4"> |
|-----:|---------------|

</details>

<details>
<summary>Adding an Output Directory</summary>

#### The Output Directory is

| Click `Search` | <img width="420" alt="Screen Shot 2023-06-09 at 10 59 35 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/c6b7c83e-2b88-4e10-bf57-50cea43b182f"> |
|-----:|---------------|

#### This will open a pop-up window:
<img width="423" alt="Screen Shot 2023-06-09 at 11 00 29 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/16de4db3-bc54-4e4b-a3cc-daaf6a5f4d5c">

| Click `Desktop` |  <img width="72" alt="Screen Shot 2023-06-09 at 11 00 56 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/451770d2-167d-466e-88a2-314f39bf3cc2"> |
|-----:|---------------|

<img width="422" alt="Screen Shot 2023-06-09 at 10 44 44 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/95156f80-d68f-40c2-a196-6579205b7b09">

| Next, double-click on `ETVIS` | <img width="192" alt="Screen Shot 2023-06-01 at 9 58 55 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/d23594d2-9941-48c5-abb1-fa40768f3c46"> |
|-----:|---------------|

<img width="427" alt="Screen Shot 2023-06-09 at 11 02 05 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/60e9d185-6a88-4c4b-b8f2-9ffb10c7f872">

| Click `Output` | <img width="68" alt="Screen Shot 2023-06-09 at 11 02 34 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/ac0e36c2-251a-4b01-a9db-0b218fab5592">  |
|-----:|---------------|

| Click `Select Folder` | <img width="79" alt="Screen Shot 2023-06-09 at 11 03 46 AM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/7e97cbaf-b119-4435-b063-618d8242e83c"> |
|-----:|---------------|

</details>

<details>
<summary>Adding Start and End Years</summary>

#### The ET-Visualizer Tool offers data from 1989-Present

| Delete the `Start` and `End` text | <img width="151" alt="Screen Shot 2023-06-13 at 2 33 04 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/1e301af2-8e53-4b80-9dc0-b693626b671c"> |
|-----:|---------------|

| Enter your desired years within the available range | <img width="151" alt="Screen Shot 2023-06-13 at 2 33 04 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/1e301af2-8e53-4b80-9dc0-b693626b671c"> |
|-----:|---------------|


</details>


#### When all fields have been completed, the ET Visualizer interface will look like this: 

<img width="485" alt="Screen Shot 2023-05-30 at 3 15 49 PM" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/117863815/32b482ac-2dd6-4943-bcc8-32110c117b25">
</details>

***
