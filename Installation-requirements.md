## Installation requirements
### Conda Install
[![Anaconda-Server Badge](https://anaconda.org/stephenfordham/bacgenomepipeline/badges/installer/conda.svg)](https://anaconda.org/StephenFordham/bacgenomepipeline
) 
[![Anaconda-Server Badge](https://anaconda.org/stephenfordham/bacgenomepipeline/badges/platforms.svg)](https://anaconda.org/stephenfordham/bacgenomepipeline)

The simplest way to install BacGenomePipeline is running the following command:

    conda install -c stephenfordham bacgenomepipeline

I recommend installing BacGenomePipeline in a conda virtual environment:
For example:

    conda create -n pipeline
    
    conda activate pipeline
    
    (pipeline) conda install -c stephenfordham bacgenomepipeline

Enter y, when promoted to install dependenies in your terminal window. 

### Pip Install

Alternatively you can run the following commands:

     pip install BacGenomePipeline
     conda install -c bioconda filtlong==0.2.0
     conda install -c bioconda flye==2.8.1
     conda install -c bioconda abricate==1.0.1
     