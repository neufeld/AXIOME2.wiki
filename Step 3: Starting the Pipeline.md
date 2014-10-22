### Processing the .ax File

The first step is to take the .ax file created in Step Two and process it. This will create a new directory with the same name as the .ax file, but with a .axiome extension. Inside this directory is a Makefile, which controls the pipeline process.

To process the .ax file, run the command `axiome process -i <filename>.ax`.

**Note:** Every time a change is made to the .ax file (either through the UI or manually edited), the `axiome process -i <filename>.ax` command should be run to ensure that you are running the most up-to-date version of your analysis.

### Starting the Pipeline

To start the pipeline, first enter the .axiome directory with `cd <filename>.axiome`. There will be a Makefile in this directory. The pipeline can be started with the `make` command, though I recommend piping the commands to a log with `make | tee -a log.txt`.

The entire pipeline will proceed automatically.

### Dealing with Errors

If an error occurs, you can debug in normal fashion. If the error can be easily corrected (such as a typo in the location of a reference file), make the required changes to the .ax file (if any), rerun `axiome process -i <filename>.ax`, and then restart the pipeline with `make | tee -a log.txt` in the .axiome folder. The pipeline will proceed from where the error occurred.

In some rare cases, a failure will leave a partial file which Make will think is complete. It will then proceed to the next step, using the partial file as input, causing unpredictable behaviour. To avoid this issue, it is good practice to delete the directory corresponding to the failed step before re-running `make`. For example, if the taxonomic classification step failed, you will want to run `rm -rf classification` in the .axiome folder, which will prompt Make to re-do that step when the `make` command is rerun.

### Tips, Tricks, and Gotchas

* If you've made a change to your analysis through the UI or by manually editing the .ax file, **always, always** run `axiome process -i <filename>.ax` to update the pipeline.
* The metadata mapping file is copied from the source to the mapping/copy/ folder in the .axiome directory. If you move or delete the original, its location must be updated in the .ax file.
* If the metadata mapping file is updated (and not moved or deleted), you can simply type `make` to rerun all analyses that depend on the mapping file automatically (ie, plots, statistical analyses). No other steps will be rerun (clustering, taxonomic classification, etc. will not be rerun).