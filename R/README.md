# README `PID-implementation-scripts/R/`

## Upload to Zenodo with R

This directory includes the minimum set of files needed to upload a draft to zenodo. 
The upload workflow can be used following steps, but metadata and data need to be updated and verified before publication.

# How to upload outputs to zenodo

## Prepare the data & metadata

Run the workflows to generate the outputs to the directory you are uploading to zenodo. Including generation of any metadata. 
Follow the instructions in the `your-repo/scripts/README.md` and/or look for any run-workflow.sh files in the /scripts/ directory of the project that will execute all steps of the workflow.
Render any README.qmd scripts in the directory being uploaded to zenodo if the workflow script does not render these files.
For example:

```sh
bash scripts/run-workflow.sh
quarto render results/output1/quarto.qmd
```

## Run upload script

Clone this repository (PID implementation script): https://github.com/Ecosystem-Indicators-Workflows/PID-implementation-scripts. 

1. change the working directory to the **output folder**, i.e. the folder whose contents you are uploading to Zenodo.
2. set the variable `PID_REPO`, which is the path to your PID repository.

```sh
cd <relative path to directory being uploaded to zenodo>
export $PID_REPO=<path to PID repository>
```

3. Add the token to your ~/.Renviron file 

```
ZENODO_TOKEN=<your PAT>
```

Your next actions will depend on what you are trying to achieve. If you are creating a brand new deposit head to A.
If you are uploading new contents to an existing draft head to B.
If you are uploading new contents for _new version of an existing repo_ head to B.

If you are working in a **zenodo sandbox**, proceed to the next steps.
**Else**, make sure you have in your shell environment: `ZENODO_ENV=production`

You can include this in your `.Renviron` script _OR_ just 

```sh
export ZENODO_ENV=production`
```

### A - When creating a brand new deposit

```sh
Rscript $PID_REPO/R/zenodo-upload-draft.R
```

### B - When uploading to a draft deposit

- Create the deposit ID if it does not yet exist: 
  - If you are creating a new version of an existing repo, click 'create new version':
  <img width="1491" height="273" alt="image" src="https://github.com/user-attachments/assets/984fa492-b04f-41ca-be21-5e80e0341f08" />
  - If you are uploading contents to an existing draft or deposit on Zenodo, continue to the next step.
- Copy the record id or deposit id from the URL of the draft deposit. For example, from the URL `https://zenodo.org/records/24671588` the deposit id would be `24671588`.
  - Pastet this into the command below and then execute the shell command

```
ZENODO_DEPOSIT_ID=<deposit id> Rscript $PID_REPO/R/zenodo-upload-draft.R
```

Finally, you will need to review the deposit and then hit 'publish'! Godspeed!
