# **Genome Analysis lab**
**Spring Semester 2019**\
**Ismini-Christina Stamatelou**



Paper I: RNA-seq and Tn-seq reveal fitness
determinants of vancomycin-resistant
Enterococcus faecium during growth in
human serum.

https://www.ncbi.nlm.nih.gov/pubmed/29162049

# About the bacterium:
Enterococcus faecium is a commensal of the gastrointestinal tract of humans which can cause bloodstream infections in hospitalized patients and it has acquired resistance to many antibiotics. However, it's growth and survival mechanisms have not been characterized yet.

**Aim of the study:**\
The aim of this study was to identify which genes contribute to the growth of Enterococcus faecium in human serum.
For this purpose, the transcriptome of E.faecium E745 during growth in human serum was compared to the transcriptome during growth in Brain Heart Infusion(BHI) which is a nutrient-rich growth medium for growing microorganisms.

In the paper, the researchers followed two approaches:
* Transcriptome profiling (RNA-seq)
* Transposon mutant library sequencing approach (Tn-seq)

In my analysis, I followed the first approach.

# Project Plan and Workflow
**Steps of my analysis:**
* DNA Assembly with CANU
* Evaluation of the assembled genome using QUAST
* Alignment with Illumina reads using BWA
* Correction of the assembly using PILON
* Evaluation of the corrected genome using QUAST
* Annotation using PROKKA
* Trimming RNA reads using TRIMMOMATIC
* Evaluation before and after trimming using FASTQC
* Map BH and Serum reads against the genome using BWA
* Count the number of reads that map against each gene using HTSEQ
* Differential Expression using DESeq2

All these steps are explained with more details in the "Materials and Methods" page.

**Final diagram of my project plan**

The squares represent the method and the tool used for each step. The plain text is the input and output files. In grey, are the types of the files. Again, more details about the input and the output files can be found in the "Materials and Methods" page.

![project_plan](https://user-images.githubusercontent.com/22873995/58710488-b6793d80-83bc-11e9-987d-884292041704.png)

**Important Dates**
* **4/4:** DNA Assembly(Canu)
* **11/4:** RNA Trimming(Trimmomatic)
* **12/4:** Assembly Evaluation(Quast), Prokka annotation (wrong step)
* **7/5:** Alignment with Illumina reads(BWA), correction with Pilon, Proka annotation
* **13/5:** Mapping(BWA)
* **17/5:** Reads counting(Hteseq)
* **23/5:** Differential Expression, Synteny
* **24/5:** Differential Expression, Synteny, Trim Evaluation(Fastqc)

**Software running times**
* **Trimmomatic:** ~ 50 min per file (1 core)
* **Canu:** ~ 4,5 h (1 core)
* **Quast:** < 15 min (1 core)
* **Prokka:** < 5 min (1 core)
* **BWA:** ~ 30 min (1 core)
* **Htseq:** ~ 2-7 h (1 core)
* **FastQC:** ~ 15 min