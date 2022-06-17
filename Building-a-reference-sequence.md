Building a reference sequence based on an already existing one
## New organisms
Get organisms from old reference sequences (e.g. Neisseria bacilliformis):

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
### Blacklister
[Github Blacklister](https://github.com/colindaven/blacklister)
```
# First change input file, reference and number of threads used in script
# Number of threads used in the blacklister script should match the number defined in 
# the srun -c 24 command, eg 24 in this case.

# Reference FASTA needs a bowtie2 index
bowtie2-build -f myref.fa myref.fa

# run blacklister directly
bash blacklister.sh
# or run via SLURM
srun -c 24 bash blacklister.sh
```
## remove organisms from the current reference sequence
* copy the current sequence in a folder (.fa and .fai file)
* remove row containing the organism from the .fai file
```
bash split_fasta_names_samtools.sh
cd out/
cat *.fa > ../new_name.fa
```
