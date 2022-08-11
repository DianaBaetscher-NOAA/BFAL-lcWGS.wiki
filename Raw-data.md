##### 18 July 2022

Laura grabbed the raw data from Novogene and set it up on sednagold (161.55.97.202).

She also created a very helpful workflow to streamline data analysis: [https://github.com/letimm/WGSfqs-to-genolikelihoods](https://github.com/letimm/WGSfqs-to-genolikelihoods)

On sedna, my raw data files will be moved here: ````/home/dbaetscher/rawdata/BFAL_20220718````

And my working directory will be here: ````/home/dbaetscher/workdir/BFAL````

### Moving the fq.gz files

Use the file_transfer_array.sh script from Laura.

Launch script on sedna
script requires samples.txt file with sample name prefix.


````
/sednagold/novaseq_20220713/usftp21.novogene.com/01.RawData
````
I want to make a list of the files and pop it into my own directory:````/home/diana.baetscher/albatross````

````
[diana.baetscher@akcoss-vu-202 01.RawData]$ for i in $(ls -d B*/); do echo ${i%%/}; done > /home/diana.baetscher/albatross/BFAL_files.txt
````

I will scp the BFAL files from sednagold to sedna (161.55.52.157).

I modified the ````file_transfer_array.sh```` script from Laura to parallelize the transfer from sednagold to sedna.

To get the line endings right, I ran this: ```[dbaetscher@sedna scripts]$ sed -i -e 's/\r$//' file_transfer_array.sh```

````
# there was an issue with the file_transfer script, so I copied the .fq.gz files into a single directory
cp **/B*.fq.gz /sednagold/BFAL

# then transfer those to sedna
./file_transfer_array.sh
````


The BFAL reference genome from Simon Yung Wa Sin (currently at the University of Hong Kong) is located on sedna here: 

````/home/dbaetscher/workdir/BFAL/genome````


Make a file that points to the fastqs

/home/dbaetscher/rawdata/BFAL_20220718/


playing around here: https://bioboot.github.io/web-2016/class-material/day3-fasta-practice.html

make a file with chromosome names:

```[dbaetscher@sedna genome]$ grep "^>" genome/BFAL.final.assembly.fa | less > chromosomes.txt
# and then remove the ">" in front of each scaffold

[dbaetscher@sedna BFAL]$ sed -e 's!>!!' chromosomes.txt > BFAL_chromosomes.txt

# and then rename if necessary.

# move all files from Laura's pipeline over to my sedna directory/
```

Okay, here's a real bummer. I need to rename my files because they include underscores and that breaks the pipeline. SO, I'll go ahead and set up a rename script.
```

for file in ./*-CKDL220014343-1A-HY5KWDSX3-L1-1.fq.gz ; do mv "$file" "${file//_/-}" ; done

for file in ./*.fq.gz ; do sed -r "s/^([^_]*:){2}/FFF:/"

```
That ended up being overly complicated, unfortunately. So I'm borrowing from Laura's approach - which doesn't seem terribly efficient either.

I use the name guide from Diana's pipeline to make a list of {previous_name},{corrected_name} for all files impacted by the shift. (Because I'm copying in a finite space, I break this up into chunks of 50 files at a time so I can remove old files after the copy has been checked.)
These list chunks can be found on sednagold/Gadus_macrocephalus/novaseq/sequencing_plate_rename_keys. After I have these files, I run a couple while loops.
The first while loop copies the ${original_filename} to a file named ${new_correct_filename}:
```
while read line
do
name=$(echo ${line} | awk -F "," '{print $1}')
new_name=$(echo ${line} | awk -F "," '{print $2}')
cp ${name} ${new_name}
done <test_rename.txt
```
I use the second while loop to confirm the copied file is identical to the original (paranoid) and remove the original file if that criterion is satisfied:
```
while read line
do
name=$(echo ${line} | awk -F "," '{print $1}')
new_name=$(echo ${line} | awk -F "," '{print $2}')
if cmp --silent -- ${name} ${new_name}
then rm ${name}
else echo "${name} and ${new_name} are not identical!"
fi
done < fastq_rename.txt

```
# using Laura's renaming script...

while read line
do
name=$(echo ${line} | awk -F "," '{print $1}')
new_name=$(echo ${line} | awk -F "," '{print $2}')
cp ${name} ${new_name}
done < fastq_rename.txt

```
while IFS=, read orig target; do
    cp "$orig" "$target"
done < fastq_rename.txt
```
to make matters worse, this line ending garbage was appended to my file. To get rid of it, I needed to go into Notepad++ Edit, EOL and set to Unix.

