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

[dbaetscher@sedna BFAL]$ [dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_wholegenome_admixARRAY.sh
Submitted batch job 300584
```

### Population-level analyses

This step requires a tab-delimited file assigning each individual to a group (ind_id<TAB>group_assignment).

I assume the pops.txt file should include blacklisted individuals (that would be present in the checkpoint file).


```
[dbaetscher@sedna BFAL]$ lcWGSpipeline_pop-analyses_v1.1.py -p BFAL.ckpt -g pops.txt
A new script has been generated to calculate population-level and populaiton-pair-level metrics: /home/dbaetscher/workdir/BFAL/scripts/BFAL_popARRAY.sh.

```

This array script also includes all 3493 scaffolds as separate jobs, so I need to divide the array across multiple scripts as before.

```
# Can I launch all four of those array scripts like this?
[dbaetscher@sedna BFAL]$ sbatch ./scripts/BFAL_popARRAY*.sh
Submitted batch job 300594
[dbaetscher@sedna BFAL]$ squeue -u dbaetscher
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
300594_[25-1000%24      node pop_BFAL dbaetsch PD       0:00      1 (JobArrayTaskLimit)
          300594_1      node pop_BFAL dbaetsch  R       0:39      1 node35
          300594_2      node pop_BFAL dbaetsch  R       0:39      1 node36
          300594_3      node pop_BFAL dbaetsch  R       0:39      1 node36
          300594_4      node pop_BFAL dbaetsch  R       0:39      1 node33
          300594_5      node pop_BFAL dbaetsch  R       0:39      1 node07
          300594_6      node pop_BFAL dbaetsch  R       0:39      1 node07
          300594_7      node pop_BFAL dbaetsch  R       0:39      1 node08
          300594_8      node pop_BFAL dbaetsch  R       0:39      1 node08
          300594_9      node pop_BFAL dbaetsch  R       0:39      1 node09
         300594_10      node pop_BFAL dbaetsch  R       0:39      1 node09
         300594_11      node pop_BFAL dbaetsch  R       0:39      1 node10
         300594_12      node pop_BFAL dbaetsch  R       0:39      1 node10
         300594_13      node pop_BFAL dbaetsch  R       0:39      1 node11
         300594_14      node pop_BFAL dbaetsch  R       0:39      1 node11
         300594_15      node pop_BFAL dbaetsch  R       0:39      1 node12
         300594_16      node pop_BFAL dbaetsch  R       0:39      1 node12
         300594_17      node pop_BFAL dbaetsch  R       0:39      1 node13
         300594_18      node pop_BFAL dbaetsch  R       0:39      1 node13
         300594_19      node pop_BFAL dbaetsch  R       0:39      1 node14
         300594_20      node pop_BFAL dbaetsch  R       0:39      1 node14
         300594_21      node pop_BFAL dbaetsch  R       0:39      1 node15
         300594_22      node pop_BFAL dbaetsch  R       0:39      1 node15
         300594_23      node pop_BFAL dbaetsch  R       0:39      1 node16
         300594_24      node pop_BFAL dbaetsch  R       0:39      1 node16
```

It would be nice to have a description of what each of the file outputs contain/which ones are useful for additional analyses.

Determine whether it makes more sense to run R through the server rather than locally on my laptop (although for traveling next week, it would be good to have the data offline).



