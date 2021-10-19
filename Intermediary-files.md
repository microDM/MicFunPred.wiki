**File with description**

MicFunPred creates several intermediate files which can be used by user in downstram analysis. This files will be further used to predict metagenomes.

**File**|**Description**
:-----:|:-----:
out.blast|BLAST results of alignment of mapping OTU/ASV sequence against cutomized 16S rRNA gene sequence database
tax\_abund.table|Abundance table consolidated at genus level. OTU/ASV ids are replaced with genus and all abundance values are consolidated.
predicted\_16S\_copy\_numbers.txt|Predicted 16S rRNA gene copy numbers for each genera
tax\_abund\_normalized.table|Abundance table normalized with respect to 16S rRNA gene copy numbers
predicted\_CAZymes.tsv.gz|Predicted CAZyme copy numbers for each genera
predicted\_COG.tsv.gz|Predicted COG copy numbers for each genera
predicted\_EC.tsv.gz|Predicted EC copy numbers for each genera
predicted\_KO.tsv.gz|Predicted KO copy numbers for each genera
predicted\_Pfam.tsv.gz|Predicted Pfam copy numbers for each genera
predicted\_TIGRFAM.tsv.gz|Predicted TIGRFAM copy numbers for each genera