As soon as I fixed the sample name underscores, it worked!

```
[dbaetscher@sedna BFAL]$ lcWGSpipeline_step0-configure_v1.1.py -c BFAL_lcWGS_config.txt
Step 0 has finished successfully! You will find two new scripts in ./scripts/: /home/dbaetscher/workdir/BFAL/scripts/BFAL.final.assembly_bwa-indexSLURM.sh and /home/dbaetscher/workdir/BFAL/scripts/BFAL.final.assembly_faiSLURM.sh.
Both scripts can run simultaneously with 'sbatch'.
 However, there is no need to wait for these jobs to finish to move to step 1.
To continue on, call step 1 to generate scripts for fastQC and multiQC.
Remember to pass the newly-made checkpoint (.ckpt) file with the '-p' flag.

# progressing onward!
[dbaetscher@sedna BFAL]$ sbatch scripts/BFAL.final.assembly_bwa-indexSLURM.sh BFAL.final.assembly.faiSLURM.sh
Submitted batch job 286825


[dbaetscher@sedna BFAL]$ lcWGSpipeline_step1-qc_v1.0.py -p BFAL.ckpt
Step 1 has finished successfully! You will find two new scripts in ./scripts/: /home/dbaetscher/workdir/BFAL/scripts/BFAL-raw_fastqcARRAY.sh and /home/dbaetscher/workdir/BFAL/scripts/BFAL-raw_multiqcSLURM.sh.
/home/dbaetscher/workdir/BFAL/scripts/BFAL-raw_fastqcARRAY.sh must run prior to launching /home/dbaetscher/workdir/BFAL/scripts/BFAL-raw_multiqcSLURM.sh.
 However, there is no need to wait for these jobs to finish to move to step 2.
To continue on, call step 2 to generate a script for TRIMMOMATIC.
Remember to pass the checkpoint (.ckpt) file with the '-p' flag.

[dbaetscher@sedna BFAL]$ lcWGSpipeline_step2-trim_v1.0.py -p BFAL.ckpt
Step 2 has finished successfully! You will find three new scripts in ./scripts/: /home/dbaetscher/workdir/BFAL/scripts/BFAL_trimARRAY.sh, /home/dbaetscher/workdir/BFAL/scripts/BFAL-trim_fastqcARRAY.sh, and /home/dbaetscher/workdir/BFAL/scripts/BFAL-trim_multiqcSLURM.sh.
Each script must run in the above order and each job must finish before submitting the next.
While there is no need to wait before running step 3 to generate the alignment script, it is probably wise to wait until the multiQC script has completed and the results have been viewed in a web browser prior to submitting the script written by step 3.
Remember to pass the checkpoint (.ckpt) file with the '-p' flag.


# okay trying to run these scripts that were generated:
[dbaetscher@sedna BFAL]$ ./scripts/BFAL-raw_fastqcARRAY.sh
Lmod has detected the following error:  The following module(s) are unknown: "bio/fastqc/0.11.9"
```
The error is basically that the script is trying to source fastqc from laura's home directory (which throws a permission error). 

I needed to read the docs for sedna:

A quick primer on modules
Most of the bioinformatics software on the cluster can now be accessed via the ‘modules’ command.

First, before you use modules, add the bioinformatics software folder to the module search list.  Do the following while logged into the cluster from the command line.

```echo 'export MODULEPATH=${MODULEPATH}:/opt/bioinformatics/modulefiles' >> ~/.bashrc```

You will only need to do this once per user. You will then need to logout and log back into the cluster for the changes to make effect.  Once done you can type the following command.

```
[dbaetscher@sedna BFAL]$ ./scripts/BFAL-raw_fastqcARRAY.sh BFAL-raw_fqcARRAY_input.txt
Started analysis of BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 5% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 10% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 15% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 20% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 25% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 30% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 35% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 40% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 45% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 50% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 55% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 60% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 65% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 70% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 75% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 80% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 85% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 90% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Approx 95% complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz
Analysis complete for BFAL-TOR-50_CKDL220014342-1A_HY5KWDSX3_L1_2.fq.gz


[dbaetscher@sedna BFAL]$ ./scripts/BFAL-raw_multiqcSLURM.sh
./scripts/BFAL-raw_multiqcSLURM.sh: line 7: /home/ltimm/bin/hydraQC/bin/activate: Permission denied
./scripts/BFAL-raw_multiqcSLURM.sh: line 8: multiqc: command not found
```

I needed to install multiQC (via pip). First creating a virtual python environment (venv). The documentation for that is here:
```https://docs.python.org/3/library/venv.html``` and in the Sedna documentation.

