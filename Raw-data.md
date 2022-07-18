##### 18 July 2022

Laura grabbed the raw data from Novogene and set it up on sednagold (161.55.97.202).

She also created a very helpful workflow to streamline data analysis: [https://github.com/letimm/WGSfqs-to-genolikelihoods](https://github.com/letimm/WGSfqs-to-genolikelihoods)

A few important notes:
* Currently, one cannot access sedna directly from the network at ABL. Instead, ssh into a VM (in my case, the VM I use for eDNA analyses - 161.55.97.134) and then ssh into sedna from the VM.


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
[diana.baetscher@akcoss-vu-202 01.RawData]$ ls B* > /home/diana.baetscher/albatross/BFAL_files.txt
````

I will scp the BFAL files from sednagold to sedna (161.55.52.157).

I still need the BFAL reference genome from Simon Yung Wa Sin (currently at the University of Hong Kong). Alternatively, I could begin using the reference genome from STAL from NCBI.

