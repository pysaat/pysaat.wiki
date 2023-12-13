# PySAAT 
## # Installation
### Quick installation of the required libraries using Anaconda Prompt.
Download **pysaat-spec-file.txt** file for the installation. Open Anaconda Prompt and enter the following command.

**conda create --name pysaat --file pysaat-spec-file.txt**

This command will automatically create an environment named “pysaat” containing the necessary libraries. 

### Run the pysaat.py code with Spyder
“pysaat” environment must be chosen in Spyder before running the pysaat.py file. (Tools-Preferences-Python interpreter)
Console must also be restarted. (Consoles- Restart kernel)

## Working Directory
A Working Directory (WD) must be defined.
The WD should contain geospatial files (shape files for samples and segmentations) if the user prefers geospatial files during the import. The directory will also be the path to save all output files.
<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_1.png" width="500">


## Import
The raw data about the sample and segmentation(s) must be imported if the import has not been implemented before. It is sufficient to perform this process once. You do not need to import the data again when you run the toolbox again.
A sample and the corresponding set of segmentations to be tested can be imported into the toolbox in two ways:
1. With geospatial files (shape files of segmentations and sample)
2. Postgresql/Postgis database (tables of segmentations and sample)

### 1-To work with geospatial files, select "geospatial files" option.
Select the sample file.
Specify the number of segmentations and select segmentation files respectively. When the selection process is completed, the transfer process will automatically start.
### 2-Select "geospatial databases" option to process with Postgresql/Postgis database.
* Enter database connection information respectively. 
* Enter the table name and geometry column name for the sample. 
* Determine the number of segmentations and enter the table name and geometry column name for segmentations respectively. When the selection process is completed, the transfer process will automatically start.

Table 1 describes the directory and file structure that is obtained after an import process. 
<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_2.png" width="850">


## Process
Enter the total segmentation number to calculate the accuracies. You can calculate all accuracies with “Generate Report” button.

Table 2 describes all produced file types after a process is implemented.
<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_3.png" width="850">

## Datasets
To download related datasets please click [here](https://github.com/pysaat/pysaat/tree/main/datasets).
### Datasets 1
Datasets 1 includes synthetic sample and segmentation.

* Samples: samples.shp, samples.shx, samples.dbf, samples.prj
* Segmentation 1: segmentation_1.shp, segmentation_1.shx, segmentation_1.dbf, segmentation_1.prj

### Datasets 2
Datasets 2 includes sample and segmentations derived from UAV imagery data.
* samples.rar : Includes shapefiles for samples
* segmentation_1.rar : Includes shapefiles for Segmentation 1 (produced with multi-resolution method using Scale 100)
* segmentation_2.rar : Includes shapefiles for Segmentation 2 (produced with multi-resolution method using Scale 200)
* segmentation_3.rar : Includes shapefiles for Segmentation 3 (produced with multi-resolution method using Scale 300)
* segmentation_4.rar : Includes shapefiles for Segmentation 4 (produced with multi-resolution method using Scale 400)
* segmentation_5.rar : Includes shapefiles for Segmentation 5 (produced with multi-resolution method using Scale 500)
* segmentation_6.rar : Includes shapefiles for Segmentation 6 (produced with multi-resolution method using Scale 600)

## Tutorial

### 1. Create a Working Directory (WD) in Windows

The content of the WD for Datasets 1:

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_4.png" width="420">

The content of the WD for Datasets 2:
 
<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_5.png" width="550">

### 2. Browse your Working Directory (WD) in the first Tab of the toolbox

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_6.png" width="1020">

### 3. Import shape files in the second tab of the toolbox

The import process may take some time. The message box will notify you when the process is completed. It is sufficient to carry out the import process once. You can skip this step if you've done it before. 

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_7.png" width="1020">

### 4. Import database tables in the second tab of the toolbox

If your sample and segmentation data set is already in the PostgreSQL/PostGIS database, you can optionally import it from the database. Please note that it is sufficient to carry out the import process once. 

If you imported your dataset from the files as explained in step 3, please skip this step. 

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_8.png" width="1020">

### 5. Process the criteria and indexes in the third tab of the toolbox

Calculate the criteria and indexes in the third tab. You can repeat the process by changing the ratios. However, since the files will be updated every time it runs, the results of the last run parameters will be in WD. 

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_9.png" width="1020">

### 6. Plot samples and segments

You can plot the intersection of any sample with a segment to visually evaluate the results. The results will be printed as a pdf file in the selected segmentation folder.

<img src="https://github.com/pysaat/pysaat/blob/main/wiki_images/Figure_10.png" width="520">