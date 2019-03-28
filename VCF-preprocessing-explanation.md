# Warning and additional information
This module is not a quality control mechanism, but necessary to remove conflicting data. Currently, entries are ranked by position to keep upstream variant and to drop downstream variants if their position overlap with any upstream variants. In theory, large InDels could cause the omission of following SNVs. Read the section "Changes and filter mechanics" for detailed information.

# Purpose
The purpose of the "VCF preprocessing" module is to correct and simplify the VCF input file. Conflicting data in the input VCF file could lead to false prediction or program failure.

# Output
The file will be split into two new VCF files, one for each allele. When the organism has polyploid entrys, you might run the preprocessing module several times. The files will be named 'first.vcf' and 'second.vcf'. An additional logfile is generated, which lists every discarded entry and the reason for the removal. Position changes can occur while dissolving complex data lines due to conventions of the VCF format. Please see "Changes and filter mechanics" for details.

# Changes and filter mechanics
There are two main steps while filtering the VCF file: <br>
Dissolving complex lines, the resulting position changes and splitting of allele entries into two new files is the first step. The second step is removing all conflicting lines.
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