This page will tell you how to run and interpret the output of a batch query

# Running a batch query

### Why use batch?

Batch is an option of the Water Rights Boundary category, It is selected when you want to run the ET tool for a multi-part water right
<img width="452" alt="Batch-01" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/ad6c6629-2ae8-4928-8c6d-89f3882027f6"> | 
|---|

## Let’s walk through an example

We will run a Batch Process for CircleN, CircleSE, CircleSW, and Rectangle:


<details>
<summary>Locating Water Rights Boundaries</summary>

First let's locate the geojson files.

Open your file browser and navigate to your cloned **Water-Rights-Visualizer** repository

| <img width="452" alt="Batch-02b" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/c65492c1-291b-4857-bf7e-eaea8eb07dce"> | Double click `geojson_sample_files` |
|-----|---------------|

| <img width="452" alt="Batch-03" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/466bbb6b-f0df-487a-8826-687b1653419b"> | _You should now see the four sample geojson files: **CircleN**, **CircleSE**, **CircleSW**, and **Rectangle**_ |
|-----|:---------------|

</details>

## Running a Batch Query

_Now that we know where the batch files are, let's run through a batch query_

<details>
<summary>Adding the water rights boundary</summary>

| <img width="452" alt="Batch-04b" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/d1907052-c8ef-4477-aad4-9fb55866dc89"> | To start a batch query click **Batch** |
|-----|:-----|

Navigate to your **Water-Rights-Visualizer** repository folder

| <img width="452" alt="Batch-05b" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/9f0ac695-7437-49a4-96dc-74e19dbf9530"> | Click **geojson_sample_files** |
|-----:|:---------------|

</details>

<details>
<summary>Image Justification</summary>

| Click **Select Folder** | <img width="452" alt="Batch-06b" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/52840430-1e70-4de8-8587-bd1016babfe9"> |
|-----:|:---------------|

| _The batch has been added to the query_ | <img width="452" alt="Batch-07" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/5a27ea2a-7fd2-46c6-a058-ec14f8f83c9d"> |
|-----:|:---------------|

| <img width="452" alt="Batch-06b" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/52840430-1e70-4de8-8587-bd1016babfe9"> | Click **Select Folder** |
|-----:|:---------------|

| <img width="452" alt="Batch-07" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/5a27ea2a-7fd2-46c6-a058-ec14f8f83c9d"> | _The batch has been added to the query_ |
|-----:|:---------------|

</details>



|  | <img width="452" alt="" src=""> |
|-----:|:---------------|


<details>
<summary>Add the landsat directory</summary>

1. To add the landsat directory, click **Search** next to the **Landsat Directory** search bar

| <img width="452" alt="Batch-08" src="https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/e46b386d-bd05-4e7f-aaae-d4daa12418d6"> |
|---|

_the landsat directory is located in the Shared NMOSE Drive_

click on **This PC** to navigate to your drives

Double-click on the drive named after your email with access to the **NMOSE Drive**

![Batch-09](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/c0912137-7638-4643-b64f-24550d93484a)

Double-click **Shared Drives**

![Batch-10](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/c710499e-c829-4579-9b78-3dafe275be6e)

Double-click **NMOSE Water Rights**

![Batch-11](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/b8a67eb9-849a-4736-872b-3867a72b289d)

Click **Landsat**

![Batch-12](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/aaf4a647-abe7-4431-ad62-f7d113f29339)

Click **Select Folder**

![Batch-13](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/21ab7620-634a-46f0-a5da-1c0a5a490e4c)

_The Landsat directory has been added to the query_

![Batch-14](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/33fd5e62-a3b0-4433-96aa-cf4eceea363b)
</details>

<details>
<summary>Add the output directory</summary>

To add the output directory, click **Search** next to the **Output Directory** search bar

![Batch-15b](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/47939a7d-5b62-4d24-87e2-adfd119ede99)

_Now to navigate to the **Output** folder we created on the desktop_

Click **Desktop**

Double-click **ETVIS**

![Batch-16b](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/73c3c31b-0010-4da4-8972-a11a129ef2b9)

Click **Output**

![Batch-17b](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/cb51177a-c976-47ec-bc71-cd2847b846fa)

Click **Select Folder**

![Batch-18b](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/396bf8af-eb2e-43fe-9dda-6cd8b0865c7d)

_All the files have been added to the batch query_

![Batch-19](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/3ebe8acb-a793-422f-921f-06fb96d9c0d7)
</details>


<details>
<summary>Add a date range to the query</summary>

Double click the **Start** text box

![Batch-20](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/9237e573-c742-42bd-91d4-38ef777dcd18)

Type a year into the text box

Let's enter **2001**

![Batch-21](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/ed92fa2e-a06a-4ccc-8e9a-5d2a3ed7825d)

Next double-click the **End** text box

![Batch-22](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/77218d33-7df4-4fbe-aa3f-2103d10f2ac7)

Type in a year greater than the year entered for **Start**

Let's enter **2002**

![Batch-23](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/4a592bd8-d3ae-4ce8-abda-857e1433bf54)

_Now that we've entered a date range for the query you can now start it_
</details>


### Click **Submit** to run the query

![Batch-24](https://github.com/New-Mexico-Water-Resources/Water-Rights-Visualizer/assets/109702024/f2aa1a77-749f-4d64-878e-d153f5780ddb)




