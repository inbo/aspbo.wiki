# 📝 Edit Translations

## 💡 Rationale
Translations are managed by editing the **title** or **description** for every language (`en`, `nl`, `fr`).  
❗ **At least the `_en` version is required** (this is the default).

Translations are stored across different files:  

- **Regions** → `translations_regions.csv`  
- **UI elements, short text, single words** → `translations_simple.csv`  
- **Graphs & long textboxes** → `translations.csv`  

Any change to these files **triggers automatic processing** by a GitHub Action.  

⚠️☠️ Do <b><i><u>NOT</b></i></u> change the `translation_<language>.csv` files in `./UAT_direct/translations/` directly as they will be overwritten by the processing workflow ☠️⚠️ 

---

## ✅ Steps to Edit
Follow these steps depending on your case:

### 1. Preparation
**First edit on a new branch**
1. Create a branch from `uat`
2. Fetch latest `uat`
3. Switch to your new branch

**Subsequent edits on same branch**
- Fetch & pull latest updates

---

### 2. What do you want to change?  

- 🌍 **Region translation** → go to [Step 7](#-translations_regions)  
- 🔘 **UI element / short text / single word** → go to [Step 10](#-translations_simple)  
- 📊 **Graph / longer text** → go to [Step 13](#-translations)  

---

## 🔗 How?

### 🌍 [translations_regions](https://raw.githubusercontent.com/inbo/aspbo/refs/heads/uat/data/output/UAT_direct/translations_regions.csv)
Contains translations of regions. Example:

| title_id | title_nl | title_fr | title_en |
|----------|----------|----------|----------|
| België   | België   | Belgique | Belgium  |

7. Open: `./data/output/UAT_direct/translations_regions.csv`  
8. Find the correct **title_id** and edit its translation  
9. Save → Commit → Push → [Final](#-final)

---

### 🔘 [translations_simple](https://raw.githubusercontent.com/inbo/aspbo/refs/heads/uat/data/output/UAT_direct/translations_simple)
Contains UI text, short labels, simple words. Example:

| title_id       | title_nl                | title_fr                           | title_en                   |
|----------------|-------------------------|------------------------------------|-----------------------------|
| first_observed | jaar van eerste waarneming | année de première observation | year of first observation |

10. Open: `./data/output/UAT_direct/translations_simple.csv`  
11. Find the **title_id** and edit language fields  
12. Save → Commit → Push → [Final](#-final)

---

### 📊 [translations](https://raw.githubusercontent.com/inbo/aspbo/refs/heads/uat/data/output/UAT_direct/translations.csv)
Contains **complex text** (graphs, long text with HTML, multi-language descriptions).  
⚠️ Recommended: Use the [translation_editor app](https://github.com/inbo/aspbo/blob/uat/src/translation_editor.R) ⚠️  

| title_id              | title_nl | description_nl | title_fr | description_fr | title_en | description_en |
|------------------------|----------|----------------|----------|----------------|----------|----------------|
| management3-countYearGroup | Het aantal beheerde {{species}} individuen | `<p>Deze grafiek…</p>` | Le nombre d'individus… | `<p>Ce graphique…</p>` | The number of {{species}} individuals managed | `<p>This graph shows…</p>` |

Steps:  
13. Open `aspbo.rproj` in RStudio  
14. Open `./src/translation_editor.R`  
15. Run the app  
16. _First run only_: Accept prompt to load local CSV into Google Sheet ⚠️  
17. Locate correct `Title ID` & `Language`  
18. Update **title** and/or **description**  
19. Save back to CSV  
20. Commit → Push → [Final](#-final)

⚠️ **Avoid losing changes!**  
- Don’t switch `Title ID` or `Language` without saving  
- Ensure any Google Sheet changes are synced  

---

## 🏁 Final
21. Wait for the [translation_processing Action](https://github.com/inbo/aspbo/actions/workflows/run_translations_processing.yaml) to complete  
22. Open a PR → Request review from **@soriadelva** and **@sanderdevisscher**
