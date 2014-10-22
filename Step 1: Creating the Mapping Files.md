### Overview

Two mapping files must be created. One which maps sample files to sample names (file mapping), and one which maps sample metadata to sample names (metadata mapping).

### Generating the File Mapping Template

The command `axiome utility mapping_template` will generate a file called "axiome_file_mapping_template.tsv". This file can be opened in Excel. The extension may have to be changed to .csv in order for Excel to be able to open it, but please note that **the file MUST be tab-separated when saved**.

### Editing the Mapping File

The mapping file will look like:
![File mapping](http://i.imgur.com/ICXpgAP.png)

You will be filling in the columns of this file. Each row represents an input sample file. The first two columns (sample_alias and axiome_submodule) are required.

![](http://i.imgur.com/BvqQTWQ.png)

**sample_alias**: This is the sample name. While it does not have to be strictly numeric, you should avoid special characters as they may break downstream scripts.

**axiome_submodule**: This describes the process (aka submodule) that will process the sample file. The available options are currently:
* **fasta**: Input file is a FASTA formatted file.
* **pandaseq**: Input files are paired-end Illumina data (in FASTQ format). These will be merged by [PANDAseq](https://github.com/neufeld/pandaseq).

The remaining columns are submodule-specific arguments:

![](http://i.imgur.com/pHmcCiY.png)

The "source module" row tells you which submodule each column is used for. Columns that correspond to unused modules can be removed from the mapping file, if desired. For example, if all the sample files are FASTA formatted, they will be processed with the "fasta" submodule. All columns designated as "pandaseq" in row 6 can be removed.

The "description of variable" row gives information about the variable (ie, what should be put in the column).

The "required?" column is a True/False value indicating whether a column is mandatory. If this is "False", the column may be left blank.

### Metadata Mapping File

A metadata mapping file is also required. This file relates the metadata to the sample names defined in the sample_alias column. The metadata mapping file must follow the same format as the [QIIME metadata mapping file](http://qiime.org/documentation/file_formats.html#metadata-mapping-files).

The absolute minimum requirements for this file are:
* Must be tab separated
* The first row contains the header
* The first column in the header is "#SampleID", which should be the same as the sample_alias column from the file mapping
* All other columns are optional, and the contents may be text or numeric (though the column names should be alpha-numeric)

### Tips, Tricks, and Gotchas

* While many scripts can handle funky sample names and metadata category names, some can't, and it may break in fantastic and wonderful ways
* Within the metadata mapping file, special terms like "NA" may be interpreted by scripts running R as missing data, which can lead to unusual behaviour. It is suggested to use "N/A" instead.
* A copy of the metadata mapping is maintained within the .axiome folder. If you ever lose your original metadata file, you can look for it in the "mapping" folder. 