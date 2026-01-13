## Summary
<b> VirusSeeker 2.0 </b> is an updated version of the original [2017 VirusSeeker](https://github.com/guoyanzhao/VirusSeeker-Virome) pipeline that is designed for both virus discovery and virome composition analysis. The pipeline is written in Perl and implemented for high performance computing clusters using SLURM Workload Manager. The README will provide the user with instructions for installation of the proper tools and databases for running VirusSeeker 2.0.

<p align="center">
  <img src="https://github.com/BDRD-Genomics/VirusSeeker2.0/raw/main/VirusSeeker_2APR2025.drawio.png" alt=VS2.0 image"/>
</p>

 
## VirusSeeker 2.0 Updates

VirusSeeker 2.0 provides a number of updates relative to VirusSeeker 1.0. Most significantly, many steps have been updated to utilize modern software. This includes assembly tools that can provide more sophisticated assembly algorithms, and BLAST steps utilizing tools that increase alignments speeds. VirusSeeker 2.0 has also been updated to allow users to utilize short reads, long reads, or both (hybrid), while VirusSeeker 1.0 only accommodated short read datasets. Finally, VirusSeeker 2.0 also provides additional supplemental outputs, providing more accurate counts for taxonomic classifications. A full overview of updates can be seen in the image below.

<p align="center">
  <img src="https://github.com/BDRD-Genomics/VirusSeeker2.0/raw/main/VS_comparison.png" alt=VS_compare image"/>
</p>