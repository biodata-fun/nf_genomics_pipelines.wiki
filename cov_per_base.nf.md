This workflow is used for calculating the base coverage (read depth) for multiple alignment files in the BAM format. The pipeline will calculate the aggregated coverage across all the input BAM files for each of the bases in the genome.

Dependencies
SAMTools
BEDTools

Docker image
The best way of running this pipeline is by using the following Docker image: 
https://hub.docker.com/repository/docker/elowy01/cov_per_region