This workflow is used for calculating the base coverage (read depth) from multiple alignment files in the BAM format. The pipeline will calculate the aggregated coverage across all the input BAM files for each of the bases in the genome.

# Dependencies
Samtools  
Bedtools  
Bgzip

# Docker image
The best way of running this pipeline is by using the following Docker image: 
https://hub.docker.com/repository/docker/elowy01/cov_per_region

# Nextflow configuration file
The configuration file that can be used with this pipeline can be found [here](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/nf_config/cov_per_base.config)

# Nextflow workflow
This workflow is implemented in the script named [cov_per_base.nf](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/workflows/cov_per_base.nf)

# Usage
```
nextflow -C cov_per_base.config run cov_per_base.nf --file <aln_paths.txt> --genome <genome.txt> --window <int>'
```
## Parameters
### --file
This is a text file with the paths of the BAM files that will be analysed. For example:
```
/path/to/input.bam
/path/to/input1.bam
...
```
### --genome
This text file is required by Bedtools and contains two tab-separated columns:
```
<chromosome names>\t<sizes> 
```
For example:
```
chr1  248956422
chr2  242193529
...
```
### --window
This is an integer representing the size in bases of the genomic windows used for dividing the genome. Each of the windows will be analysed in parallel so the time taken for calculating the coverage is reasonable.

# Output
