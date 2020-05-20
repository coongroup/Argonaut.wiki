# Argonaut Overview

## Section Overview

This wiki page presents an overview of all the features which are embedded inside an Argonaut data portal. Please refer to the below content hyperlinks if you're interested in a particular aspect of the data portal. Otherwise, explore away!

## Contents

- [Landing Page](https://github.com/coongroup/Argonaut/wiki/Overview#file-upload)

- [Data Queries](https://github.com/coongroup/Argonaut/wiki/Overview#data-organization)

- [Volcano Plots](https://github.com/coongroup/Argonaut/wiki/Overview#grouping-replicates)

- [Molecular Bar Charts](https://github.com/coongroup/Argonaut/wiki/Overview#data-filtering)

- [The Full Process](https://github.com/coongroup/Argonaut/wiki/Overview#the-full-process)

## Instructions

### File Upload

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataUploadPage.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataUploadPage.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataUploadPage.png">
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
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataArrangementPage.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataArrangementPage.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataArrangementPage.png">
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
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/GroupingReplicates.gif">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/GroupingReplicates.gif" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/GroupingReplicates.gif">
    </a>
</p>

---
### Data Filtering

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataFilteringPage.png">
    <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataFilteringPage.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/DataFilteringPage.png">
</p>

- If a column of unique identifier data or metadata contains values which can be mapped back to the sample organism, specifying which values are pertinent here will permit downstream GO analysis.

- If your data contains missing values, it is possible to filter out rows where a set % of values are missing across your entire dataset. Additionally, our platform can log 2 transform uploaded quantitative values to better visualize your results. Missing values can also be optionally imputed using a left-censered imputation method described elsewhere in this Wiki.

---
### The Full Process

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/FullUploadProcess.gif">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/FullUploadProcess.gif" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/FullUploadProcess.gif">
    </a>
</p>