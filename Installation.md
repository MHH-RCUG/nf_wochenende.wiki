# Installation

* We only recommend using Wochenende on Linux 64 bit (typical on servers). We have not tested on Macs.
* We recommend using [Bioconda](https://bioconda.github.io/) for installation of the tools used by our pipeline.
* Expect to use at least 40-50 GB RAM per fastq being processed (mainly for bwa mem or minimap2 alignment)

## 1. First steps

If not already installed, install **miniconda** 64bit and **mamba** to speed things up. 

Mamba should be as simple as `conda install mamba -n base -c conda-forge`


## 2. Install Nextflow

Follow installation [at this link](https://www.nextflow.io/docs/latest/getstarted.html#installation)

## 3. Get the Wochenende software from Github (either download the zip or git clone)

`git clone https://github.com/MHH-RCUG/nf_wochenende.git`

or download

`wget https://github.com/MHH-RCUG/nf_wochenende/archive/refs/heads/main.zip`

## 4. Prepare your Wochenende conda environment

`conda activate base`

`mamba env create --file env.wochenende.minimal.yml`

Now most software should be installed. 

Test if a package can be found

`conda activate wochenende`

`samtools`
 

## 5.






Clone or download the repository to your local machine.
git clone https://github.com/MHH-RCUG/wochenende.git OR wget https://github.com/MHH-RCUG/wochenende/archive/master.zip

Create a conda environment for the pipeline. You should have first installed miniconda 64-bit Linux.
cd wochenende
conda env create -f env.wochenende.minimal.yml
Install all the other tools.

[ABRA2](https://github.com/mozack/abra2)
Download a reference sequence from https://owncloud.gwdg.de/index.php/s/TpILOi3TluJZewg, or create your own.

a) If you want to use bwa mem as aligner (recommended for short reads), you'll need to create an index of that fasta reference sequence as usual, eg. gunzip x.fa && bwa index x.fa x.fa &. Minimap2 works with fasta directly without this step.

Important! Edit the configuration section of config.yaml to set the paths to the tools, tmp directory and reference sequences. Use a code editor to avoid breaking the yaml format.

Edit the paths to Wochenende and optionally haybaler in setup.sh

Run bash setup.sh to configure Wochenende BASH environment variables (for current user and server only)

Log out, and log back in to allow bash to read the environment variables (or source ~/.bashrc )

Activate the conda environment before running the pipeline. conda activate wochenende

Optional: run the tests, see below.