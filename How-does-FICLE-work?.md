In aiming to comprehensively characterise the complexity of long-read data at a targeted gene level, FICLE
1. [flattens gene reference annotations](#flattens)
2. [classifies exons from long-read transcripts by splicing events](#classifies)
3. [documents the occurrence of splicing events](#documents)
4. [provides a concise yet comprehensive characterization of each target gene](#overview)

***

### <a name="flattens"></a>1. flattens gene reference annotations
FICLE parses through the reference transcript annotations at a gene level to create one collapsed reference annotation. The collapsed reference annotation reassigns the numbering of exon based on the coordinates of the start and end sites. 
<p align="center">
<img src="https://github.com/SziKayLeung/FICLE/assets/33493350/55e85532-5de9-46c1-955b-66758e693779" width="500" height="250">
</p>

### <a name="classifies"></a>2. classifies exons from long-read transcripts by splicing events
FICLE next assigns a classification to each exon for each associated transcript, by comparing its start and end site coordinates to each exon in the collapsed reference annotation.
<p align="center">
<img src="https://github.com/SziKayLeung/FICLE/assets/33493350/e71cc9b6-ce1c-4d93-acd1-c1c0092ed76f" width="600" height="600">
</p>

The classifications are of the following:
| Type                  | Description                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| Match                 | Identical (or within a 10bp wobble) start and end coordinates to a known reference exon                 |
| Truncated A5'         | Identical end site, but a smaller (>10bp) start site to the known reference exon                        |
| Extended A5'          | Identical end site, but a greater (> 10bp, < 100bp) start site to the known reference exon              |
| Truncated A3'         | Identical start site, but a smaller (>10bp) end site to the known reference exon                        |
| Extended A3'          | Identical start site, but a greater (> 10bp, < 100bp) end site to the known reference exon              |
| Intron Retention      | One of the sites are identical, but the other is greater (> 100bp) than that matched to the known reference exon |
| Exon skipping         | The reference exon(s) is not detected in the transcript of interest                                     |
| IRMatch               | Identical start and end sites across two known reference exons                                         |
| Alternative Promoter  | The first exon detected for the transcript of interest is not recorded as the first exon in any of the reference transcripts |
| Alternative Terminator | The last exon detected for the transcript of interest is not recorded as the last exon in any of the reference transcripts |
| Novel Exon            | The exon of interest does not match any of the reference exons                                         |


### <a name="documents"></a>3. documents the occurrence of splicing events
FICLE documents the following: 
* transcripts with A5', A3', ES and IR and the exon(s) with this event 
* transcripts with novel exons, which are classified as `Beyond_First`, `Internal`, `Beyond_Last` 
* coordinates of all novel exons 

### <a name="overview"></a>4. provides a concise yet comprehensive characterization of each target gene
FICLE generates a `Final_Transcript_Classifications.csv` that records all the transcripts and the associated number of splicing events, and  `generaltab.csv` that records the presence/absence/first/last for each exon in each transcript. These files are used for downstream interpretation.
