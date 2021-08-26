This workflow is used to download files from the European Nucleotide Archive [(ENA)](https://www.ebi.ac.uk/ena/browser/home).  
This tool uses two different programs for accessing and downloading the files: `wget` or `ascp` (the Aspera command line tool).`ascp` is generally faster but the choice depends on the user.  
This workflow will also calculate the `md5sum` values of the downloaded files so the file integrity can be checked.

# Dependencies
* [wget](https://www.gnu.org/software/wget/)
* [ascp](http://download.asperasoft.com/download/docs/cli/3.7.7/user_linux/webhelp/index.html)
* [md5](https://en.wikipedia.org/wiki/Md5sum#:~:text=md5sum%20is%20a%20computer%20program,digital%20fingerprint%20of%20a%20file.&text=Most%20commonly%2C%20md5sum%20is%20used,error%20or%20non%2Dmalicious%20meddling.) 

# Nextflow configuration file
The configuration file that can be used with this pipeline can be found [here](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/nf_config/downloadFromENA.config)

# Nextflow workflow
This workflow is implemented in the script named [downloadFromENA.nf](https://github.com/biodata-fun/nf_genomics_pipelines/blob/main/workflows/downloadFromENA.nf)

# Usage
```
nextflow -C downloadFromENA.config run downloadFromENA.nf --file file_paths.csv
```
## Parameters
### --file
This parameter is used to specify the files to be downloaded from the archives. This file needs to follow the format:
```
'url,dest'
/vol1/ERZ454/ERZ454001/ERR1457180.cram,/target/dir/ERR1457180.cram
```
Where the line with the header (`url,dest`) is necessary, the first column is the file location in the ENA directory structure and the second contains the target destination for the downloaded file.

### --wget true|false
If true, then the file will be downloaded using `wget`
### --ascp  true|false
If true, then the file will be downloaded using `aspera` (recommended)
# Output
The file/s retrieved from the ENA will be placed in the paths specified with the second column of the csv file specified by the `--file` parameter. Also, a directory named `MD5DIR` will be used to put the `md5sum` output.