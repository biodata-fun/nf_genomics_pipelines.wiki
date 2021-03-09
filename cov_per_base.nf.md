This workflow is used for calculating the base coverage (read depth) for multiple alignment files in the BAM format. The pipeline will calculate the aggregated coverage across all the input BAM files for each of the bases in the genome.

# Dependencies
Samtools  
BedTools

# Docker image
The best way of running this pipeline is by using the following Docker image: 
https://hub.docker.com/repository/docker/elowy01/cov_per_region

# Nextflow configuration file
The configuration file that can be used with this pipeline can be found [here](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/nf_config/cov_per_base.config)

# Nextflow workflow
This workflow is implemented in the script named [cov_per_base.nf](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/workflows/cov_per_base.nf)

# Usage
