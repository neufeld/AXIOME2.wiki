### Using the Table of Contents

Inside the .axiome folder is a simple web page called "report.html". This file can be opened in any web browser. It contains links to some of the results of the analysis.

![](http://i.imgur.com/vByfJkt.png)

Many of these links can be opened in a web browser (such as the QIIME taxonomy plots or Emperor ordination plots). Some may not render well in a browser (namely, the OTU tables) and should only be used to take note of the location of the files, or to download another copy of them (right-click > Save As...).

### Exploring the Data Folders

Inside the .axiome directory are a number of folders containing the intermediate files and results of each step. Each folder in this directory is named for the step in the pipeline that it contains. Inside each of these directories are subdirectories named for the method that was used in that step. Here is a brief description of what to expect in each folder (in temporal order in the pipeline):

* **mapping**: A copy of the metadata mapping file
* **source**: A (gzipped) copy of each of the sample sequence files.
* **merge_sources**: A pooled sequence file, with the sequences renamed as "SampleID_SequenceNumber"
* **cluster**: The files created by the chosen clustering method, and in particular the seq_otus.txt that maps sequences to OTUs.
* **rep_set**: The representative set FASTA file.
* **classification**: The file that maps OTUs to their classification.
* **create_otu_table**: The BIOM formatted full OTU table.
* **alignment**: The aligned and filtered FASTA files, as well as any other output of the chosen alignment method.
* **phylogeny**: The phylogenetic tree created by the chosen phylogeny building method.
* **rarefy_otu_table**: A rarefied BIOM OTU table (subsampled to even depth, equal to the sequence count of the smallest sample).
* **convert_otu_table**: OTU tables converted to "classic" tab-delimited format (both full and rarefied tables).
* **rarefied_analysis**: Results of analyses performed on the **rarefied** OTU table.
* **misc_analysis**: Results of analyses performed on the **full** OTU table, as well as other miscellaneous analysis outputs.

Note that all of these files are just normal files, so you can use them with other programs without any issue. Just note that the checkpointing feature depends on timestamps on the files. This means that if you modify a file in the middle of the pipeline and rerun `make`, it WILL update all of the files downstream. Similarly, if you delete or move a file and rerun `make`, it will recreate that file, and then all files downstream that depend on it.

### Tips, Tricks, and Gotchas

* Each subfolder in the directories of the .axiome folder will be named with the convention "method#", if more than one option in that step is possible. For example, if you choose PyNast as your alignment step, the alignment folder will contain a qiime_pynast subfolder.
* If you change the method that you use to run a step, its subfolder will not be deleted. For example, if you switch from using PyNast to Muscle, the alignment folder will contain both qiime_pynast and qiime_muscle subfolders. Check the .ax file to see which method was used with the most recent version of the pipeline.
* The Makefile contains all of the commands that were run to create the data, if you are ever curious. The commands are also printed to the terminal when they are run.