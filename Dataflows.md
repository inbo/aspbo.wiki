_All dataflows can be edited at [aspbo_flows.drawio](https://app.diagrams.net/#G1NwvxXZdCdrZJKOMSJwTsJ2IPBNc7Xz7_#%7B%22pageId%22%3A%22EEjlXOd4EzVHkLs7nJOk%22%7D)_

## [Overview](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Dataflows_overview.drawio.png)
![upload_files drawio](https://github.com/inbo/aspbo/blob/uat/docs/aspbo_flows-Dataflows_overview.drawio.png)

## Update alien species portal data - general
### Trigger
**Conditional**. This workflow is triggered whenever files `./data/output/UAT_direct/` and/or `./data/output/UAT_processing/` are changed as a result of a pull request. Merging a pull request with the `uat` - branch triggers an upload to the UAT - bucket while merging the `uat` - branch with the `main` - branch triggers an upload to the PROD - bucket. The .yaml files of this workflow contain the `assume role` step, which determines the destination bucket and relevant credentials.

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
### Steps
_Note that step numbers do not correspond to the numbers on the diagram._
1. [automated] _**scheduled:** a CRON schedule was triggered ->_ a data update workflow is run using github actions. This workflow downloads data from GBIF and iAsset and processes them.
1. [automated] _**condition:** files in the `./data/output/UAT_processing/Vespa_velutina_shape/` folder on the workflow branch have changed ->_ the data update workflow creates a pull request to the `uat` - branch 
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _**condition:** files in `./data/output/UAT_processing/Vespa_velutina_shape/` are changed on the `uat` - branch ->_ the resp. upload workflow(s) are triggered to upload files to the `UAT - bucket`. 
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _**condition:** files in `./data/output/UAT_processing/Vespa_velutina_shape/` on the `main` - branch have changed ->_ the resp. upload workflow(s) are triggered to upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)

## Management-prep

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. Specifically, _Lithobates catesbeianus_ data are imported anew from GBIF, after which they are processed to yield the required outputs. A file containing occurrences without known coordinates is constructed and stored as locations_missing_coords.csv in the folder `./data/interim/`. The occurrences with known coordinates are processed and stored in the file Litobathes_catesbeianus.csv in the folder  `./data/output/UAT_direct/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_direct/` folder (including the Litobathes_catesbeianus.csv file) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### Detailed flows

### Steps

1. [automated] _**scheduled:** a CRON schedule was triggered ->_ a data update workflow is run using github actions. This workflow downloads _Lithobates catesbeianus_ occurrence data from GBIF and processes them.
1. [automated] _**condition:** files in the `./data/output/UAT_direct/` folder on the workflow branch have changed ->_ the data update workflow creates a pull request to the `uat` - branch 
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _**condition:** files in `./data/output/UAT_direct/` are changed on the `uat` - branch ->_ the resp. upload workflow(s) are triggered to upload files to the `UAT - bucket`. 
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _**condition:** files in `./data/output/UAT_direct/` on the `main` - branch have changed ->_ the resp. upload workflow(s) are triggered to upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)

## get_muskratdata

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on every Monday. Specifically, _Ondatra zibethicus_ data are imported anew from GBIF, after which they are processed to yield the required outputs. A file containing these processed occurrence data is constructed and stored as Ondatra_zibethicus.csv in the folder `./data/output/UAT_direct/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_direct/` folder (including the Ondatra_zibethicus.csv file) to the UAT-bucket. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### Detailed flows

### Steps

1. [automated] _**scheduled:** a CRON schedule was triggered ->_ a data update workflow is run using github actions. This workflow downloads _Ondatra zibethicus_ occurrence data from GBIF and processes them.
1. Further steps are equal to those described under management-prep

## update_eu_concern_list

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. Specifically, the eu_concern_species.tsv file is downloaded from the `UAT - bucket` after which it is compared to the [List of Invasive Alien Species of Union Concern](https://www.gbif.org/dataset/79d65658-526c-4c78-9d24-1870d67f8439), downloaded from GBIF. When differences exist between these two files (i.e., the online list was expanded or changed), the online list will be stored as eu_concern_species.tsv in the folder `./data/output/UAT_processing/`. This triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_processing/` folder (including the eu_concern_species.tsv file) to the `UAT - bucket`, overwriting the old eu_concern_species.tsv file. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered.

### Detailed flows

### Steps

1. [automated] _**scheduled:** a CRON schedule was triggered ->_ a data update workflow is run using github actions. This workflow downloads the eu_concern_species.tsv from the `UAT - bucket` and imports the [List of Invasive Alien Species of Union Concern](https://www.gbif.org/dataset/79d65658-526c-4c78-9d24-1870d67f8439) from GBIF. Both files are compared and when differences exist, the online list is stored as eu_concern_species.tsv in the folder `./data/output/UAT_processing/`
1. [automated] _**condition:** files in the `./data/output/UAT_processing/` folder on the workflow branch have changed ->_ the data update workflow creates a pull request to the `uat` - branch 
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _**condition:** files in `./data/output/UAT_processing/` are changed on the `uat` - branch ->_ the resp. upload workflow(s) are triggered to upload files to the `UAT - bucket`. The eu_concern_species.tsv in the `UAT - bucket` will be overwritten with the new eu_concern_species.tsv file.
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _**condition:** files in `./data/output/UAT_processing/` on the `main` - branch have changed ->_ the resp. upload workflow(s) are triggered to upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)

## get_griis_checklist

### Trigger
**Scheduled.** This workflow is triggered at 00h00 on the first day of each month. Specifically, the 01_get_data_input_checklist_indicators.Rmd from the indicators repo of the trias-project is sourced and run. This script imports the [Global Register of Introduced and Invasive Species - Belgium](https://www.gbif.org/dataset/6d9e952f-948c-4483-9807-575348147c7e) from GBIF and processes it to create the data_input_checklist_indicators.tsv file in the `./data/interim/` folder. This file is subsequently copied to the `./data/output/UAT_processing/` folder, upon which it is deleted in the  `./data/interim/` folder. Moving this file to the `./data/output/UAT_processing/` folder triggers a pull request to merge this folder with the `uat` - branch. Upon manual approval and subsequent merging of this pull request with the  `uat` - branch, a conditonal workflow is triggered that uploads all files from the `./data/output/UAT_processing/` folder (including the data_input_checklist_indicators.tsv file) to the `UAT - bucket`. In case the `uat` - branch is merged with the `main` - branch an upload to the PROD - bucket is triggered. In addition, the creation of the data_input_checklist_indicators.tsv file in the `./data/output/UAT_processing/` folder triggers the update_indicators_preprocessing workflow (see below).

### Detailed flows

### Steps

1. [automated] _**scheduled:** a CRON schedule was triggered ->_ a data update workflow is run using github actions. This workflow imports the [Global Register of Introduced and Invasive Species - Belgium](https://www.gbif.org/dataset/6d9e952f-948c-4483-9807-575348147c7e) from GBIF. And first stores it in the `./data/interim/` folder after which it is moved to the `./data/output/UAT_processing/` folder.
1. [automated] _**condition:** files in the `./data/output/UAT_processing/` folder on the workflow branch have changed ->_ the data update workflow creates a pull request to the `uat` - branch. At the same time, the creation of a triggers the update_indicators_preprocessing workflow (see below).
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _**condition:** files in `./data/output/UAT_processing/` are changed on the `uat` - branch ->_ the resp. upload workflow(s) are triggered to upload files to the `UAT - bucket`. 
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _**condition:** files in `./data/output/UAT_processing/` on the `main` - branch have changed ->_ the resp. upload workflow(s) are triggered to upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)