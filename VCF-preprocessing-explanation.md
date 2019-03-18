# Warning and additional information
This module is not a quality control mechanism but necessary to remove conflicting data. (18.03.2019)
There is a plan for the future to maybe implement more quality related features, but at the moment a deletion with a quality score of 1 can be the reason for rejecting multiple substitutions with a high quality score.
On the other hand, you can use this module after quality control mechanism.
Read the section "Changes and filter mechanics" for related information.

# Purpose
The purpose of the "VCF preprocessing" module is to correct and simplifier the VCF input file. To this point there were always some conflicting data in the files which will lead to false prediction or program failure. If you're having error messages linked to IndexError, be sure you used the output data from this module. 

# Output
The file will be split into two new VCF files, one for each allele. When the organism has polyploid entrys, you might run the preprocess again. The files will be named 'first.vcf' and 'second.vcf'. There is a high chance the names will be changed in the future. There will be an additional logfile, which lists every removed entry and the reason for its doom. Because of the format of the vcf-files position changes can occur while dissolving complex data lines. More to this topic in the section "Changes and filter mechanics"

# Changes and filter mechanics
There are two main steps while filtering the VCF-file: <br>
Dissolving complex lines, the resulting position changes and splitting of allele entrys for two new files is the first step. The second step is removing all conflicting data-lines.
## Dissolving and splitting
Entrys like:<br>
20 1234567 microsat1 GTC G,GTCT<br>
can be problematic. The first allele entry is a deletion of TC on the position 1234567 and the second allele entry is an insertion of T two bases further:<br>
20 1234567 microsat1 GTC G<br>
20 1234569 microsat1 C CT<br>
A common problem here are additional entrys between or on 1234567 and 1234569.
Additional mutations on 1234567 are not a problem with the second allele entry, but a different entry on 1234569 is one. Something like:<br>
20 1234569 microsat1 C CT<br>
and <br>
20 1234569 microsat1 C CG<br>
can happen. It should not, but it does.
The solution here: <br>
Allele entrys will be split into two files, with every 'normal' entry for further prediction.
## Removing conflicting data
Entrys like:<br>
20 1234567 microsat1 GTC G<br>
are removing the reference positions 1234568 and 1234569.
But there are sometimes entrys on this positions:<br>
20 1234567 microsat1 GTC G<br>
20 1234568 microsat1 T G<br>
The deletion and substitution of the same base on the same position is a problem. This can happen while merging vcf-files or maybe the filter are not effective enough.
Solution here: <br>
Take the first entry and remove all conflicting entrys after.
Additional information:<br>
Everything is listed in the logfile.<br>
Deletions can remove a lot of entrys, even if they will have a better quality.<br>
When the VCF-file is sorted after Chr,Pos,Qual the best entry is the first and will be taken.<br>