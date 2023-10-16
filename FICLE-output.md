As a result of [running FICLE](https://github.com/SziKayLeung/FICLE/wiki/Running-FICLE), the tool will create a series of output files in the specified directory (--output_dir or -o flag in the FICLE script) with two main output folders:

### General
* `flattened_gencode`: file documenting the start and end coordinates of the newly annotated known exon (referred to output as gencodeExon) after flattening gencode exons across multiple transcripts  
   * transcript_id = known transcript ID associated with gene
   * exon_number = original exon number of the transcript_id 
   * updated_exon_number = newly annotated exon number after "flattening"
   * altPromoters = <True/False> for alternative promoter (first exon)
   * altTerminators = <True/False> for alternative terminator (last exon)

```
[sl693@mrc-comp053 Stats]$ head Trem2_flattened_gencode.csv
seqname,start,end,exon_number,transcript_id,start_end,updated_exon_number,altPromoters,altTerminators
chr17,48346401,48346595,1,ENSMUST00000024791.14,4834640148346595,1,False,False
chr17,48346440,48348807,1,ENSMUST00000132340.1,4834644048348807,2,False,False
chr17,48346488,48346595,1,ENSMUST00000113237.3,4834648848346595,1,False,False
chr17,48346489,48346595,1,ENSMUST00000148545.1,4834648948346595,1,False,False
chr17,48348457,48348807,2,ENSMUST00000024791.14,4834845748348807,2,False,False
chr17,48350491,48350558,3,ENSMUST00000148545.1,4835049148350558,3,False,True
chr17,48351101,48351191,3,ENSMUST00000024791.14,4835110148351191,4,False,False
chr17,48351691,48351930,4,ENSMUST00000113237.3,4835169148351930,5,False,False
chr17,48351746,48351930,4,ENSMUST00000024791.14,4835174648351930,5,False,False

```




#
### A5A3 
* `A5A3_events_counts`: total number of A5A3 classified events across associated transcripts 
* `A5A3_transcript_counts`: total number of A5A3 events per associated transcript (all A5A3 classifications)
* `A5A3_transcript_level`: detailed information documenting the type of A5A3 event and the associated flattened gencode-exon for each transcript 
<details open>
<summary>Example of output</summary>

```
[sl693@mrc-comp053 Stats]$ head *A5A3*
==> Trem2_A5A3_events_counts.csv <==
category,numTranscripts
ExtendedA3,11
ExtendedA5,73
TruncatedA3,31
TruncatedA5,32
TruncatedBothA3A5,5

==> Trem2_A5A3_transcript_counts.csv <==
transcriptID,numEvents
PB.20818.1036,2
PB.20818.1074,1
PB.20818.1077,1
PB.20818.109,2
PB.20818.1096,2
PB.20818.112,3
PB.20818.1204,2
PB.20818.129,2
PB.20818.1291,2

==> Trem2_A5A3_transcript_level.csv <==
transcriptID,category,gencodeExon
PB.20818.31,ExtendedA5,Gencode_4
PB.20818.53,TruncatedA3,Gencode_2
PB.20818.53,ExtendedA5,Gencode_1
PB.20818.57,ExtendedA5,Gencode_1
PB.20818.58,ExtendedA5,Gencode_1
PB.20818.62,ExtendedA5,Gencode_1
PB.20818.67,TruncatedA3,Gencode_6
PB.20818.70,TruncatedA3,Gencode_2
PB.20818.70,ExtendedA5,Gencode_1
```
</details>

#
### ES - Exon skipping
* `ES_events_counts`: total number of ES events across associated transcripts 
* `ES_exon_counts`: total number of transcripts with that exon skipped
* `ES_transcript_level`: detailed information documenting the associated flattened gencode-exon skipped for each transcript 
<details open>
<summary>Example of output</summary>

```
[sl693@mrc-comp053 Stats]$ head *ES*
==> Trem2_ES_events_counts.csv <==
transcriptID,numEvents
PB.20818.16,1
PB.20818.32,1
PB.20818.53,3
PB.20818.57,1
PB.20818.58,1
PB.20818.62,1
PB.20818.70,2
PB.20818.80,1
PB.20818.88,4

==> Trem2_ES_exon_counts.csv <==
gencodeExon,numTranscripts
Gencode_1,0
Gencode_2,6
Gencode_3,88
Gencode_4,18
Gencode_5,12
Gencode_6,5

==> Trem2_ES_transcript_level.csv <==
transcriptID,ES
PB.20818.16,Gencode_3
PB.20818.32,Gencode_3
PB.20818.53,Gencode_3
PB.20818.53,Gencode_4
PB.20818.53,Gencode_5
PB.20818.57,Gencode_3
PB.20818.58,Gencode_3
PB.20818.62,Gencode_3
PB.20818.70,Gencode_3

```
</details>


#
### IR - Intron retention
* `IR_events_counts`: total number of IR classified events across associated transcripts 
* `IR_numExonOverlap`: number of exons overlapped by IR events per transcript (note there may be more than one IR event)
* `IR_transcript_level`: detailed information documenting the associated flattened gencode-exon with IR events for each transcript 
<details open>
<summary>Example of output</summary>

```
[sl693@mrc-comp053 Stats]$ head *IR*
==> Trem2_IR_events_counts.csv <==
transcriptID,numEvents
PB.20818.141,1
PB.20818.645,1
PB.20818.1077,1
PB.20818.2153,1
PB.20818.5309,1

==> Trem2_IR_numExonOverlap.csv <==
transcriptID,numExonsOverlaps
PB.20818.141,2
PB.20818.645,2
PB.20818.1077,2
PB.20818.2153,2
PB.20818.5309,2

==> Trem2_IR_transcript_level.csv <==
transcriptID,category,gencodeExon
PB.20818.141,IRMatch,Gencode_5
PB.20818.141,IRMatch,Gencode_6
PB.20818.645,IRMatch,Gencode_5
PB.20818.645,IRMatch,Gencode_6
PB.20818.1077,IRMatch,Gencode_5
PB.20818.1077,IRMatch,Gencode_6
PB.20818.2153,IRMatch,Gencode_5
PB.20818.2153,IRMatch,Gencode_6
PB.20818.5309,IRMatch,Gencode_5
```
</details>

