# Uploading Quantitative Data to the Portal

## Overview

The `Data Upload` tab found on the portal administration page can be accessed by any user with edit permissions to upload new quantitative spreadsheets. A delimited text file containing your quantitative data can be uploaded, and data columns can be categorized as unique identifiers, metadata, or quantitative data. Conditions then can manually be grouped together, and data filtering settings or data transformations can be specified. Uploaded data then undergoes brief statistical analysis and is stored in a MySQL database for later querying. 

We provide example upload files in this repository that have already been log<sub>2</sub>-transformed and have had all missing values imputed. If you're following the steps below with these files, we suggest you do not log<sub>2</sub>-transform the data again.

## Contents

- [File Upload](https://github.com/coongroup/MS-Portal/wiki/Upload-Data-To-Portal#file-upload)

- [Data Organization](https://github.com/coongroup/Argonaut/wiki/Upload-Data-To-Portal#data-organization)

- [Grouping Replicates](https://github.com/coongroup/Argonaut/wiki/Upload-Data-To-Portal#grouping-replicates)

- [Data Filtering](https://github.com/coongroup/Argonaut/wiki/Upload-Data-To-Portal#data-filtering)

- [The Full Process](https://github.com/coongroup/Argonaut/wiki/Upload-Data-To-Portal#the-full-process)

## Instructions

### File Upload

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataUploadPage.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataUploadPage.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataUploadPage.png">
    </a>
</p>

---

- The top section of this page allows a portal administrator to upload new quantitative values to the website as generic text-based spreadsheets.

- Each uploaded spreadsheet is considered to be a **`Set`** of data.

- **Currently only tab-delimited files are supported.**

- Data can be grouped into different categories, or **`Branches`**. Each uploaded file will be arranged under the selected branch.

---
### Data Organization

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataArrangementPage.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataArrangementPage.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataArrangementPage.png">
    </a>
</p>

---

- After uploading a spreadsheet, the middle section of the page containing tables allows a project administrator to organize the data columns inside the spreadsheet into three different categories:

> Unique Identifiers - Gene names, Uniprot entries, ect.

> Metadata - Extra data belonging to each biomolecule

> Quantitative values - The biomolecule abundances for each replicate.

- Each column contained in the spreadsheet can be manually transferred into one of the above three categories using the arrow buttons.

---
### Grouping Replicates

- After the data columns are moved into the correct categories, **replicates must be grouped into conditions** in the quantitative value table as shown below. 

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GroupingReplicates.gif">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GroupingReplicates.gif" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GroupingReplicates.gif">
    </a>
</p>

---
### Data Filtering

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataFilteringPage.png">
    <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataFilteringPage.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/DataFilteringPage.png">
</p>

- If a column of unique identifier data or metadata contains values which can be mapped back to the sample organism, specifying which values are pertinent here will permit downstream GO analysis.

- If your data contains missing values, it is possible to filter out rows where a set % of values are missing across your entire dataset. 
    
    - Our platform requires you to log<sub>2</sub>-transform uploaded quantitative values to better visualize your results. This can be done automatically during the upload process, or it can be done externally by you.

    - If your data is already log<sub>2</sub>-transformed before upload, make sure to uncheck the optional log<sub>2</sub> box.

- Missing values can also be optionally imputed using a left-censored imputation method described in the manuscript.

---
### The Full Process

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/FullUploadProcess.gif">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/FullUploadProcess.gif" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/FullUploadProcess.gif">
    </a>
</p>