```
[dbaetscher@sedna ~]$ python3 -m venv /home/dbaetscher/venv
[dbaetscher@sedna ~]$ source venv/bin/activate
(venv) [dbaetscher@sedna ~]$ pip install multiqc
Collecting multiqc
  Downloading https://files.pythonhosted.org/packages/08/74/23d79b7df154d5742e5b25b9cdf3cc352445290d90c7cc5fb770ba9911a4/multiqc-1.12-py3-none-any.whl (1.2MB)
    100% |████████████████████████████████| 1.2MB 1.0MB/s
Collecting coloredlogs (from multiqc)
Successfully installed MarkupSafe-2.0.1 certifi-2022.6.15 charset-normalizer-2.0.12 click-8.0.4 coloredlogs-15.0.1 colormath-3.0.0 commonmark-0.9.1 cycler-0.11.0 dataclasses-0.8 decorator-4.4.2 future-0.18.2 humanfriendly-10.0 idna-3.3 importlib-metadata-4.8.3 jinja2-3.0.3 kiwisolver-1.3.1 lzstring-1.0.4 markdown-3.3.7 matplotlib-3.3.4 multiqc-1.12 networkx-2.5.1 numpy-1.19.5 pillow-8.4.0 pygments-2.12.0 pyparsing-3.0.9 python-dateutil-2.8.2 pyyaml-6.0 requests-2.27.1 rich-12.5.1 simplejson-3.17.6 six-1.16.0 spectra-0.0.11 typing-extensions-4.1.1 urllib3-1.26.11 zipp-3.6.0
```


### Step1-QC

Submit script as a SLURM job. ```sbatch BFAL-raw_fastqcARRAY.sh```

### Step2-Trim

```
[dbaetscher@sedna BFAL]$ [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_trimARRAY.sh

[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL-trim_fastqcARRAY.sh

# before running multiQC, I need to activate the virtual environment
[dbaetscher@sedna ~]$ source venv/bin/activate
(venv) [dbaetscher@sedna ~]$

# then run the script
(venv) [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL-trim_multiqcSLURM.sh
Submitted batch job 287818

# and make sure it's working
(venv) [dbaetscher@sedna BFAL]$ squeue -u dbaetscher
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
            287818      node  multiQC dbaetsch  R       0:09      1 node07

```

### Step3-Align

Run the scripts in the order specified.

```
(venv) [dbaetscher@sedna BFAL]$ lcWGSpipeline_step3-align_v1.0.py -p BFAL.ckpt

# run the scripts produced by that command
(venv) [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_alignARRAY.sh
Submitted batch job 287861

# note: this step is considerably slower than the others... 12+ hours

(venv) [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_depthsARRAY.sh
Submitted batch job 288213

# all of the files are present, but the depth.csv file is empty...
# troubleshooting:

# here is the script:

#!/bin/bash

#SBATCH --job-name=depth
#SBATCH --cpus-per-task=5
#SBATCH --output=/home/dbaetscher/workdir/BFAL/job_outfiles/BFALdepths_%A-%a.out
#SBATCH --time=7-00:00:00
#SBATCH --array=1-137%32

JOBS_FILE=/home/dbaetscher/workdir/BFAL/scripts/BFAL_depthsARRAY_input.txt
IDS=$(cat ${JOBS_FILE})

for sample_line in ${IDS}
do
        job_index=$(echo ${sample_line} | awk -F ":" '{print $1}')
        depth_file=$(echo ${sample_line} | awk -F ":" '{print $2}')
        if [[ ${SLURM_ARRAY_TASK_ID} == ${job_index} ]]; then
                break
        fi
done

touch /home/dbaetscher/workdir/BFAL/bamtools/BFAL_depths.csv
mean_cov_ind.py -i ${depth_file} -o /home/dbaetscher/workdir/BFAL/bamtools/BFAL_depths.csv

# and here is the format of the input.txt file
66:/home/dbaetscher/workdir/BFAL/bamtools/BFAL_BFAL-KURE-21.depth.gz

# how does the mean_cov_ind.py get called? where is that? in the bin with other scripts?
# Well, that script is not currently part of the repo... so I had to get it via email from Sara and then manually add it to my bin, make it executable.
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_depthsARRAY.sh



# the results from this include a file with read depths per sample
# copy that file over to my laptop to take a look at which samples should be blacklisted (<1x coverage)

# NOTE: the depths.csv file is actually a .tsv file (for opening in R)
[dbaetscher@sedna BFAL]$ scp diana.baetscher@161.55.97.134:/home/diana.baetscher/BFAL_blacklist_1x.txt ./
```
another error on the github repo:
command: lcWGSpipeline_step3-align_vX.Y.py -p {EXAMPLE.ckpt} -b {EXAMPLE_blacklist_1x.txt}

