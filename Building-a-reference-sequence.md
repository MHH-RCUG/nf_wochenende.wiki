# New organisms
Get organisms from previous reference sequences (e.g. Neisseria bacilliformis):

```
# .fa.fai reference required
samtools faidx /path/to/old_reference_sequence.fa
# extract N. bacilliformis and save as 1.fa
samtools faidx /path/to/old_reference_sequence.fa NZ_CP059571.1_Neisseria_bacilliformis_strain_DSM_23338_chromosome__complete_genome > 1.fa 
```


Join all new organisms using cat:

```cat *.fa > x_neu.fa```

statistics - how many genome == Fasta headers exists? 
``` 
grep -c ">" *.fa
```