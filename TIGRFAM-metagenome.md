**TIGRFAM metagenome**

This directory will contain predicted metagenome in terms of TIGRFAM.

**File**|**Description**
:-----:|:-----:
TIGRFAM\_metagenome.tsv.gz|Tab separated, TIGRFAM metagenome, each column represents samples while rows represents TIGRFAM
TIGRFAM\_metagenome\_with\_description.tsv.gz|TIGRFAM metagenome along with annotations, names and description


**TIGRFAM\_metagenome.tsv.gz**

```
zcat TIGRFAM_metagenome.tsv.gz | head

	sample1	sample2	sample3
TIGR00001	31.0	133.0	117.0
TIGR00002	30.0	133.0	117.0
TIGR00004	38.0	218.0	117.0
TIGR00005	125.0	652.0	405.0
TIGR00006	31.0	174.0	130.0
TIGR00008	30.0	133.0	117.0
TIGR00009	30.0	134.0	117.0
TIGR00010	59.0	310.0	203.0
TIGR00012	30.0	132.0	117.0
```

**TIGRFAM\_metagenome\_with\_description.tsv.gz**

```
zcat TIGRFAM_metagenome_with_description.tsv.gz | head

	sample1	sample2	sample3	name
TIGR00001	31.0	133.0	117.0	ribosomal protein L35
TIGR00002	30.0	133.0	117.0	ribosomal protein S16
TIGR00004	38.0	218.0	117.0	putative endoribonuclease L-PSP
TIGR00005	125.0	652.0	405.0	pseudouridine synthase, RluA family
TIGR00006	31.0	174.0	130.0	S-adenosyl-methyltransferase MraW
TIGR00008	30.0	133.0	117.0	translation initiation factor IF-1
TIGR00009	30.0	134.0	117.0	ribosomal protein L28
TIGR00010	59.0	310.0	203.0	hydrolase, TatD family
TIGR00012	30.0	132.0	117.0	ribosomal protein L29
```