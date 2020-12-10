On the engaging cluster, users have 3 places they can store their files in:

/home/drao - This space has a quota of 100GB and is backed up daily.

/nobackup1c/users/drao - This space is a lustre parallel file system with a 1TB quota and is not backed up.

/pool001/drao - This space is a NFS file system with 1TB quota that is not backed up either.

If you're running out of space on /home/drao, you can move some of your directories or files to either /nobackup1c or /pool001 to free up space in your home directory without having to delete anything.

You can see the files in the directory you are in that are using the most space with the ls -lrS command. It looks like most of your bigger files are in /home/drao/miniconda3/pkgs .