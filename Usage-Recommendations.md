### Usage Recommendations
<hr>

I recommend running BacGenomePipeline from your virtual environment.
To run BacGenomePipeline anywhere, make sure to run the following commands on your terminal:

    chmod +x BacGenomePipeline.py
    
Move executable to your selected bin directory
To find bin path on Linux, simply run:
 
     echo $PATH
     
Then copy script to bin path, for example:  
    
    cp BacGenomePipeline.py /home/stephen/.local/bin/BacGenomePipeline
    
 Now simply run the script as follows:
 
    BacGenomePipeline -f reads.fastq -n -d flye_amr_dir -p pol_dir -a bac_amr_dir
    
 
Alternatively, run BacGenomePipeline as shown below. Here, the fastq file **must** be
in the same working directory as the script calling it. 

## Running BacGenomePipeline Guide


 <img src=https://github.com/StephenFordham/BacGenomePipeline/blob/main/static/BacGenomePipeline.gif width=1000>
 

