### Login
* WHOI VPN w/ DUO push
* ssh drao@poseidon.whoi.edu
* password

### Search
* home directory: /vortexfs1/home/username
* initialize search
    * module load bio, module load blast
* experiment directory /vortexfs1/home/username/mmetsp
* create a fasta file of the sequence you wish to blast (ex. mete.fa)
* search:
    * tblastn -query mete.fa -db /vortexfs1/omics/data/mmetsp/johnson/nt/MMETSP-combined.nt.fa -out mete2.out
    * format 7:
         * tblastn -query mete.fa -db /vortexfs1/omics/data/mmetsp/johnson/nt/MMETSP-combined.nt.fa -out mete2.out -outfmt=7 

## Download results to home computer from Poseidon:
* scp username@poseidon:/file/to/send username@remote_2:/where/to/put

## Analyze Data
* MMETSP Table: `https://github.com/johnsolk/MMETSP/blob/master/imicrobe/MMETSP_Table.csv`

## Compile FASTA file from MMETSP ids
* grep -w -A 2 -f  test.txt test.fa --no-group-separator