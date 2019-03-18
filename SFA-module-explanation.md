# Existing simple first analysis and/or statistics
It is always good to have some simple overview over the new data. That is the simple motivation, which lead to the creation of this module. It is planed to improve and expand this module.

## Compensating InDel analysis.
While searching for valid names, compensating InDels are sometimes shortened to cInDels or compInDels.

### Idea and motivation
Insertions and deletions destroying sometimes the protein through a frameshift. But there are cases, in which the frameshift will be compensated through a second or third frameshift. This extension has the only goal to find and analyze this cases.

### Input
This module can be used with the normal navip.py with the --sfa option.
It needs the vcf-file, produced by NAVIP because of the NAV1 Information inside the INFO column. 
The out path to an existing folder will be used to create the output files.
The --bpr option stands for base pair range. This is defined as the maximum difference between the new DNA starting position (inside the CDS) of the InDels. A bpr value of 500 means every cInDel with 2 to 500 range to the next cInDel will be searched.
There exist the optional option --ecc as well. It disables the mod operation while searching for cIndels. It was first a bug, but is now a feature: Without the mod operation the only cInDels found will be compensated through the opposite: Insertions with Deletions and Deletions with Insertions.

### Output
Every run will produce two output files (2019-03-19). There exist a high chance for more files in the future. They are named like this without the --ecc option:<br>
transcripts_unique_compInDels_55bpr.txt<br>
transcripts_isoform_compInDels_55bpr.txt<br>

They are named like this with the --ecc option:<br>
transcripts_isoform_compAA_55bpr.txt<br>
transcripts_unique_compAA_55bpr.txt<br>

The files will look like this, but with tab instead of whitespaces:<br>
\#transcripts with X indels (cumultative) - unqiue dataset - compInDels - to max distance:55<br>
\#max_bp_between_compensation_fs	X=2	X=3	X=4<br>
2	18	0	0<br>
3	42	0	0<br>
4	91	0	0<br>
[...]<br>
53	229	8	4<br>
54	230	8	4<br>
55	231	9	5<br>
The first row is a shortened description. A reminder, that every row the new cInDels will be added and the options used for this data set. The second row is the format description. The first column is the max bpr used for the cInDels. The "X=" values are the numbers of cInDels, which together neutralized the frameshift. The second data row:<br>
3	42	0	0<br>
indicates, that with a max distance of 3 between the cInDels there are 42 transcripts affected. The X=2 column means the 42 affected transcripts are having a cInDel set of two and there are 0 cases in which three or four cInDels together compensate the frameshift.