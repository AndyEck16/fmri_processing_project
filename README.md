# fMRI processing pipeline on CHPC cluster

## Introduction

## Setup For Accessing Your CHPC Cluster Node

### CHPC Account Setup

**NOTE: You need to have completed your HIPAA training via Learn@Work and have a copy of that certificate to upload for this step.**\

Before you’re able to connect to CHPC, you need to set up an account with them.
Their main webpage has information on this, along with a lot of other helpful information on interacting with their system. Main website is: docs.chpc.wustl.edu (or currently findable via googling “RCIF wustl.”
Go to their main page, and click “Account” from the list of topics at left. It should have a link to their account request form. 


### Initial login steps for CHPC cluster

The CHPC website [docs.chpc.wustl.edu](docs.chpc.wustl.edu) has instructions on logging in under the ‘Connect’ topic tab at left of the site. \
Important points here are: 
* If you’re not on campus, you’ll need to VPN first before connecting
* Your login username/pw is your main WUSTL Key (the main one you use to login to most WUSTL services), and it will auto-update when you change your WUSTL password.
* It suggests you log into the main login cluster node via ssh -Y user@login3.chpc.wustl.edu. This will attempt to login to one of the 2(!) login cluster nodes that CHPC provides.
  - Some things might depend on which login node you end up getting, so look out for that!
  - If you want to login to one or the other specifically, replace login3 with login3-01 or login3-02
* The login nodes are just for logging in, not for processing! 
  - Use the login notes just to start a slurm job on a partition or your cluster. Info on doing this on the CHPC site under “Slurm Basics” topic.
  - Using the login node for processing can degrade system availability for all users, and that makes IT sad

### ssh key-pair setup

### Setup and Run Slurm Job

### Connect VS Code to your host node

## Initial Download of Code Files and test data

### Download Code Files

### Download Singularity Image

### Download Sample Test Data

## Setup and Install Required Libraries and Modules

### Create python virtual environment

### NORDIC

### TEDANA

### Singularity Image

The FreeSurfer related steps of this pipeline are accomplished inside of a apptainer singularity image hosted on Docker and provided by DCAN-UMN.\
The path to the docker image is [https://hub.docker.com/r/dcanumn/abcd-hcp-pipeline](https://hub.docker.com/r/dcanumn/abcd-hcp-pipeline)

** IMPORTANT ** As of this writing, there is a missing python library in the current version of this image. You can add custom steps when downloading/building the apptainer to correct this, in which case ** you'll skip the download step and go instead to the [download custom modified image](#download-custom-modified-image) section below **

#### Downloading the docker image

Navigate to the directory where you'd like to copy the singularity image to. Then call the following command, where the very last bit after the last colon is the tag of the version of the image you want:
`singularity pull name-you-want-image-to-have.sif docker://dcanumn/abcd-hcp-pipeline:0.2.x-test
This will pull the image with the tag 0.2.x-test from the Docker page, which is the latest image available at time of writing. ** Note: This image is missing the "packaging" library from python, which will cause an error in the Summary stage unless you install it manually by following the steps in the next section **

#### Download Custom Modified Image

We needed to modify the available singularity image on the Docker side in order to install the 'Packaging' python library, which was inadvertently missing.

We can build an apptainer imageMake a file called custom.def, and put the following text into it:
```
Bootstrap: docker
From: dcanumn/abcd-hcp-pipeline:0.2.x-test

%post
    # Install missing python dependencies
    pip install --no-cache-dir packaging
```

Then run the following command to download the base docker and have it modify itself using the recipe defined in this custom.def file:
`apptainer build my-custom-image.sif custom.def`




## Modify Code Files for your specific cluster and test data

### Modify path-dependent lines in code files

## Overview of Pipeline
The starting point of the pipeline is the file ME_ABCD_pipeline_testing.sh. For our testing we’ve been calling individual lines from this file, but should be able to be called as a command with 6 command arguments.

### Main Files In Pipeline

The main files involved in this pipeline are:
* ME_ABCD_pipeline_testing.sh
  - This is the main file that sets up input data and calls the functions for each step of the pipeline
* Multiecho_Processing/Run_ME_Processing.py
  - This python script calls various steps of the pipeline (pretty much every step excluding FreeSurfer things)
  - The last command line argument here runs a various 'step' of the pipeline
    - Step 1: NORDIC
    - Step 2: TEDANA
    - Step 3: "Finalizes" files by deleting fake niftis, copying tedana outputs, etc
    - Step 4: Copy TRUE MOTION files back to MNINonLinear folder
* proc_launcher.py
  - Constructs a command to pass to jobscript_norf.sh
  - User can pick one or multiple steps to include in the built command, from PreFreeSurfer, FreeSurfer, PostFreeSurfer, FMRIVolume, FMRISurface, DCANBOLDProcessing, ExecutiveSummary, CustomClean
* jobscript_norf.sh
  - Accepts a command from proc_launcher and passes it to the singularity image

### Pipeline Steps

The main steps in order are:
1)	dcm2bids to convert from DICOM files to BIDS format
2)	In new bids folder structure, copy over the run-01 data with its duplicate run-02 data
3)	Run NORDIC via Run_ME_Processing.py with option argument '1'
    - Denoise echos
5)	Run TEDANA via Run_ME_Processing.py with option argument '2'
    - Combine echos into 1
6)	Run PreFreeSurfer, Freesufer, and FMRIVolume steps
7)  Clean and link fmaps
8)  Run FMRIVolume step again
9)  Copy true motion files back to MNINonLinear folder via Run_ME_Processing.py with option argument '4'
10) Run FMRISurface thru ExecutiveSummary Steps via proc_launcher
11) Run Session_Summary

### Running the pipeline

#### Setting up input data

#### Loading Required Libraries
    
## Troubleshooting

### Python Environment Switching Causes commands and installed python libraries to not be found
Some steps seem to switch python environments on you, causing commands or libraries you'd expect to be callable to not be found.\
This seems to happen after NORDIC and/or TEDANA steps, and possibly others, still troubleshooting here.
Recommended workaround here is to deactivate and reactivate python environments between steps if you're having issues:
```
(some_environment) bash-5.1$ deactivate
bash-5.1$ source /home/your/env/.venv/bin/activate
(your_environment) bash-5.1$
```

### Issues Running apptainer

We ran into some issues running the apptainer singularity image in the jobscript_norf.sh script. We took the following steps that seemed to get things working, but here is the final working command we ended up with:
```
/usr/bin/apptainer run --cleanenv --contain \
-B /scratch/eck/mount_debug_data:/tmp \
-B /scratch/eck/sleep_pbd_study:/bids_input \
-B /scratch/eck/sleep_pbd_study/derivatives/DCAN_Pipeline:/output \
-B /home/eck/fmri_pipeline_project/code_resources/license.txt:/opt/freesurfer/license.txt \
/ceph/chpc/shared/benjamin_kay_group/abcd-hcp-pipeline_Sept2026.sif /bids_input /output --freesurfer-license=/opt/freesurfer/license.txt \
--participant-label $1 \
--session-id $2 \
--stage $3 \
--ncpus $4
```

* We needed to use the fully qualified name "/usr/bin/apptainer" to get the command to consistently run. Suspect there was some simlink issues with the previous 'singularity' command
* We needed to add the --cleanenv and --contain options
  - --cleanenv prevents host environment variables from being passed into the image
  - --contain replaces default shared directories with empty, temporary ones. Suspect this was an issue with the image trying to write directly to areas on the cluster
* We needed to add a virtual mount to change things from being written to /tmp to instead be written somewhere in our /scratch directory
  - This is what the `-B /scratch/eck/mount_debug_data:/tmp` part of the command does
  - CHPC seems to restrict things written to /tmp?

### Running inside apptainer shell

If for whatever reason you want to just open a shell inside the singularity image instead of running the default starting command, you can modify the command used to run the apptainer by replacing 'run' with 'shell' and deleting everything after the path to the image
```
/usr/bin/apptainer shell --cleanenv --contain \
-B /scratch/eck/mount_debug_data:/tmp \
-B /scratch/eck/sleep_pbd_study:/bids_input \
-B /scratch/eck/sleep_pbd_study/derivatives/DCAN_Pipeline:/output \
-B /home/eck/fmri_pipeline_project/code_resources/license.txt:/opt/freesurfer/license.txt \
/ceph/chpc/shared/benjamin_kay_group/abcd-hcp-pipeline_Sept2026.sif
```
