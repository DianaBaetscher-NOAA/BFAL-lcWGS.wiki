### PCA & Admixture

```
# running the first python script to generate the following job array scripts
[dbaetscher@sedna BFAL]$ lcWGSpipeline_pca-admixture_v1.1.py -p BFAL.ckpt -k 6
Four scripts have been generated: /home/dbaetscher/workdir/BFAL/scripts/BFAL_concatenate_beagles.sh, /home/dbaetscher/workdir/BFAL/scripts/BFAL_pcangsdARRAY.sh, /home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_pcangsd.sh, and /home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_admixARRAY.sh.
/home/dbaetscher/workdir/BFAL/scripts/BFAL_concatenate_beagles.sh must run before /home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_pcangsd.sh and /home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_admixARRAY.sh.
/home/dbaetscher/workdir/BFAL/scripts/BFAL_pcangsdARRAY.sh will run pca for each chromosome.
/home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_pcangsd.sh will run pca for the whole genome polymorphic data.
/home/dbaetscher/workdir/BFAL/scripts/BFAL_wholegenome_admixARRAY.sh will launch an array of admixture jobs, testing every value of K between 1 and the max k value entered by the user.
[dbaetscher@sedna BFAL]$

# Given that message, I went ahead and started the first script:
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_concatenate_beagles.sh
Submitted batch job 297084

# and then onto the first part of the next script:
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_pcangsdARRAY-p1.sh
Submitted batch job 297089

# that seems to be working, so I'll go ahead and make the rest of the files and submit those jobs as well.
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_pcangsdARRAY-p2.sh
Submitted batch job 298089
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_pcangsdARRAY-p3.sh
Submitted batch job 298121
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_pcangsdARRAY-p4.sh

# so I'm a little bit confused because the remaining scripts aren't exactly named as described in Laura's tutorial.
# There is BFAL_wholegenome_pcangsd.sh and BFAL_wholegenome_admixARRAY.sh

[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_wholegenome_pcangsd.sh
Submitted batch job 300583
```

