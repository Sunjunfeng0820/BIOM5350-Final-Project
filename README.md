# BIOM5350-Final-Project
Final Project


Project overview

This project examines how the expression of spectrin–actin-related genes changes as human neural progenitor cells (NPCs) differentiate into neurons. The main comparison is day 50 neurons versus NPCs. Additional time points help identify when the changes occur.

The selected genes are SPTBN1, SPTAN1, ACTB, ACTG1, ANK2, ANK3, ADD1, and ADD2.



Data source

The data are from NCBI GEO accession GSE196073, associated with the following publication:

Ciceri G, Baggiolini A, Cho HS, et al. An epigenetic barrier sets the timing of human neuronal maturation. Nature. 2024;626:881–890. DOI: 10.1038/s41586-023-06984-8.

The analysis uses the author-deposited gene count archive. It includes NPCs and neurons at days 25, 50, 75, and 100, with three experimental replicate series per stage, giving 15 samples in total. All samples come from the WA09/H9 cell line. The three ESC samples are excluded.

The code downloads the count files automatically. FASTQ files and read alignment are not required.

CoCalc submission folders



Repository organization
File or folder	Contents
analysis.R	    Complete R workflow, from data download to figure generation
analysis.ipynb	Notebook version with explanations before the major code blocks
data/	Data      information and downloaded count files
results/	      Figures, statistical results, sample information, and software versions
report/	        Written report in Word and PDF formats
docs/	          Analysis plan, AI-use documentation, and supporting notes
