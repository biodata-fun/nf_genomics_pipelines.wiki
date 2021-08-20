This workflow is used to download files from the European Nucleotide Archive [(ENA)](https://www.ebi.ac.uk/ena/browser/home).
This tool uses two different programs for accessing and downloading the files: `wget` or `ascp` (the Aspera command line tool). `ascp` is generally faster but the choice depends on the user

# Dependencies
* [wget](https://www.gnu.org/software/wget/)
* [ascp](http://download.asperasoft.com/download/docs/cli/3.7.7/user_linux/webhelp/index.html)
* [md5](https://en.wikipedia.org/wiki/Md5sum#:~:text=md5sum%20is%20a%20computer%20program,digital%20fingerprint%20of%20a%20file.&text=Most%20commonly%2C%20md5sum%20is%20used,error%20or%20non%2Dmalicious%20meddling.) 

# Nextflow configuration file
The configuration file that can be used with this pipeline can be found [here]()