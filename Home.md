## **Data_Processing**
These programs are designed to format merged files (the process is described in [Magdoll/cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step#chain)) into suitable for data analysis based on the results of classification files output by [SQANTI3](https://github.com/ConesaLab/SQANTI3) and the chaining of multiple sample results using [TALON](https://github.com/mortazavilab/TALON).

Add information about how many samples the transcript is expressed in to the analysis sample.

``
python DataProcessing_1.py
``

Add read count
(Need to prepare the IsoSeq3 output abundance file in ./abundance.)

``
python DataProcessing_2.py
``


Group together isoforms that are considered identical when detected under different conditions from SQANTI3 using TALON.

``
python DataProcessing_3.py
``

Filter to retain only the isoforms expressed in multiple samples

``
python DataProcessing_4.py
``


## **Conversion_TPM_to_Percentage**
Create a TPM table from the [samplename].talon.classification_filtered_F.tsv file created in DATA_Processing. It is necessary to list the names of the samples that you want to include in the files.txt.

``
python TPM_table.py
``

Further, calculate the proportion of expression of a certain isoform in each sample relative to the overall gene expression.

``
python Isoform_Proportion.py
``


## **Alternative_Splicing_Investigation**
Save pairs of compared isoforms in combination.txt file separated by tabs. Save information about their exons in exon_position.txt file in the specified format. Use these two files to count the structural differences between the pairs of isoforms (Count_result.txt), and output the genome position file associated with those differences.
``
python AS_Investigation.py
``





## **CpG_annotation**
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