# Edit translations
## Rationale
The translations are edited by changing the title or description for every language (en, nl or fr) (❗at least the "_en" version should be provided => this is the default).
These files are split into translations for regions (translations_regions.csv), UI elements, short textboxes and single words (translations_simple.csv) & graphs and longer textboxes (translations.csv). Any changes to these files trigger a translation processing by github action. 
**Follow the steps below to edit the correct file**

## Steps:
### Preparation:
#### First change:
1. Create a branch from `uat`
2. fetch `uat` branch
3. Switch to the newly created branch

#### Xth change:
3. fetch the branch & pull if needed

***

### What?
4. You want to change the translation of a region => goto [7](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#translations_regions).
5. You want to change the translation of an UI element, short text or single word => goto [10](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#translations_simple).
6. You want to change the translation of a graph or longer text => goto [13](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#translations).

***

### How?
#### <u>translations_regions</u>
Contains translations of regions, see example below:

| title_id | title_nl | title_fr | title_en |
|---|---|---|---|
| België | België | Belgique | Belgium |


7. Open `./data/output/UAT_direct/translations_regions.csv` with notepad++, a similar tool or in the online editor 
8. Lookup the corresponding `title_id` & add the translation into the corresponding `title` field
9. Save the file, commit & push the changes => goto [21](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#Final).

***

#### <u>translations_simple</u>
Contains translations for UI elements, short textboxes and single words, see example below:

| title_id | title_nl | title_fr | title_en |
|---|---|---|---|
| first_observed | jaar van eerste waarneming | année de première observation | year of first observation |

10. Open `./data/output/UAT_direct/translations_regions.csv` with notepad++, a similar tool or in the online editor 
11. Lookup the corresponding `title_id` & add the translation into the corresponding `title_<language>` field
12. Save the file, commit & push the changes => goto [21](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#Final).

***

#### <u>translations</u>
Contains translations for more complex elements, like graphs and longer textboxes, see example below:

| title_id | title_nl | description_nl | title_fr | description_fr | title_en | description_en |
|---|---|---|---|---|---|---|
| management3-countYearGroup | Het aantal beheerde {{species}} individuen | <p>Deze grafiek toont de evolutie in het absolute of cumulatieve aantal beheerde individuen.</p><p><i>Het aantal individuen kan worden onderverdeeld per levensfase indien beschikbaar</i></p> | Le nombre d'individus de {{species}} gérés | <p>Ce graphique montre l'évolution du nombre absolu ou cumulé d'individus gérés.</p> <p><i>Le nombre d'individus peut être subdivisé par stade de vie si disponible</i></p> | The number of {{species}} individuals managed | <p>This graph shows the evolution in the absolute or cumulative number of individuals managed.</p><p><i>The number of individuals can be subdivided by lifestage if available</i></p> |

⚠️ _**Due to the complexity of this file it is advised to use the [translation_editor](https://github.com/inbo/aspbo/blob/uat/src/translation_editor.R) app**_ ⚠️

13. Open aspbo.rproj in the root folder of this repo
14. Open [./src/translation_editor.R](https://github.com/inbo/aspbo/blob/uat/src/translation_editor.R) in Rstudio making sure you are in the correct project
15. Click `run app` 
16. _Only on the first run_: When prompted to load the data from the CSV to the google sheet click `Ja`. The app now loads the local version of translations.csv into the google sheet. 

⚠️ Make sure there are no changes in the google sheet that are needed but not in the local CSV. Loading the CSV into google sheet can result in changes being lost ⚠️

17. Lookup the corresponding `Title ID` & `Language`
18. Implement changes to the description and/or the title.

⚠️ Switchin the `Title ID` or `Language` without saving to the google sheet can result in changes being lost ⚠️

19. Save the file by clicking on `Save to CSV`
20. commit & push the changes => goto [21](https://github.com/inbo/aspbo/wiki/HOWTO/_edit#Final).

***

### Final
21. Wait for the [translation_processing](https://github.com/inbo/aspbo/actions/workflows/run_translations_processing.yaml) to complete 
22. Create a PR with @soriadelva and @sanderdevisscher as reviewer