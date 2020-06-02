# Argonaut Overview

## Section Overview

This wiki page presents an overview of all the features which are embedded inside an Argonaut data portal. Please refer to the below content hyperlinks if you're interested in a particular aspect of the data portal. Otherwise, explore away!

## Contents

- [Landing Page](https://github.com/coongroup/Argonaut/wiki/Overview#file-upload)

- [Data Queries](https://github.com/coongroup/Argonaut/wiki/Overview#data-lookup)

- [Volcano Plots](https://github.com/coongroup/Argonaut/wiki/Overview#grouping-replicates)

- [Molecular Bar Charts](https://github.com/coongroup/Argonaut/wiki/Overview#data-filtering)

- [The Full Process](https://github.com/coongroup/Argonaut/wiki/Overview#the-full-process)

## Instructions

### Data Portal Landing Page

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectDescription.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/ProjectDescription.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/ProjectDescription.png">
    </a>
</p>

- On entering the data portal, a user is presented with a project description which should summarize the contents of the project.

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BranchOverview.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/BranchOverview.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/BranchOverview.png">
    </a>
</p>

- Argonaut portals can contain multiple branches. Branches can be used to segregate data originating from different -omes (*i.e.* proteomics, lipidomics, ect). The user can swap between branches to get an overview of the data contained within each branch.

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectTree.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/ProjectTree.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/ProjectTree.png">
    </a>
</p>

- The hierarchical organisation of that data contained within the portal is visualized using the **Project Tree**. This tree is fully interactive, and each node can be shrunk or expanded by clicking the tree nodes, as seen below.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveProjectTree.gif">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InteractiveProjectTree.gif" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InteractiveProjectTree.gif">
    </a>
</p>

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/SpreadsheetDownload.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/SpreadsheetDownload.png" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/SpreadsheetDownload.png">
    </a>
</p>

- Any data that was uploaded to the data portal can be retrieved using this dropdown found at the bottom of the page. Note that these files may not necessarily be identical to the original uploaded file, as Argonaut only holds on to data that was saved to the data portal. If there were extra columns in the original uploaded file that were not saved, Argonaut will not be able to retrieve them at a later date. 

---

### Data Lookup

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveDataLookup.gif">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InteractiveDataLookup.gif" href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InteractiveDataLookup.gif">
    </a>
</p>

- Argonaut provides method for researchers to query tabular subsets of data contained within the data portal using the **Data Lookup** tab. It is possible to aggregate and download quantitative data from any replicate, condition, set, or branch. 

- Alternatively, quantitative values for an individual biomolecule can be queried across all conditions where it was quantified.

- Additional data columns can be added or removed using the dropdown at the upper right corner of the results table.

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