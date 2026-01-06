# VirusSeeker2.0 FAQ

## Setup

### What type of systems can VirusSeeker2.0 run on?
VirusSeeker2.0 has been installed and tested on Linux systems only

### What software must be installed prior to installation?
To run VirusSeeker2.0 , you will need SLURM and mamba pre-installed on your system. Additionally, MEGAN is needed to visualize the .daa outputs.

## Data Types

### What input formats does VirusSeeker2.0 support?
VirusSeeker2.0 allows users to input short reads, long reads, and hybrid datasets (short and long reads) in FASTQ format

### Where can I find test data?
Test data were selected to exemplify use of both pipelines for two use cases as follows:
-	Case 1, detection of a recently discovered virus from a complex environmental sample: SRA SRR10179613, BioProject ID PRJNA561193, sequence reads generated from RNA extracted from a body swab collected from Eonycteris spelaea (bat 7633EDB/40, collected April 2016) using a NextSeq 500.
-	Case 2, characterization of a hard-to-assemble viral genome using both long and short reads: BioProject ID PRJNA587334, hybrid assembly of mpox virus, both MinION and MiSeq read sets from SRA generated from a patient isolate.

## Analysis

### What outputs are provided?
The primary outputs include assembled contigs and meganized .daa files for taxonomic classification

### What sorts of data has VirusSeeker2.0 been used for?
VirusSeeker2.0 is useful for varying complexities, ranging from pure viral or bacterial isolates through clinical samples such as nasal swab or serum, as well as complex environmental samples such as homogenized insect. Below are several published examples which utilized VirusSeeker2.0 as part of the analysis pipeline.
-	Pure Isolates:  https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2024.1401259/full
-	Clinical swabs: https://pmc.ncbi.nlm.nih.gov/articles/PMC11559571/
-	Environmental specimens: https://www.sciencedirect.com/science/article/pii/S0042682224000138

## Misc.

### Who can I contact for assistance?
For technical support, please contact BDRD Reachback Support at usn.detrick.nmrc.mbx.genomics-reach-back@health.mil

