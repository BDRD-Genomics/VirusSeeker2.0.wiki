# What are the differences between VirusSeeker 1.0 and VirusSeeker 2.0?

VirusSeeker 2.0 provides a number of updates relative to VirusSeeker 1.0. Most significantly, many steps have been updated to utilize modern software. This includes assembly tools that can provide more sophisticated assembly algorithms, and BLAST steps utilizing tools that increase alignments speeds. VirusSeeker 2.0 has also been updated to allow users to utilize short reads, long reads, or both (hybrid), while VirusSeeker 1.0 only accommodated short read datasets. Finally, VirusSeeker 2.0 generates additional supplemental outputs, providing more accurate counts for taxonomic classifications. A full overview of updates can be seen in the image below.

<p align="center">
  <img src="https://github.com/BDRD-Genomics/VirusSeeker2.0/raw/main/VS_comparison.png" alt=VS_compare image"/>
</p>

# Setup

### What type of systems can VirusSeeker2.0 run on?
VirusSeeker2.0 has been installed and tested on Linux systems only

### What software must be installed prior to installation?
To run VirusSeeker2.0 , you will need SLURM and mamba pre-installed on your system.

# Data Types

### What input formats does VirusSeeker2.0 support?
VirusSeeker2.0 allows users to input short reads, long reads, and hybrid datasets (short and long reads) in FASTQ format

### Where can I find test data?
Test data were selected to exemplify use of both pipelines for two use cases as follows:
-	Case 1, detection of a recently discovered virus from a complex environmental sample: SRA SRR10179613, BioProject ID PRJNA561193, sequence reads generated from RNA extracted from a body swab collected from Eonycteris spelaea (bat 7633EDB/40, collected April 2016) using a NextSeq 500.
-	Case 2, characterization of a hard-to-assemble viral genome using both long and short reads: BioProject ID PRJNA587334, hybrid assembly of mpox virus, both MinION and MiSeq read sets from SRA generated from a patient isolate.

# Analysis

### What outputs are provided?
- VirusSeeker general outputs are in the [job name].AssignmentReport and [job name].AssignmentSummary files
	- The report file contains general processing statistics, counts of sequences across all taxonomic categories, and the viral sequences (along with specific viral classification) in FASTA format
	- The summary file contains all of the above except for the FASTA format sequences
	- It should be noted that non-viral count (Bacteria, Fungi, etc.) should not be considered as representative of raw sample contents, as these counts are only taken after the viral db filtering steps
- The Supplemental Outputs folder contains more accurate counts for reads and contigs
	- VirusSeeker originally counted reads (stitched or unstitched) and contigs as "1" sequence
	- The Supplemental Counts take into account stitching (counting stitched reads as 2) and assembly (counting the reads that were used to assemble the contigs)

### What sorts of data has VirusSeeker2.0 been used for?
VirusSeeker2.0 is useful for varying complexities, ranging from pure viral or bacterial isolates through clinical samples such as nasal swab or serum, as well as complex environmental samples such as homogenized insect. Below is one published example where VirusSeeker2.0 was used as part of the analysis pipeline.
-	Environmental specimens: https://www.sciencedirect.com/science/article/pii/S0042682224000138

# Contact Us

### Who can I contact for assistance?
For technical support, please contact BDRD Reachback Support at usn.detrick.nmrc.mbx.genomics-reach-back@health.mil

