## Wochenende output files

Our pipeline includes flexible quality control, trimming, mapping, read filtering and normalization. The overall flow of information through the Wochenende pipeline including all modular steps and tools is illustrated in the following figure:
![Wochenende_Fig1 drawio-1-min](https://user-images.githubusercontent.com/80674803/181294789-271244e8-c34c-493d-8894-b938d24a9179.png)

Wochenende produces many output files:



* .ndp. # Removal of non-unique reads with Perldup
* .lc. # Removal of low-complexity sequences by Prinseq
* .trm. # Trimming with Trimmomatic 
* .trm.bam # Alignment: Initial, unsorted BAM. Can usually be deleted.
* .unmapped. # get unmapped reads from BAM in fastq format, can be further analyzed
* .s. # Sorted BAM output file
* flagstat.txt # Information on number of QC-passed and -failed, duplicate and mapped reads  
                                                                                                      
* .ns. # PE files only, not sorted. Sorting follows the .fix step
* .fix. # PE files only, fixed Paired End reads  
                                                                                              
* .bam.txt # Samtools index stats - chromosome/species counts
* .mm. # Mismatch filter applied as configured, keep only reads with x mismatches 
* .dup. # Samtools mark duplicates, duplicates excluded
* .mq20./.mq30. # Mapping quality cutoff, retain only MQ20/MQ30 reads
* .calmd. # Samtools calmd, calculate MD tags on a BAM file (to enable easily viewing SNPs in some genome browsers like JBrowse).
