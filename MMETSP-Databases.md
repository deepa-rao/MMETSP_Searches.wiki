## Important Files
* Fasta of all MMETSP peptides `CAM_P_0001000.pep.fa`
* [Download more MMETSP](https://zenodo.org/record/251828#.X9Lt-elKjvU)

When no longer at WHOI, you can't access the MMETSP data on Poseidon. Instead, download and transfer data to MIT nobackup1/drao/mmetsp (12/14/2020)

* [MMETSP Species Table](https://github.com/johnsolk/MMETSP/blob/master/imicrobe/MMETSP_Table.csv)
*  
* Transfer MMETSP data to engaging at MIT
> * Download data from [CyVerse, Discovery Environment](https://user.cyverse.org/services/mine) [Project 104 iMicrobe](https://www.imicrobe.us/#/projects/104)
> > * Start with the peptide fasta file, maybe get nucleotide later
> * `scp filename.txt username@eofe4.mit.edu:/directory/you/want/file/saved/`

## Download Output
1. Open a new terminal tab for you local computer
2. Login to FTP with <sftp drao@eofe4.mit.edu>
3. Go to the server directory with your model output <cd nobackup1/username/gudruns/experiment_name/run>
4. Make a local directory for the model output <lmkdir from_eofe>
5. Go into the newly made directory <lcd from_eofe>
6. Get all the output files and put them into the from_eofe directory <get -r output_filename> (e.g. dar1d_20161212_0001)