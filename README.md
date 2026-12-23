# Data Comparison Tool

A browser-based data reconciliation and map preparation tool for utility field operations.

The tool helps teams compare Master, Surveyed, and Installed datasets, identify missing or incomplete records, validate key and coordinate fields, filter rows, and export Google My Maps-ready Excel or CSV layers.

## Live Application

The latest version is available on GitHub Pages:

**[Open the Data Comparison Tool](https://trek2terminal.github.io/Data_Comparsion_Tool/)**

## Why This Project Exists

Field and back-office exports are often inconsistent: account numbers can use different formatting, coordinates may be missing or invalid, duplicate keys can exist, and regional teams need smaller map layers instead of large spreadsheets.

This project solves those problems through a guided four-step workflow:

- compare datasets and find records that are missing from another dataset
- plot one dataset without a two-file comparison
- check data quality before exporting
- split records into manageable, regional or row-count-based map layers

## Main Features

### 1. Compare Two Files

The comparison workflow supports:

- **Not Surveyed:** Master Data minus Surveyed Data
- **Not Installed:** Surveyed Data minus Installed Data

For each workflow, the app:

1. accepts two `.xlsx`, `.xls`, or `.csv` files
2. guesses the account/key and coordinate columns
3. lets the user confirm or change column mappings
4. normalizes account numbers for matching
5. identifies records present in the first file but absent from the second
6. separates records with valid coordinates from records missing coordinates
7. creates filtered and grouped map layers

### 2. Split and Plot One File

The split workflow supports three dataset types:

- **Master Data**
- **Surveyed Data**
- **Installed Data**

It can process a single file directly and optionally add a secondary file for status tagging:

- **Master + Surveyed:** tag records as `Surveyed` or `Not Surveyed`
- **Surveyed + Installed:** tag records as `Installed` or `Not Installed`

This makes it possible to plot and filter all records in a dataset while showing which records have completed the next field stage.

### 3. Automatic Column Detection

The tool attempts to detect common column names automatically, including:

- Account/consumer key columns such as `ACCNO`, `ACCOUNTNO`, and `ACCOUNT NO`
- Latitude columns such as `LATITUDE`, `LATTITUDE`, `METER LATITUDE`, and `NIC LATITUDE`
- Longitude columns such as `LONGITUDE`, `METER LONGITUDE`, and `NIC LONGITUDE`
- Label/name columns
- Regional or grouping fields

Detected mappings are always shown for confirmation and can be changed manually.

### 4. Account Key Matching

Before comparing or status-tagging records, account keys are normalized:

- converted to uppercase
- surrounding whitespace removed
- spaces, hyphens, underscores, and dots removed
- leading zeros removed when the value is numeric

For example, an account value such as ` 00-123 45 ` is normalized to `12345`.

### 5. Data Quality Checks

The quality panel checks:

- empty account keys in each file
- duplicate account keys in each file
- missing or zero latitude/longitude values
- coordinates outside the expected Tripura region

Coordinates outside the expected region are identified using:

- Latitude: approximately `20` to `30`
- Longitude: approximately `86` to `95`

Problem rows can be downloaded in the selected `.xlsx` or `.csv` format for investigation.

### 6. Filtering and Layer Grouping

The user can:

- filter on detected fields such as Sub-Division, Division, Circle, Phase, tariff, area code, meter type, and status
- group layers by a regional field
- set a maximum row count per layer
- keep the default limit of `2,000` rows, as intended for Google My Maps
- preview the first eight rows of a generated layer

Grouping by region creates one or more files for each region. Row-count splitting adds a layer number to filenames when a region or dataset requires more than one file.

### 7. Map-Ready Export

Exports are built in the browser and can be downloaded as:

- `.xlsx`
- `.csv`
- a ZIP containing all map layers
- selected layers as a ZIP
- one layer at a time
- a separate report for rows without valid coordinates

Exported rows use a `Name`, `Latitude`, `Longitude` structure, followed by source and optional status fields.

The app warns about the practical Google My Maps limits of:

- up to 10 layers per map
- approximately 10,000 points

## Typical Use Cases

This tool can help operations teams:

- find consumers in the Master file who have not been surveyed
- find surveyed consumers who do not yet have installed meters
- identify missing account, key, or coordinate data
- prepare survey or installation points for Google My Maps
- group field work by Sub-Division, Division, Circle, phase, or meter type
- send smaller regional work files to field teams
- separate records that cannot be plotted from records ready for plotting

## Supported Input

- Excel: `.xlsx`
- Older Excel: `.xls`
- Comma-separated text: `.csv`

Only the first worksheet in an Excel workbook is used. The first worksheet should contain:

- a header row
- one record per data row
- the account/key column used for matching
- latitude and longitude columns for mapping

## Running the Project

There is no build step and no backend.

The complete application is in [index.html](index.html).

### Option 1: Open Directly

Open `index.html` in a modern browser.

### Option 2: Use a Local Server

Using a local HTTP server is recommended for consistent browser behavior.

From the project directory:

```powershell
python -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Dependencies

The app loads the following browser libraries:

- [SheetJS](https://cdnjs.com/libraries/xlsx): reads XLS/XLSX/CSV files and creates Excel exports
- [JSZip](https://cdnjs.com/libraries/jszip): creates ZIP downloads
- Google Fonts: application typography

An internet connection is required for these CDN-hosted resources unless they are downloaded and vendored locally.

## Privacy and Data Handling

File parsing and matching happen entirely in the browser.

- uploaded files are not sent to an application server
- dataset and file contents remain in browser memory
- data is cleared when leaving or restarting the workflow
- only the dark/light theme preference is stored in browser `localStorage`

The browser still needs network access to load CDN resources and Google Fonts.

## How to Use

1. Open the application.
2. Choose **Compare two files** or **Split & plot one file**.
3. Upload the required file or files.
4. Confirm or correct account key, latitude, longitude, and label columns.
5. Run the comparison or status tagging step.
6. Review data-quality warnings.
7. Filter rows and choose a grouping field and layer size.
8. Generate layers.
9. Preview and download `.xlsx`, `.csv`, or ZIP outputs.

To add exported points to Google My Maps:

1. Open Google My Maps.
2. Create or open a map.
3. Add a layer.
4. Import a downloaded file.
5. Select `Latitude` and `Longitude` as position columns.
6. Select `Name` as the map title or label field.

## Project Structure

```text
Data_Comparsion_Tool/
  index.html      Complete application: UI, styles, workflows, parsing, matching, quality checks, and exports
  README.md       Project documentation
```

This is a static, single-file application. There is no package manifest, backend, database, build configuration, or test suite in the repository.

## Browser Compatibility

Use a current browser with support for:

- `FileReader`
- `Blob` and `URL.createObjectURL`
- `localStorage`
- modern CSS features such as `color-mix()`
- clipboard fallback APIs

For the best experience, use a current version of Microsoft Edge or Google Chrome.
