# **Data_Processing**


# **Conversion_TPM_to_Percentage**



# **Alternative_Splicing_Investigation**





# **CpG_annotation**
These programs are designed to search for methylation sites that are annotated in the genes of interest and aggregate that information. Methylation rates are assumed to be obtained using Illumina's array-based method, and in this case, it is assumed that information on methylated sites is obtained from the annotation file of EPIC BeadChip.

First, you need to check the version of GencodeBasic in the Illumina annotation file and obtain gene ID (ENSG) corresponding to the transcript (ENST). Please obtain the corresponding version of the gtf file from the GENCODE website and run the following command to create the corresponding file (gene_transcript.txt).

``
python gtf_to_genelist.py [gtf file name]
``

Once you have prepared a table of correspondence between genes and transcripts IDs and an Illumina-provided CSV format annotation file, please also prepare a list of genes you are interested in (isoform_candidate.txt) and a list of methylated sites you want to associate with them (candidate_probes.txt).

If you run the following code, you will obtain the aggregation results.

``
python　Make_annotation.py [Illumina's_annotation_file.csv]
``

``
python Count_CpG.py
``