_All dataflows can be edited at [aspbo_flows.drawio](https://app.diagrams.net/#G1NwvxXZdCdrZJKOMSJwTsJ2IPBNc7Xz7_#%7B%22pageId%22%3A%22EEjlXOd4EzVHkLs7nJOk%22%7D)_

## [Overview](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Dataflows_overview.drawio.png)
![upload_files drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Dataflows_overview.drawio.png)

## Update alien species portal data - general
### Trigger
**Conditional**. This workflow is triggered whenever files in the folders `./data/output/UAT_direct/` and/or `./data/output/UAT_processing/` are changed as a result of a pull request. Merging a pull request with the `uat` - branch triggers an upload to the UAT - bucket while merging the `uat` - branch with the `main` - branch triggers an upload to the PROD - bucket. The .yaml files of this workflow contain the `assume role` step, which determines the destination bucket and relevant credentials.

**CAUTION: ONLY THE "UAT" - BRANCH SHOULD BE MERGED (after thorough review) WITH THE "MAIN" - BRANCH !!! **

### [General overview](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-upload_files.drawio.png)
![upload_files drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-upload_files.drawio.png)




### Steps
1. [automated] _**condition:** a CRON schedule was triggered ->_ a data update workflow is run using github actions.
1. [automated] _**condition:** files on the workflow branch have changed ->_ the data update workflow creates a pull request to the `uat` - branch 
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _**condition:** files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` are changed on the the `uat` - branch ->_ the resp. upload workflow(s) are triggered to upload files to the `UAT - bucket`. 
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _**condition:** files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` on the `main` - branch have changed ->_ the resp. upload workflow(s) are triggered to upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)

## [Vespa velutina management](https://github.com/inbo/aspbo/blob/8-write-script-to-update-vespa-management-data/.github/workflows/get_vespa_velutina_management.yaml)

### Trigger
**Scheduled.** This workflow is triggered at 6am on every Monday. Specifically, _Vespa velutina_ data are imported anew from GBIF and iAsset, after which they are processed to yield the required outputs. Part of these files are then stored in the folder `./data/output/UAT_processing/Vespa_velutina_shape/`, which, in turn, triggers a pull request to merge these files with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads the files from the `./data/output/UAT_processing/` folder (including those in the Vespa_velutina_shape folder) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Vespa%20velutina%20management.drawio.png)
![aspbo_flows-Vespa velutina management drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Vespa%20velutina%20management.drawio.png)

## get_oxyura_jamaicensis_management

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. 

### Description
A [sampling event dataset on the invasive species _Oxyura jamaicensis_ (ruddy duck) in Flanders](https://www.gbif.org/dataset/7522721f-4d97-4984-8231-c9e061ef46df) is imported from GBIF, containing information on a number of sampling events in Flanders that validated the occurrence of ruddy duck. These data are further processed to create a dataset containing, among others, for each sampling event (indicated with a unique gbifID) the number of observed adults, the gender of observed adults (for younger individuals, juvenile or pulli is indicated in this column), and a count related to the gender column, indicating the number of males, females, juveniles etc. that were observed during each sampling event. This dataset is stored as `Oxyura_jamaicensis.csv` in the folder  `./data/output/UAT_direct/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_direct/` folder (including the `Oxyura_jamaicensis.csv` file) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_oxyura_jamaicensis_management.drawio.png)
![aspbo_flows-get_oxyura_jamaicensis_management drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_oxyura_jamaicensis_management.drawio.png)

## Management-prep

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. 

### Description
_Lithobates catesbeianus_ data are imported anew from GBIF, after which they are processed to yield the required outputs. A file containing occurrences without known coordinates is constructed and stored as locations_missing_coords.csv in the folder `./data/interim/`. The occurrences with known coordinates are processed and stored in the file Litobathes_catesbeianus.csv in the folder  `./data/output/UAT_direct/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_direct/` folder (including the Litobathes_catesbeianus.csv file) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-management-prep.drawio.png)
![aspbo_flows-management-prep drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-management-prep.drawio.png)


## get_muskratdata

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on every Monday. 

### Description
_Ondatra zibethicus_ data are imported anew from GBIF, after which they are processed to yield the required outputs. A file containing these processed occurrence data is constructed and stored as Ondatra_zibethicus.csv in the folder `./data/output/UAT_direct/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_direct/` folder (including the Ondatra_zibethicus.csv file) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_muskratdata.drawio.png)
![aspbo_flows-get_muskratdata drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_muskratdata.drawio.png)


