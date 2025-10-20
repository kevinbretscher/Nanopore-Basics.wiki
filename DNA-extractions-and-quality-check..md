# Introduction

Nanopore flowcells can be sensitive to contamination. Additionally as theoretically there is not limit to the length of the read, ideally we extract High molecular weight DNA that is not fragmented. Therefore try to stay away from kits that use mechanical lysis such as bead-beating unless no other choice.

# DNA EXTRACTION

## Recommended kits and protocols

For bacteria it is recommended to follow the nanopore Bacteria gDNA protocol. Which is a modified protocol of the NEB spin kit, but replacing the lysis buffer with CTAB

https://nanoporetech.com/document/extraction-method-group/nanopore-only-microbial-isolate-sequencing-solution-no-miss-associated 

However, I found this protocol to be problematic when working with Actinomycetes or (marine) bacteria with a lot of biofilm. 

Some recommended changed in case of hard to lyse bacteria:



## Other kits/protocols that worked:

* https://www.promega.es/en/products/nucleic-acid-extraction/genomic-dna/wizard-genomic-dna-purification-kit/?catNum=A1120 Works very well with hard to lyse bacteria. It seems however that with this kit the amount DNA is greatly inflated/inacturate on the nanodrop. Heating and lysing time can be safely increased if necessary. 

## Other extraction tips

dbdrbdt

# Quality check

## Contaminants

See also: https://nanoporetech.com/document/input-dna-rna-qc 

* The purity of DNA can be assessed by using a NanoDrop for samples with concentrations >20 ng/µl.

* The DNA sample has a 260/280 ratio of ~1.8 and a 260/230 ratio of 2.0–2.2. Note: In NEB buffer or TE buffer the 260/230 ration can be higher, sometimes up to 2.8

* A 260/280 ratio higher than 1.8 indicates the presence of RNA.

* A 260/280 ratio lower than 1.8 can indicate the presence of protein, salts or phenol.

* A 260/230 ratio significantly lower than 2.0–2.2 indicates the presence of contaminants, and the DNA may need additional purification.

## Concentration

For the rapid barcoding kit 20ng/ul gDNA per sample is neccesary. Measure on a Qubit, Quantifluor, Quantus or alike as nanodrop seems to be inaccurate for HMW. 

It is very important that enough DNA is added to the flow cell, if not the output with be lower quality and less.

## Integrity

As most of you do not have access to a DNA fragment analyzer, an alternative is to load 2 ul sample in a 0.8% agerose gel. No smearing should be seen as this indicates degradation. Furthermore, this way you can also get an idea of the concentration and possible RNA contamination. 


![a storyblok](https://github.com/user-attachments/assets/33a20ad2-a188-4ebc-9935-826ebb741388)


