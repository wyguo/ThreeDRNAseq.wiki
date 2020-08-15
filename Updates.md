<div align="justify">

Welcome to the ThreeDRNAseq wiki!
-	Due to our server capacity, it may take a while for the web browser to response when multi-users are running the analysis at the same time. Please be patience and only click the button once and wait until one step done.
-	The App will be disconnected from our server after a hour if there is no mouse action on the web browser.
-	We have fixed most of the bugs in the 3D RNA-seq App. But disconnection from server may also happen due to unexpected bugs or server maintaince. In such case, please double check your input data format or re-try later.
-	If you have questions to raise or are experiencing difficulties using the 3D RNA-seq, please use the 3D RNA-seq user group: https://groups.google.com/forum/#!forum/3d-rna-seq-app-user-group.
-	The 3D RNA-seq App can also be run through RStudio on a local computer. Please go to the Github page for details: https://github.com/wyguo/ThreeDRNAseq.

## Update: 15/08/2020
 - Fix bugs due to shiny R package update.
 - Instead of generating new dataset, a function is added to allow users to directly upload the saved intermediate_data.RData object to the App. 

## Update: 10/12/2019
 - Fix the bug in the "Time-series trend" page.
 - Improve some parts of the GUI for easy to use.

## Update: 11/09/2019
 - 3D App now can take Salmon/Kallisto transcript quantification results generated from Galaxy GUI.
 - "voomWeights" has been added to the 3D analysis step. Compared with "voom", it is more robust when the data have variations in sample quality due to, for example, degradation or contamination of specific samples.
 - A new page "Time-series trend" has been added to the App for time-series trend analysis.
 - Expression profile plot panel has been moved from "Functional plot" page to "3D analysis" page under "Step 5: Profile plot".
 - Transcript per gene plot has been moved from "3D analysis" page to "Data pre-processing" page under "Step 1: Filter low expressed transcripts and genes".
 - Other samll changes have been made to improve the widgets. See the App for details.
