Material and Methods

Step 1:
**DNA Assembly with CANU**
All the subreads from PacBio were assembled using CANU in order to form the complete genome. By default, Canu will correct the reads, then trim the reads, then assemble the reads to unitigs. Canu needs to know the approximate genome size (so it can determine coverage in the input reads) and the technology used to generate the reads.

The script command looks like this:

`canu -p Enterococci -d <Output_folder> genomeSize=2.8m -pacbio-raw <path_to_subreads>/*.subreads.fastq.gz `