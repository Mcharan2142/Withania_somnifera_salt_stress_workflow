# Salt-stress differential expression and miRNA-homology screening in Withania somnifera

A Galaxy-based, two-branch RNA-seq workflow that finds salt-responsive transcripts in Ashwagandha (Withania somnifera) and flags those with sequence homology to known plant miRNAs, as candidates for experimental validation.

# Background and question

W. somnifera is a medicinal plant with no widely used chromosome-level annotated genome, so most transcriptome work relies on de novo assemblies. Salinity is a major abiotic stress, but miRNA-target relationships in the salt response of this species are poorly characterised.

Question: which transcripts change expression under salt stress and also show sequence similarity to known plant miRNAs?

# Objectives:

Identify differentially expressed transcripts, salt vs control.
Screen for plant miRNA homology against the reference transcriptome.
Shortlist candidates for validation, for example by qRT-PCR.

# Data
Item	Detail
RNA-seq reads	NCBI SRA, SRR10985100 to SRR10985105 (paired-end); control WC1 to WC3, salt WS1 to WS3
Reference candidates	Two assemblies evaluated: GSE3138825 and GSE144470; GSE3138825 selected
miRNA sequences	miRBase mature.fa, filtered to plant species

Raw data is not stored in this repo; download from the accessions above.

# Workflow

All steps ran on a public Galaxy server using tool wrappers, with no command-line processing outside Galaxy.

Two-branch Galaxy workflow

Branch A: differential expression
Step	Tool	Notes
Quality control	FastQC	per-base quality, adapter content, overrepresented sequences
Trimming	Trim Galore	adapters and overrepresented sequences
QC summary	MultiQC	confirms trimming across all 12 FASTQ files
Reference selection	Fasta-Stats, BUSCO	median length, sequence count, N50, BUSCO completeness
Quantification	Salmon	index built from the selected reference; TPM, NumReads, effective length
Transcript-to-gene map	Cut, Compute, Remove beginning	two-column lookup table
Summarisation	tximport	one count table across six samples
Count matrix	Cut, Replace Text	headers set to WC1-3 and WS1-3; values rounded to integers
Differential expression	DESeq2	control vs salt

Branch B: miRNA homology
Step	Tool	Settings
Plant miRNA extraction	FASTA-to-tabular, Filter and Sort	plant species only, converted back to FASTA
BLAST database	makeblastdb	built from the reference transcriptome; sequence identifiers parsed, hash values enabled
Homology search	blastn	E-value 100, word size 7 (permissive, to catch short miRNA matches)
Hit filtering	Filter	percent identity 90 or higher and E-value below 0.01

# Cross-referencing
Join the filtered BLAST hits to the DESeq2 table on transcript ID.
Keep adjusted p-value below 0.05.
Reduce to unique transcript IDs.

# Results
# Read quality and quantification

Salmon quantified all 43,709 reference transcripts in each sample. Depth ranged from about 4.1 to 6.6 million estimated reads per sample (roughly 1.6-fold). Many transcripts had zero counts, as expected for an unannotated de novo assembly.

# Differential expression
PCA separates control from salt samples, with the salt effect appearing along PC2. The sample-distance heatmap did not separate the conditions as clearly.
The p-value histogram peaks near zero, which indicates real signal.
The strongest statistical support came from highly expressed transcripts with moderate fold changes. Several very large fold changes are low-count transcripts and are treated as imprecise.

# PCA and sample distance Model diagnostics Volcano plot

Candidate transcripts
Transcript	Direction	log2FC	padj	Mean count	Matching miRNA
g12784.t1	Down	-1.38	3.45e-6	129.2	tae-miR1134-3p
g14531.t1	Down	-0.71	2.69e-5	427.7	mtr-miR2673a-5p, mtr-miR2673b-5p
g30352.t1	Up	7.71	8.13e-7	22.3	mtr-miR2673a-5p, mtr-miR2673b-5p
g30352.t2	Down	-7.65	2.41e-6	15.5	mtr-miR2673a-5p, mtr-miR2673b-5p
g30918.t1	Up	0.68	0.0145	4845.8	ath-miR5021-5p
g549.t1	Up	1.87	1.14e-4	379.8	gma-miR319c-5p
g9180.t1	Down	-8.05	3.89e-5	20.5	pab-miR166c-5p, pab-miR166d-3p, ptc-miR166c-5p

The same table is in results/tables/candidate_transcripts.csv.

Candidate log2 fold changes

# Interpretation
g9180.t1 and g549.t1 have the clearest biological context. In other species, miR166 and miR319 target HD-ZIP III and TCP transcription factors, families linked to stress responses.
g30918.t1 has very high expression with a small, well-supported shift.
g30352.t1 and g30352.t2 are two isoforms of one locus with opposite, large changes at low abundance. This could be isoform-specific regulation or quantification instability, so it needs direct validation.
The miR2673 family matched three candidates, the most connected in the dataset.

# Limitations
Sequence similarity does not show a functional target site, miRNA expression in the sampled tissue, or transcript cleavage.
Three replicates per condition, from public datasets that may differ in tissue, stress dose and sequencing batch.
Transcript-level analysis. The assembly has no gene annotation, so each transcript was mapped to itself and no isoform aggregation occurred. Isoforms of one locus can therefore appear as independent findings (g30352).
Many zero-count transcripts; large fold changes on low counts are imprecise, and no fold-change shrinkage was applied.
Identical row order across the separately extracted sample files was assumed and should be confirmed.

# Future work
Cluster the assembly into gene groups and repeat the summarisation at gene level to test whether the candidates hold.
Assess targets with target-prediction software, degradome or small-RNA data, and qRT-PCR in control and salt-treated plants.
Test whether the salt-responsive miRNA-target predictions transfer across species.
Rebuild the Galaxy workflow as a Nextflow pipeline so it can be rerun outside Galaxy (in progress).

# Repository layout
README.md
docs/                  full written report
galaxy/                exported workflow (.ga) and history notes
results/
  figures/             all figures from the report
  tables/              candidate_transcripts.csv

# Reproduce
Download the six runs (SRR10985100 to SRR10985105) from NCBI SRA.
Import galaxy/*.ga into a Galaxy server and run both branches on the reads, the selected reference and miRBase mature.fa.
Tool versions: [add from your Galaxy history].

# Author
Sai Sree Charan Manthrirao | LinkedIn

Built during a bioinformatics internship at Aygenics Solutions, using publicly available data.
