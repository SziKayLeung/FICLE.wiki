
### Introduction
FICLE is designed to handle the complexity of long-read transcriptome data, particularly generated from targeted sequencing experiments. It aims to provide a comprehensive overview of the transcripts by accurately assessing the occurrence of alternative splicing events (ES, IR, A5', A3'), and the evaluation of other regulatory mechanisms (alternative transcription initiation and termination) and the presence of novel exons. 


### Recommended workflow before FICLE
* Sample Pooling: pooling in all the long-read samples to generate one merged single transcriptome
* Long read data processing: process raw reads using _Iso-Seq3 suite_ for PacBio data and _Porechop_/_Pychopper_ for ONT data
* Alignment: align to reference genome annotations using _Minimap2_ 
* Isoform Collapse: collapse redundant transcripts with _Iso-Seq3 collapse_ (_cDNA Cupcake_)
* Quality control and filtering: perform _SQANTI3 QC_ and _SQANTI3 filtering_
* Protein predictions: predict open reading frames (ORFs) using CPAT   

For more information, please visit our [long-read data processing GitHub](https://github.com/SziKayLeung/LOGen/wiki).


