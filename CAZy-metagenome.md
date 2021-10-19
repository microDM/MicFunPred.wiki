**CAZy metagenome**

This directory will contain predicted metagenome in terms of CAZYmes.

**File**|**Description**
:-----:|:-----:
CAZymes\_metagenome.tsv.gz|Tab separated, CAZymes metagenome, each column represents samples while rows represents CAZymes
CAZymes\_metagenome\_with\_description.tsv.gz|CAZymes metagenome along with annotations, names and description

**CAZymes\_metagenome.tsv.gz**

```
zcat CAZymes_metagenome.tsv.gz | head

	sample1	sample2	sample3
CBM50	23.0	1.0	83.0
CE11	0.0	1.0	83.0
CE4	11.0	1.0	0.0
GH13	23.0	0.0	0.0
GH18	11.0	0.0	83.0
GH2	48.0	87.0	0.0
GH23	45.0	279.0	83.0
GH25	11.0	0.0	166.0
GH3	34.0	0.0	0.0
```
