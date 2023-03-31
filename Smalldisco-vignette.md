We demonstrate the usage of smalldisco using publicly available sRNA data for _D. melanogaster_ ovaries (SRA accession SRR23316511).

## Quick installation test:

To quickly test that `smalldisco` is installed properly, you can execute the test bash script in the `example` folder of the smalldisco repository, which will perform the siRNA discovery and tailing on a small subset of the _D. mel_ data. Skip to the next section (Vignette dependencies) for a detailed walk-through of an example analysis.

```
cd example/
bash disco_test.sh
```

## Vignette dependencies:

In addition to the main installation of `smalldiso`, the following programs are required to obtain and subsample the raw reads, trim adaptors, and map the reads to a reference genome:

* [SRA-Toolkit](https://hpc.nih.gov/apps/sratoolkit.html) (only needed to install the example data)
* [cutadapt](https://cutadapt.readthedocs.io/en/stable/)
* [hisat2](http://daehwankimlab.github.io/hisat2/)


## Read QC and alignment:

Smalldisco takes alignment files in BAM format as input. Therefore, the user will first have to align their sRNA-Seq reads to a refrence genome. Here we will map sRNA-Seq reads from _Drosophila melanogaster_ ovaries to the [_D. melanogaster_ RefSeq assembly](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/215/GCF_000001215.4_Release_6_plus_ISO1_MT/). We first obtain the fastq data from the SRA using the [SRA toolkit](https://github.com/ncbi/sra-tools).

Fetch and extract the read fastq file (skip if using your own reads):
```
prefetch SRR23316511

fastq-dump --skip-technical --readids --read-filter pass --dumpbase --split-3 --clip SRR23316511
```

Prior to mapping, however, we should QC the reads and perform any needed adapter trimming. Illumina Small RNA 3\` adapter sequences can be trimmed using `cutadapt` like so:

```
cutadapt -a TGGAATTCTCGGGTGCCAAGG -o SRR23316511_cutadapt.fastq -m 10 SRR23316511_pass.fastq 
```

Once we obtain the adapter trimmed reads, we are now ready to map the sRNA reads to the genome. We will use `hisat2` for alignment, which first requires generating an index of the RefSeq _D. melanogaster_ assembly. We will use the genome annotation file (GTF format) to extract exon coordinates and splice junctions, then use the genome FASTA file to build the index.

Extract exon coordinates and splice sites:
```
extract_exons.py GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.gtf > exons.txt

extract_splice_sites.py GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.gtf > ss.txt
```

Build the genome index:
```
hisat2-build --exon exons.txt --ss ss.txt GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.fna Dmel_REfSeq_tran
```

Now we are ready to map the sRNA reads to the genome:

```
hisat2 -U SRR23316511_cutadapt.fastq -x Dmel_REfSeq_tran --rna-strandness R | samtools sort -@ 8 -o SRR23316511_m10.bam

```


## Running `smalldisco` for siRNA discovery and/or tailing:

Now we are ready to run `smalldisco` on the alignment BAM file. (First make sure that the smalldisco repository was cloned locally and that the Conda environment has been installed.)

First we will perform the siRNA discovery step, which is specified with the `sirna` command line option. Optional arguments for this function can be viewed by running `smalldisco.py sirna --help`:

```
Usage: smalldisco.py sirna [OPTIONS] BAMFOLDER

  Find siRNA regions from antisense reads.

  This command generates putative siRNA regions based on .bam-formatted read
  alignment files in the folder BAMFOLDER.

Options:
  -o, --out PATH                  Name of output file in BED format.
                                  [default: sirna.bed]
  -a, --annotation PATH           Genome annotation file in either GTF or GFF
                                  format.
  -k, --annotation_kind [GTF|GFF]
                                  Format of genome annotation file.  [default:
                                  GTF]
  -f, --feature TEXT              Feature type in the annotation file assumed
                                  to contain siRNA regions.  [default: CDS]
  -r X                            Minimum amount of overlapping reads to
                                  create a putative siRNA region.  [default:
                                  10; x>=1]
  -s X                            Minimum size, in base pairs, of a putative
                                  siRNA.  [default: 10; x>=1]
  --help                          Show this message and exit.

```

The following steps will accomplish the sirna discovery portion.

Create a folder to place the alignment BAM file in:
```
mkdir BAMS
mv SRR23316511_m10.bam BAMS/
```

Activate the `smalldisco` Conda environment:
```
conda activate smalldisco
```

Run the siRNA discovery step:
```
python smalldisco.py sirna -o sirna.bed -a GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.gtf BAMs/

```

Smalldisco uses `Snakemake` to run multiple samples and/or steps of the pipeline in parallel. The number of processes that will run will be dispayed after the run start to execute.

```
job                                   count    min threads    max threads
----------------------------------  -------  -------------  -------------
find_putative_sirna_regions               1              1              1
intersect_sirna_and_exons                 1              1              1
locate_sirna_regions                      1              1              1
make_exon_list                            1              1              1
map_antisense_reads                       1              1              1
merge_antisense_reads_from_samples        1              1              1
remove_exon_overlaps                      1              1              1
total                                     7              1              1

```

The main output file from this run will the BED formatted file `sirna.bed`, which will include all the identified siRNA across the samples within the BAMs directory with the source gene name as a suffix and the number of reads that support that identification of that siRNA in the last column.

```
# COLS:chrom start end sirna_name score strand num_reads
NC_004354.4	124453	124632	sirna_Dmel_CG17636_01	.	-	812
NC_004354.4	124642	124719	sirna_Dmel_CG17636_02	.	-	117
NC_004354.4	124727	124801	sirna_Dmel_CG17636_03	.	-	55
NC_004354.4	124808	125330	sirna_Dmel_CG17636_04	.	-	954
NC_004354.4	125338	125383	sirna_Dmel_CG17636_05	.	-	17
NC_004354.4	125470	126040	sirna_Dmel_CG17636_06	.	-	496
NC_004354.4	126217	126281	sirna_Dmel_CG17636_07	.	-	37
NC_004354.4	126336	126406	sirna_Dmel_CG17636_08	.	-	14
NC_004354.4	749808	749840	sirna_Dmel_CG13362_01	.	-	15

```


Next, we can perform the tailing analysis using the `tail` command line option. 

```
Usage: smalldisco.py tail [OPTIONS] BEDFILE BAMFOLDER

  Quantify tails of reads aligning to specified genome regions.

  This command quantifies tails from read alignments in .bam format found in
  BAMFOLDER. Only reads that overlap with certain genome regions, specified in
  .bed format in BEDFILE, are considered.

Options:
  -o, --out PATH                  Name of output file, in TSV (tab-separated
                                  values) format.  [default: tails.tsv]
  -g, --genome PATH               Reference genome in FASTA format.
  --tails-antisense / --tails-all
                                  Whether to quantify tails for antisense
                                  reads only or for all reads.  [default:
                                  tails-antisense]
  --tailor_command PATH           Path to Tailor binary executable.  [default:
                                  Tailor/bin/tailor_v1.1_linux_static]
  --tailor-min-prefix X           Minimum number of base pairs matching
                                  exactly in a read alignment before a tail
                                  can start. Equivalent to Tailor's '-l'
                                  command-line parameter.  [default: 18; x>=1]
  --help                          Show this message and exit.

```
We can run the `tail` sep as follow:

```
python smalldisco.py tail -o tails.tsv -g GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.fna sirna.bed BAMs/
```

The `Snakemake` run details for tailing will be displayed as follows:

```
job                           count    min threads    max threads
--------------------------  -------  -------------  -------------
fastq_from_bam                    1              1              1
get_sample_tails                  1              1              1
get_tailing                       1              1              1
get_uniquely_mapped_reads         1              1              1
tag_reads_with_mapped_loci        1              1              1
tailor_index                      1              1              1
tailor_one_sample                 1              1              1
total                             7              1              1

```

The tailing result will be in the `tails.tsv` file, which will list the identified 3\` tail and the number of reads for each siRNA that contain that tail modification. If there are multiple samples within the bAM directory, the sample names will be specified in the last column.

```
sirna_Dmel_CG10045_01	A	12	SRR23316511
sirna_Dmel_CG10045_01	AAA	1	SRR23316511
sirna_Dmel_CG10045_01	T	1	SRR23316511
sirna_Dmel_CG10045_03	A	1	SRR23316511
sirna_Dmel_CG10243_01	A	6	SRR23316511
sirna_Dmel_CG10245_01	A	3	SRR23316511
sirna_Dmel_CG10245_05	A	2	SRR23316511
sirna_Dmel_CG10245_05	G	2	SRR23316511
sirna_Dmel_CG10245_07	AA	1	SRR23316511
sirna_Dmel_CG10245_07	C	1	SRR23316511
sirna_Dmel_CG10245_07	T	2	SRR23316511
sirna_Dmel_CG10254_03	A	1	SRR23316511
sirna_Dmel_CG10254_04	C	1	SRR23316511
sirna_Dmel_CG10279_01	A	1	SRR23316511
sirna_Dmel_CG10375_01	A	4	SRR23316511
```