## update_eu_concern_list

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. 

### Description
The eu_concern_species.tsv file is downloaded from the `UAT - bucket` after which it is compared to the [List of Invasive Alien Species of Union Concern](https://www.gbif.org/dataset/79d65658-526c-4c78-9d24-1870d67f8439), downloaded from GBIF. When differences exist between these two files (i.e., the online list was expanded or changed), the online list will be stored as eu_concern_species.tsv in the folder `./data/output/UAT_processing/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_processing/` folder (including the eu_concern_species.tsv file) to the `UAT - bucket`, overwriting the old eu_concern_species.tsv file. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-update_eu_concern_list.drawio.png)
![aspbo_flows-update_eu_concern_list drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-update_eu_concern_list.drawio.png)


## get_griis_checklist

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. 

### Description
The 01_get_data_input_checklist_indicators.Rmd from the indicators repo of the trias-project is sourced and run. This script imports the [Global Register of Introduced and Invasive Species - Belgium](https://www.gbif.org/dataset/6d9e952f-948c-4483-9807-575348147c7e) from GBIF and processes it to create the data_input_checklist_indicators.tsv file in the `./data/interim/` folder. This file is subsequently copied to the `./data/output/UAT_processing/` folder, upon which it is deleted in the  `./data/interim/` folder. Moving this file to the `./data/output/UAT_processing/` folder triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, TWO conditonal workflows are triggered: 
* the `upload_files_processing workflow` uploads all files from the `./data/output/UAT_processing/` folder (including the data_input_checklist_indicators.tsv file) to the `UAT - bucket`. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered. 
* the get_occ_cube workflow (see below).

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_griis_checklist_upload_indicators_preprocessing.drawio.png)
![aspbo_flows-get_griss_checklist + cube_preprocessing drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_griis_checklist_upload_indicators_preprocessing.drawio.png)

## get_occ_cube
### Trigger
**Scheduled** This workflow triggers every 1st Monday of the month, **OR**
**Conditional** whenever `./data/interim/data_input_checklist_indicators.tsv` was changed on the `UAT` or `MAIN` branch due to pull request. 

### Description
This workflow consists of 3 separate jobs, which start upon completion of the previous one, namely:

1. Build queries

This job uses a template query for each rank (subspecies, forms & varieties, species, genus or family) and fills it with the corresponding gbif keys (taxon-, species-, genus- or familykey). The resulting queries are uploaded as artifacts for further use. 

2. Download cubes

This job uses the queries populated in the previous job to download the cubes for each rank. Downloads are handled by [rgbif::occ_download_sql()](https://docs.ropensci.org/rgbif/articles/gbif_sql_downloads.html). These downloads are triggered in parallel (staggered to not exceed 3 active downloads). The resulting rank cubes are uploaded as artifacts for further use.

3. Compile cubes

This job uses the rank cubes downloaded in the previous job and combines them into the `be_alientaxa_cube`. The resulting file is uploaded as an artifact for use by the `cube_preprocessing` - flow (see below)

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_occ_cube.drawio.png)
![aspbo_flows-get_occ_cube.drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_occ_cube.drawio.png)

## cube_preprocessing
### Trigger
**Workflow run** This workflow is triggered when the `get_occ_cube` flow succeeds. 

## Description
`cube_preprocessing.Rmd` is sourced and run. 
The `be_alientaxa_cube` is joined to gridcells which contains information about, whether the grid cell intersects any of the Natura2000 Belgian protected areas and which commune, province and region contains most of the gridcell. This file is immediately stored on the S3 bucket, for this the script calls upon Connect_to_Bucket.R. The be_alientaxa_cube is processed further and coordinates with corrupted eea_cell_code entries are stored as corrupt_bl_eea_cell_codes.csv in the `./data/interim/` folder.  Next, the taxa in the data_input_checklist_indicators.tsv file which are not present in the be_alientaxa_cube dataset are stored in the file alien_taxa_without_occs.tsv in the `./data/output/` folder while those that have a last observation date before 1950 are stored in the file`taxa_last_observed_in_BE_before_1950.tsv` in the `./data/output` folder. The be_alientaxa_cube is finally reshaped into a continuous time series grouped by taxa, gridcell & year.  

### [Detailed flows](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_occ_cube.drawio.png)
![aspbo_flows-get_occ_cube.drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-get_occ_cube.drawio.png)