format for blacklist file?


Anticipating Step4, I recalled a message from Laura in the Slack channel about issues with large numbers of scaffolds:

I've been testing out this change using sablefish (26000+ scaffolds) and there is an issue when you get to step4 (calculating genotype likelihoods across polymorphic sites). From what I can tell, slurm can only take arrays of 1000 or less, so if you have more scaffolds than that, you'll need to break the job up into denominations of 1000.
If the original script (Afim_polymorphicARRAY.sh) had the line --array=1-3281%24, there are now four scripts:
```
Afim_polymorphicARRAY-pt1.sh with --array=1-1000%24
Afim_polymorphicARRAY-pt2.sh with --array=1001-2000%24
Afim_polymorphicARRAY-pt3.sh with --array=2001-3000%24
Afim_polymorphicARRAY-pt4.sh with --array=3001-3281%24
```
This is the first part of the pipeline where this high number of scaffolds matters, but it will impact any later steps that analyze scaffolds in parallel and require a similar/equivalent change.


For BFAL, there are 3492 scaffolds.

## Step4-data

```
[dbaetscher@sedna BFAL]$ [dbaetscher@sedna BFAL]$ lcWGSpipeline_step4-data_v1.1.py -p BFAL.ckpt -b BFAL_blacklist_1x.txt
Step 4 has finished successfully! You will find two new scripts in ./scripts/:
/home/dbaetscher/workdir/BFAL/scripts/BFAL_globalARRAY.sh calculates genotype likelihoods across all sites on each chromosome (separately).
/home/dbaetscher/workdir/BFAL/scripts/BFAL_polymorphicARRAY.sh calculates genotype likelihoods across all polymorphic sites on each chromosome (separately).

Both scripts can run simultaneously.
After they have run, you will have genotype likelihoods (gls) and allele frequencies (maf) for all sites in the genome (global) and putatively variable sites (polymorphic).
Congratulations! This represents the end of data assembly.
```

Except...

```
[dbaetscher@sedna BFAL]$ [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY.sh
sbatch: error: Batch job submission failed: Invalid job array specification
```

Which suggests that the >1000 scaffolds is a problem for the global array script as well.

```
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p1.sh
Submitted batch job 288965
```
Okay, I'm trying to find the results from that process.

When I attempt to run the next set of scaffolds, I get an error:
```
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p2.sh
sbatch: error: Batch job submission failed: Invalid job array specification
```

The only output in the gls directory are called "global.arg."

There are supposed to be 1) genotype likelihoods (gls) and 2) allele frequencies (maf).

So it seems like neither of those were produced for the first batch of scaffolds.

the outfiles tell me that I need to reindex the fasta file. Did I ever index the fasta file?

```
       -> angsd version: 0.933 (htslib: 1.11) build(Nov 18 2020 15:18:57)
        -> Reading fasta: /home/dbaetscher/workdir/BFAL/genome/BFAL.final.assembly.fa
        -> fai index file: '/home/dbaetscher/workdir/BFAL/genome/BFAL.final.assembly.fa.fai' looks older than corresponding fastafile: '/home/dbaetscher/workdir/BFAL/genome/BFAL.final.assembly.fa'.
        -> Please reindex fasta file
```
Okay, doing that:
```
[dbaetscher@sedna genome]$ module load bio/samtools
[dbaetscher@sedna genome]$ samtools faidx BFAL.final.assembly.fa
```

Trying again...
```
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p1.sh
Submitted batch job 290049
[dbaetscher@sedna BFAL]$ squeue -u dbaetscher
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
290049_[4-1000%24]      node global_B dbaetsch PD       0:00      1 (Resources)
          290049_1      node global_B dbaetsch  R       1:03      1 node27
          290049_2      node global_B dbaetsch  R       1:03      1 node09
          290049_3      node global_B dbaetsch  R       1:03      1 node09
```


Great. That is working. Guessing it will take a little while. (6+ hrs)

Let's do the next batch and see if it's as easy as modifying the script for pt2.

Nope:
```
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p2.sh
sbatch: error: Batch job submission failed: Invalid job array specification
```
I checked with Giles <giles.goetz@noaa.gov> about my job array error. He supplied the following, helpful message:

_The job does need to be broken up, 1000 is the limit. Also you can't do things like 1001-2000 if I remember correctly. There are some workarounds depending on if the array number is important or not. One thing I did for a job that required a lot of sub jobs and it required that the array number was consistent (I was going through lines in a file pulling out sample_IDs based on the line number) is the following._

