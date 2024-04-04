# Update alien species portal data - general
## Diagram
![upload_files drawio](https://github.com/inbo/aspbo/assets/16779320/6e682350-db4f-4d66-b140-ccc2fb570ed8)
## Steps
1. a schedule triggers a data update workflow
1. the data update workflow creates a pull request to the `uat` - branch _if files are changed_
1. the pull request is reviewed, approved & merged with the `uat` - branch
1. _if files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` are changed_ the resp. upload workflow are triggered and upload files to the `UAT - bucket`. 
1. [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. a pull request is created from the `uat` - branch to the `main` - branch
1. the pull request is reviewed, approved & merged with the `main` - branch 
1. _if files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` are changed_ the resp. upload workflow are triggered and upload files to the `PROD - bucket`. 
1. the data is **LIVE**
