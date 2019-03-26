# Existing simple first analysis and/or statistics
It is always good to have some simple overview over the new data. That is the simple motivation, which led to the creation of this module. It is planed to improve and expand this module.

## Compensating InDel analysis.
While searching for valid names, compensating InDels are sometimes shortened to cInDels or compInDels. A cInDel event is in here the combination of two or more InDels, which combined, will compensate the frameshift.

### Idea and motivation
Insertions and deletions destroying sometimes the protein through a frameshift. But there are cases, in which the frameshift will be compensated through a second or third frameshift. This extension has the only goal to find and analyze this cases.

### Input
This module can be used with the normal navip.py with the --sfa option.
It needs the vcf-file, produced by NAVIP because of the NAV1 Information inside the INFO column. 
The out path to an existing folder will be used to create the output files.
The option --format defines which of the image formats png,pdf,ps,eps or svg will be used. The string after --format will be handled like a comma seperated list and will create an image file for every type of format. 
There exist the optional option --ecc as well. It disables the mod operation while searching for cIndels. It was first a bug, but is now a feature: Without the mod operation the only cInDels found will be compensated through the opposite: Insertions with Deletions and Deletions with Insertions.

### Output
Every run will produce at least eigth output files (2019-03-25). There exist a low chance for more files in the future. They are named like this without the --ecc option:<br>
transcripts_isoform_cInDels.svg<br> \#image
transcripts_isoform_cInDels.txt<br>
transcripts_isoform_cInDels_TIDs.txt<br>
transcripts_isoform_cInDels_TIDs_detailed.txt<br>
transcripts_isoform_cInDels_TIDs_detailed_sorted_by_TID.txt<br>
transcripts_unique_cInDels.svg<br> \# image
transcripts_unique_cInDels.txt<br>
transcripts_unique_cInDels_TIDs.txt<br>

The possibility for genes to have many transcripts/isoforms led to a higher number of cases for cInDel events. This is the reason for splitting a part of the output into "unique" and "isoform". The files transcripts_isoform_cInDels.txt and transcripts_unique_cInDels.txt will look like this, but with tab instead of whitespaces:<br>
\#transcripts with X indels<br>
\#distance_between_compensation_fs	X=2	X=3	X=4	X=5<br>
1	30	0	0	0 <br>
2	59	0	0	0<br>
3	115	0	0	0<br>
4	68	0	0	0<br>
5	26	0	0	0<br>
6	35	3	0	0<br>
[...]<br>
The first two rows are a shortened description of the format. The first column is the distance_between_compensation_fs value. It is the maximal absolute distance between the the new CDS positions of all compensation InDels. A distance of 1 means all InDels are directly one after another while a distance of 2 means one unaffected base between the InDels. The "X=" values are the numbers of cInDels involved in the cInDel event. The data row:<br>
6	35	3	0	0<br>
indicates, that with a max distance of 6 between the cInDels there are 38 transcripts affected. The X=2 column means the 35 affected transcripts are having a cInDel set of two and there are 3 cases in which three cInDels together compensate the frameshift. In this case the distance is measured between the first and the last cInDel.<br>

The files transcripts_isoform_cInDels_TIDs.txt and transcripts_unique_cInDels_TIDs.txt will look like ths: <br>
\#Header: \> \<bp\> \<quantity of involved InDels for one compensating InDel (cInDel) event\>  <br>
\#Data line: \<tid\>,\<tid\>....\<tid\> max 10x per line <br>
\>1 2 <br>
AT1G22060.1,AT1G22060.2,AT1G22370.2,AT1G31400.1,AT1G34575.1,AT1G37140.1,AT1G37140.2,AT1G52000.1,AT1G52000.2,AT2G24690.1 <br>
AT2G24690.2,AT2G29120.1,AT2G29490.1,AT3G11010.1,AT3G11010.2,AT3G11010.3,AT3G11010.4,AT3G11010.5,AT3G11010.6,AT3G50060.1 <br>

The file transcripts_isoform_cInDels_TIDs_detailed.txt looks like this: <br>
\#Header: \> \<bp\> \<quantity of involved InDels for one compensating InDel (cInDel) event\>  <br>
\#Data line: \<tid|cInDel-event 1| cInDel-event2| ....\> <br>
\#cInDel-event:\<Chr\>,\<Pos\>,\<CDS-Pos\>,\<frameshift-value\>;\<Chr\>,\<Pos\>,\<CDS-Pos\>,\<frameshift-value\> [...]<br>
\#frameshift-value: integer values: deletion: -1,-2 bases; insertion: 1,2 bases<br>
\>3 2<br>
AT1G06220.1|Chr1,1900873,350,2;Chr1,1900874,353,1<br>
AT1G06220.2|Chr1,1900873,350,2;Chr1,1900874,353,1<br>
AT1G27170.1|Chr1,9436258,1442,-1;Chr1,9436262,1445,-2|Chr1,9436894,1994,2;Chr1,9436895,1997,-2<br>
AT1G27170.2|Chr1,9436258,1442,-1;Chr1,9436262,1445,-2|Chr1,9436894,1994,2;Chr1,9436895,1997,-2<br>
<br>
The same information can be found inside transcripts_isoform_cInDels_TIDs_detailed_sorted_by_TID.txt, but more compact while searching for all events inside one transcript: <br>
\#Data line: \<tid\>,\<quantity cindel-events\>|\<max_bpr\>,\<InDel_quantity\>,cInDel-event 1|\<bpr\>\<InDel_quantity\>,cInDel-event2| ....\>  <br>
\#cInDel-event:\<Chr\>,\<Pos\>,\<CDS-Pos\>,\<frameshift-value\>;\<Chr\>,\<Pos\>,\<CDS-Pos\>,\<frameshift-value\> [...] <br>
AT1G23250.2,1|79,2,Chr1,8255303,458,2;Chr1,8255229,537,1<br>
AT1G27180.1,5|12,2,Chr1,9440149,285,1;Chr1,9440154,297,2|12,2,Chr1,9440161,309,1;Chr1,9440166,321,-1|1110,2,Chr1,9441673,861,-2;Chr1,9442871,1971,-1|5,2,Chr1,9443928,2867,1;Chr1,9443929,2872,-1|154,2,Chr1,9444900,3842,-2;Chr1,9445056,3996,-1<br>
The second entry is a transcript with five different cInDel events, separated by "|". The first value, the \<max_bpr\> is the maximal distance from the first to the last InDel of this event. The second value is the number of involved InDels, followed by chromosome, position, CDS position and the frameshift-value. The insertion of one or two additional nucleotides are shown as 1 or 2, while the deletion of one or two nucleotides are shown as -1 and -2. 

