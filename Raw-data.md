18 July 2022

Laura grabbed the raw data from Novogene and set it up on sednagold (161.55.97.202).

She also created a very helpful workflow to streamline data analysis: [https://github.com/letimm/WGSfqs-to-genolikelihoods](https://github.com/letimm/WGSfqs-to-genolikelihoods)

````
/sednagold/novaseq_20220713/usftp21.novogene.com/01.RawData
````
I want to make a list of the files and pop it into my own directory:````/home/diana.baetscher/albatross````

````
[diana.baetscher@akcoss-vu-202 01.RawData]$ ls B* > /home/diana.baetscher/albatross/BFAL_files.txt
````

I will scp the BFAL files from sednagold to sedna (161.55.52.157).

I still need the BFAL reference genome from Simon Yung Wa Sin (currently at the University of Hong Kong). Alternatively, I could begin using the reference genome from STAL from NCBI.

