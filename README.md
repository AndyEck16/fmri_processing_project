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
*  proc_launcher.py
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
    
## Troubleshooting

