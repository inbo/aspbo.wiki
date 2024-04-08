_All dataflows can be edited at [aspbo_flows.drawio](https://app.diagrams.net/#G1NwvxXZdCdrZJKOMSJwTsJ2IPBNc7Xz7_#%7B%22pageId%22%3A%22EEjlXOd4EzVHkLs7nJOk%22%7D)_

# Update alien species portal data - general
## Diagram
repo=drawio-github&path=diagram.png
![upload_files drawio](http://jgraph.github.io/drawio-github/edit-diagram.html?path = inbo/aspbo/assets/16779320/f685a5e4-7bd7-4f8e-b111-aca09dc3e961)

## Steps
1. [automated] a schedule triggers a data update workflow
1. [automated] the data update workflow creates a pull request to the `uat` - branch _if files are changed_
1. [manual] the pull request is reviewed, approved & merged with the `uat` - branch
1. [automated] _if files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` are changed_ the resp. upload workflow are triggered and upload files to the `UAT - bucket`. 
1. [manual] [exoten-uat.inbo.be](https://exoten-uat.inbo.be/) is thoroughly inspected.
1. [manual] a pull request is created from the `uat` - branch to the `main` - branch
1. [manual] the pull request is reviewed, approved & merged with the `main` - branch 
1. [automated] _if files in `./data/output/UAT_direct/` or `./data/output/UAT_processing/` are changed_ the resp. upload workflow are triggered and upload files to the `PROD - bucket`. 

**After completion of the last step the data is LIVE** and can be consulted on [exoten.inbo.be](https://exoten.inbo.be/)

# Workflows
## [Vespa velutina management](https://github.com/inbo/aspbo/blob/8-write-script-to-update-vespa-management-data/.github/workflows/get_vespa_velutina_management.yaml)
### Schedule
### Diagram
![aspbo_flows-Vespa velutina management drawio](https://github.com/inbo/aspbo/assets/158742062/d745382d-b184-4753-9da2-a8a0fbefad47)
### Steps
