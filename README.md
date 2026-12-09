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
File or folder	                                Contents
BIOM 5350 Final Project Notebook                Project code Notebook
results/	                                      Figures, statistical results, sample information, and software versions
Final Project.docx                              Written report in Word
5350 final project AI prompt history	          AI-use documentation, and supporting notes
Project Plan and AI Use                         My plan using AI



To run the notebook in CoCalc or Jupyter, open analysis.ipynb, select an R kernel, and run every code cell from top to bottom.




Report figure and other outputs

The report’s display item of merit is Figure 1, saved as:
- results/Figure1.png
- results/Figure1.pdf
Panel A shows within-gene z-scores of log2(size-factor-normalized count + 1) across stages. Panel B shows replicate-adjusted log2 fold changes for day 50 versus NPC, with approximate 95% Wald confidence intervals. This is the same figure presented in the report.

Other outputs include:
Output	Description
results/PCA_QC.png	                                 PCA of the 15 samples
results/target_gene_timecourses.png	                 Expression trajectories for individual replicates
results/DE_d50_vs_NPC_target_genes.csv	             Primary comparison for the eight selected genes
results/temporal_comparisons_target_genes.csv	       Exploratory comparisons between stages
results/sensitivity_without_CN5_d100.csv	           Sensitivity analysis results
results/session_info.txt	                           R and package versions

