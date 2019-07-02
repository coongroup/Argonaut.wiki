# Invite Collaborators

## Overview

MS-Portal utilizes a secure permission schema which allows users to share their data portals with fellow lab members, collaborators, or the scientific community at large. This section of the wiki focuses on how exactly a user can invite collaborators, and what functionality each permission tier grants.

## Contents

- [Sending an Invite](https://github.com/coongroup/MS-Portal/wiki/Invite-Collaborators#sending-an-invite)

- [Permission Tiers](https://github.com/coongroup/MS-Portal/wiki/Invite-Collaborators#permission-tiers)

- [Read-only Permissions](https://github.com/coongroup/MS-Portal/wiki/Invite-Collaborators#read-only-permissions)

- [Read-Write Permissions](https://github.com/coongroup/MS-Portal/wiki/Invite-Collaborators#read-write-permissions)

- [(Co-)Owner Permissions](https://github.com/coongroup/MS-Portal/wiki/Invite-Collaborators#(co-)owner-permissions)

### Sending An Invite

---

The collaborator invite page can be navigated to by selecting the *Invite Collaborators* tab at the top of the page. This bar is only shown on data portals which you have edit or owner permissions on. 

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/EditorBar_InviteHighlighted.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/EditorBar_InviteHighlighted.png">
    </a>
</p>

---

Clicking *Invite Collaborators* will take you to the below page. 

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InvitePage.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InvitePage.png">
    </a>
</p>

---

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InviteCollaborators.gif">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InviteCollaborators.gif">
    </a>
</p>

### Data Organization

<p align="center">
    <a href="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InvitePage.png">
        <img src="https://github.com/coongroup/MS-Portal/blob/master/Wiki%20Images/InvitePage.png">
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