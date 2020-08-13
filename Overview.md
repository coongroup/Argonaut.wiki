# Argonaut Overview

## Section Overview

This wiki page presents an overview of all the features which are embedded inside an Argonaut data portal. Please refer to the below content hyperlinks if you're interested in a particular aspect of the data portal. Otherwise, explore away!

## Contents

- [Landing Page](https://github.com/coongroup/Argonaut/wiki/Overview#file-upload)

- [Data Queries](https://github.com/coongroup/Argonaut/wiki/Overview#data-lookup)

- [Outlier Analysis](https://github.com/coongroup/Argonaut/wiki/Overview#outlier-analysis)

- [Volcano Plots](https://github.com/coongroup/Argonaut/wiki/Overview#volcano-plots)

- [Molecular Bar Charts](https://github.com/coongroup/Argonaut/wiki/Overview#molecular-bar-charts)

- [Condition-Condition Correlations](https://github.com/coongroup/Argonaut/wiki/Overview#condition-condition-correlations)

- [Principal Component Analysis](https://github.com/coongroup/Argonaut/wiki/Overview#principal-component-analysis)

- [Gene Ontology Enrichment](https://github.com/coongroup/Argonaut/wiki/Overview#gene-ontology-enrichment)

## Instructions

### Data Portal Landing Page

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectDescription.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectDescription.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectDescription.png">
    </a>
</p>

- On entering the data portal, a user is presented with a project description which should summarize the contents of the project.

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BranchOverview.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BranchOverview.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BranchOverview.png">
    </a>
</p>

- Argonaut portals can contain multiple branches. Branches can be used to segregate data originating from different -omes (*i.e.* proteomics, lipidomics, ect). The user can swap between branches to get an overview of the data contained within each branch.

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectTree.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectTree.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ProjectTree.png">
    </a>
</p>

- The hierarchical organisation of that data contained within the portal is visualized using the **Project Tree**. This tree is fully interactive, and each node can be shrunk or expanded by clicking the tree nodes, as seen below.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveProjectTree.gif">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveProjectTree.gif" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveProjectTree.gif">
    </a>
</p>

---

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/SpreadsheetDownload.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/SpreadsheetDownload.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/SpreadsheetDownload.png">
    </a>
</p>

- Any data that was uploaded to the data portal can be retrieved using this dropdown found at the bottom of the page. Note that these files may not necessarily be identical to the original uploaded file, as Argonaut only holds on to data that was saved to the data portal. If there were extra columns in the original uploaded file that were not saved, Argonaut will not be able to retrieve them at a later date. 

---

### Data Lookup

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveDataLookup.gif">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveDataLookup.gif" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/InteractiveDataLookup.gif">
    </a>
</p>

- Argonaut provides method for researchers to query tabular subsets of data contained within the data portal using the **Data Lookup** tab. It is possible to aggregate and download quantitative data from any replicate, condition, set, or branch. 

- Alternatively, quantitative values for an individual biomolecule can be queried across all conditions where it was quantified.

- Additional data columns can be added or removed using the dropdown at the upper right corner of the results table.

---

### Outlier Analysis
<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Outlier Analysis.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Outlier Analysis.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Outlier Analysis.png">
    </a>
</p>

- Outlier analysis can be used to quickly highlight differentially regulated biomolecules of interest. 

- The algorithm used to determine significant outliers is described by Stefely, *et al.* in the manuscript [Mitochondrial protein functions elucidated by multi-omic mass spectrometry profiling](https://www.nature.com/articles/nbt.3683#Sec23). 

  - The algorithm is specifically described in Supplementary Note 2. 
  - In short, Euclidean distance is calculated for the three largest fold changes where the p-value < 0.05 from the other biomolecules. One of the three largest fold change biomolecules with the greatest distance from all other points is returned as a significant outlier.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Data Lookup.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Data Lookup.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/Data Lookup.png">
    </a>
</p>

- For a branch, outliers can be queried using the table shown above. The table can be sorted on any column.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ShareX_Nw0vb3GJbM.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ShareX_Nw0vb3GJbM.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ShareX_Nw0vb3GJbM.png">
    </a>
</p>

- Possible outliers can be filtered using the control panel shown above. A user can specify requirements for minimum fold change or p-value. Additionally, multiple testing corrected p-values can be used.
---

### Volcano Plots

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlot.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlot.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlot.png">
    </a>
</p>
<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotLegend.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotLegend.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotLegend.png">
    </a>
</p>

- Volcano plots are a staple method for visualizing large datasets. Biomolecule p-values are plotted against fold-change. It allows for quick identification of what biomolecules are differentially expressed for a given experimental condition.   

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PlotSignificanceControls.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PlotSignificanceControls.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PlotSignificanceControls.png">
    </a>
</p>

- Using the chart settings box, multiple testing correction can be conducted by selecting the appropriate box. Additionally, the plot scale can be fixed if desired.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotControls.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotControls.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/VolcanoPlotControls.png">
    </a>
</p>

- Specific biomolecules can be highlighted in the visualization using the data point search panel. Additionally, the chart tooltip can be customized using the tooltip customization panel. Many of these features are available for the other panels in Argonaut as well.

---

### Molecular Bar Charts

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChart.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChart.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChart.png">
    </a>
</p>

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChartLegend.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChartLegend.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/BarChartLegend.png">
    </a>
</p>

- The **Molecular Bar Charts** tab provides a method for researchers to select a single quantified biomolecule and plot it's fold change across all experimental conditions in a branch. The error bars represent +- one standard deviation of the quantitative measurements. These error bars can sometimes appear visually large, but remember the data is normalized to the control's abundance.
---

### Condition Condition Correlations

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelation.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelation.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelation.png">
    </a>
</p>

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelationLegend.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelationLegend.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/ConditionConditionCorrelationLegend.png">
    </a>
</p>

- **Condition-condition correlations** provide researchers a way to plot the biomolecular abundances of two experimental conditions against each other. Stefely, **et al.** found this style of analysis useful for gene deletion style experiments. 

  - For example, if two deleted genes cause biomolecule abundances to be strongly correlated or anti-correlated, they may be involved in the regulation of the same biological pathway(s).
---

### Principal Component Analysis

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PCA.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PCA.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/PCA.png">
    </a>
</p>

- Principal component analysis is a useful dimension reduction technique which can be used to infer causes of variance in a dataset. PCA can be visualized at both the experimental condition and experimental replicate level.
---

### Gene Ontology Enrichment

- Gene Ontology is useful for determining if a set of genes with known functionality are enriched in a particular dataset.

- Argonaut uses a Fisher's exact test along with multiple hypothesis correction to determine the significance of an enrichment.

- Argonaut current supports GO enrichment (using UniProt identifiers) for proteomics data derived from the following organism types:
    
    -*Arabidopsis thaliana*

    -*Caenorhabditis elegans*

    -*Danio rerio*

    -*Drosophila melanogaster*

    -*Escherchia coli*

    -*Homo sapiens*

    -*Mus musculus*

    -*Rattus norvegicus*

    -*Saccharomyces cerevisiae*

    -*Schizosaccharomyces pombe*

    -*Zymomonas mobilis*


<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichment.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichment.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichment.png">
    </a>
</p>

---

- The control panel shown below can be used to conduct a GO analysis for either a single condition or all experimental conditions contained within the branch. 

- A sub-population of profiled protein data can be tested to see if it is significantly enriched for a particular GO term by specifying:

   1) The sub-population by selecting a fold-change cut-off. 

   2) A significance threshold. 

- Previously conducted GO enrichments can be queried by using the 'Results' dropdown.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentAnalysis.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentAnalysis.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentAnalysis.png">
    </a>
</p>

---

- When GO enrichment results are selected, the table shown below is populated with GO terms which were enriched in this condition. When a row is selected, proteins containing associations with the selected GO term are highlighted in the volcano plot.

<p align="center">
    <a href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentResults.png">
        <img src="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentResults.png" href="https://github.com/coongroup/Argonaut/blob/master/Wiki%20Images/GoEnrichmentResults.png">
    </a>
</p>

---