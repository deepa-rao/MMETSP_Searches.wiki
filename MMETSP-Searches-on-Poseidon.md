### Login
* WHOI VPN w/ DUO push
* ssh drao@poseidon.whoi.edu
* password

## Prevent getting booted off
tmux new -s testsession

(To leave, do Ctrl+b and then hit d). You don’t need to do anything fancy (though you can, if you want - tmux is great!). When you do eventually get booted (usually either because your computer was sleeping for a bit or because of the VPN, when off-campus), use:

tmux attach-session -t testsession

Or, whatever you want to name your session. Hopefully this helps and more soon! (Oh, and use conda install -c conda-forge tmux to install tmux if not already installed).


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