_I created several identical job scripts with the following lines_

#SBATCH --array=1-1000%40

_Then further down the script I had this_

POSMOD=1000
NEW_TASK_ID=$((${SLURM_ARRAY_TASK_ID} + ${POSMOD}))

_Then I used NEW_TASK_ID as my replacement for SLURM_ARRAY_TASK_ID. And for each script I would just increment POSMOD to whatever next set of a thousand jobs (0 for the first one, 1000 for the next, then 2000 etc..I needed to run. Note if your last batch of array jobs was less than 1000 you would have to change this._

I modified my script such that it now looks like this:

```
#!/bin/bash

#SBATCH --cpus-per-task=10
#SBATCH --time=7-00:00:00
#SBATCH --job-name=global_BFAL
#SBATCH --output=/home/dbaetscher/workdir/BFAL/job_outfiles/BFAL_global_%A-%a.out
#SBATCH --array=1-1000%24

module unload bio/angsd/0.933
module load bio/angsd/0.933

POSMOD=1000
NEW_TASK_ID=$((${SLURM_ARRAY_TASK_ID} + ${POSMOD}))

JOBS_FILE=/home/dbaetscher/workdir/BFAL/scripts/BFAL_angsdARRAY_input.txt
IDS=$(cat ${JOBS_FILE})

for sample_line in ${IDS}
do
	job_index=$(echo ${sample_line} | awk -F ":" '{print $1}')
	contig=$(echo ${sample_line} | awk -F ":" '{print $2}')
	if [[ ${NEW_TASK_ID} == ${job_index} ]]; then
		break
	fi
done

angsd -b /home/dbaetscher/workdir/BFAL/BFAL_filtered_bamslist.txt -ref /home/dbaetscher/workdir/BFAL/genome/BFAL.final.assembly.fa -r ${contig}: -out /home/dbaetscher/workdir/BFAL/gls/BFAL_${contig}_global -nThreads 10 -uniqueOnly 1 -remove_bads 1 -trim 0 -C 50 -minMapQ 15 -doCounts 1 -setminDepth 130 -setmaxDepth 2600.0 -GL 1 -doGlf 2 -doMaf 1 -doMajorMinor 1 -doDepth 1 -dumpCounts 3 -only_proper_pairs 1
```

Because the last batch is <1000, the script looks slightly different:
```
#!/bin/bash

#SBATCH --cpus-per-task=10
#SBATCH --time=7-00:00:00
#SBATCH --job-name=global_BFAL
#SBATCH --output=/home/dbaetscher/workdir/BFAL/job_outfiles/BFAL_global_%A-%a.out
#SBATCH --array=1-494%24

module unload bio/angsd/0.933
module load bio/angsd/0.933

POSMOD=3000
NEW_TASK_ID=$((${SLURM_ARRAY_TASK_ID} + ${POSMOD}))

JOBS_FILE=/home/dbaetscher/workdir/BFAL/scripts/BFAL_angsdARRAY_input.txt
IDS=$(cat ${JOBS_FILE})

for sample_line in ${IDS}
do
	job_index=$(echo ${sample_line} | awk -F ":" '{print $1}')
	contig=$(echo ${sample_line} | awk -F ":" '{print $2}')
	if [[ ${NEW_TASK_ID} == ${job_index} ]]; then
		break
	fi
done

angsd -b /home/dbaetscher/workdir/BFAL/BFAL_filtered_bamslist.txt -ref /home/dbaetscher/workdir/BFAL/genome/BFAL.final.assembly.fa -r ${contig}: -out /home/dbaetscher/workdir/BFAL/gls/BFAL_${contig}_global -nThreads 10 -uniqueOnly 1 -remove_bads 1 -trim 0 -C 50 -minMapQ 15 -doCounts 1 -setminDepth 130 -setmaxDepth 2600.0 -GL 1 -doGlf 2 -doMaf 1 -doMajorMinor 1 -doDepth 1 -dumpCounts 3 -only_proper_pairs 1
```
That worked. Here's the next two:
```
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p3.sh
Submitted batch job 292092

[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_globalARRAY-p4.sh
Submitted batch job 293092

# and then the polymorphic array scripts
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_polymorphicARRAY-p1.sh
Submitted batch job 293588
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_polymorphicARRAY-p2.sh
Submitted batch job 293624
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_polymorphicARRAY-p3.sh
Submitted batch job 293669
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_polymorphicARRAY-p4.sh
Submitted batch job 293673

```
