<style>
</style>

Compute the pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D, following the PoPoolation approach, for each sample, in windows along the genome.

Usage: `grenedalf diversity --window-type TEXT --pool-sizes TEXT [other options]`

# Options

## Input SAM/BAM/CRAM

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-path</code> &nbsp;&nbsp;&nbsp;<code>TEXT:PATH(existing)=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">List of sam/bam/cram files or directories to process. For directories, only files with the extension <code>.sam[.gz]|.bam|.cram</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-min-map-qual</code> &nbsp;&nbsp;&nbsp;<code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum phred-scaled mapping quality score [0-90] for a read in sam/bam/cram files to be considered. Any read that is below the given value of mapping quality will be completely discarded, and its bases not taken into account. Default is 0, meaning no filtering by base quality.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-min-base-qual</code> &nbsp;&nbsp;&nbsp;<code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum phred-scaled quality score [0-90] for a base in sam/bam/cram files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by base quality.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-split-by-rg</code> &nbsp;&nbsp;&nbsp;<code>Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Instead of considering the whole sam/bam/cram file as one large colletion of reads, use the <code>@RG</code> read group tag to split reads. Each read group is then considered a sample. Reads with an invalid (not in the header) read group tag or without a tag are ignored.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-flags-include-all</code> &nbsp;&nbsp;&nbsp;<code>Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Only use reads with all bits in the given value present in the FLAG field of the read. This is equivalent to the <code>-f</code> / <code>--require-flags</code> setting in <code>samtools view</code>, and uses the same flag names and their corresponding binary values. The value can be specified in hex by beginning with <code>0x</code> (i.e., <code>/^0x[0-9A-F]+/</code>), in octal by beginning with <code>0</code> (i.e., <code>/^0[0-7]+/</code>), as a decimal number not beginning with '0', or as a comma-, plus-, space-, or vertiacal-bar-separated list of flag names as specified by samtools. We are more lenient in parsing flag names than <code>samtools</code>, and allow different capitalization and delimiteres such as dashes and underscores in the flag names as well.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-flags-include-any</code> &nbsp;&nbsp;&nbsp;<code>Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Only use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>--rf</code> / <code>--incl-flags</code> / <code>--include-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-flags-exclude-all</code> &nbsp;&nbsp;&nbsp;<code>Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Do not use reads with all bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-G</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sam-flags-exclude-any</code> &nbsp;&nbsp;&nbsp;<code>Needs: --sam-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Do not use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-F</code> / <code>--excl-flags</code> / <code>--exclude-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
</dl>

## Input (m)pileup

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--pileup-path</code> &nbsp;&nbsp;&nbsp;<code>TEXT:PATH(existing)=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">List of (m)pileup files or directories to process. For directories, only files with the extension <code>.(plp|mplp|pileup|mpileup)[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--pileup-min-base-qual</code> &nbsp;&nbsp;&nbsp;<code>UINT:UINT in [0 - 90]=0 Needs: --pileup-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum phred quality score [0-90] for a base in (m)pileup files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by phred quality score.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--pileup-quality-encoding</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{sanger,illumina-1.3,illumina-1.5,illumina-1.8,solexa}=sanger Needs: --pileup-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Encoding of the quality scores of the bases in (m)pileup files, when using <code>--pileup-min-base-qual</code>. Default is <code>"sanger"</code>, which seems to be the most common these days. Both <code>"sanger"</code> and <code>"illumina-1.8"</code> are identical and use an ASCII offset of 33, while <code>"illumina-1.3"</code> and <code>"illumina-1.5"</code> are identical with an ASCII offset of 64 (we provide different names for completeness). Lastly, <code>"solexa"</code> has an offset of 64, but uses a different equation (not phred score) for the encoding.</dd>
</dl>

## Input sync

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sync-path</code> &nbsp;&nbsp;&nbsp;<code>TEXT:PATH(existing)=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">List of sync (as specified by PoPoolation2) files or directories to process. For directories, only files with the extension <code>.sync[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
</dl>

## Input VCF/BCF

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--vcf-path</code> &nbsp;&nbsp;&nbsp;<code>TEXT:PATH(existing)=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">List of vcf/bcf files or directories to process. For directories, only files with the extension <code>.vcf[.gz]|.bcf</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times. This expects that the input file has the per-sample VCF FORMAT field <code>AD</code> (alleleic depth) given, containing the counts of the reference and alternative base. This assumes that the data that was used to create the VCF file was actually a pool of individuals (e.g., from pool sequencing) for each sample (column) of the VCF file. We then interpret the <code>AD</code> field as the allele counts of each pool of individuals.</dd>
</dl>

## Input frequency table

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-path</code> &nbsp;&nbsp;&nbsp;<code>TEXT:PATH(existing)=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">List of frequency table files or directories to process. For directories, only files with the extension <code>.(csv|tsv)[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-separator-char</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{comma,tab,space,semicolon}=comma Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Separator char between fields of the frequency table input.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-int-factor</code> &nbsp;&nbsp;&nbsp;<code>FLOAT:POSITIVE=0 Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">For frequency table input that only contains allele frequencies, without any information on coverage, we need to transform those frequencies into counts for our internal processing. This number is multiplied by the frequency to obtain these pseudo-counts. By default, we use the largest number that is possible with our numerical types.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-freq-is-ref</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">For frequency table input that contains allele frequencies, we need to decide whether those frequencies represent the reference or the alternative allele. By default, we assume the latter, i.e., values are interpreted as alternative allele frequencies. Use this flag to instead interpret them as reference allele frequencies.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-chr-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the name of the chromosome column in the header, case sensitive. By default, we look for columns named "chromosome", "chrom", "chr", or "contig", case insensitive.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-pos-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the name of the position column in the header, case sensitive. By default, we look for columns named "position" or "pos", case insensitive.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-ref-base-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the name of the reference base column in the header, case sensitive. By default, we look for columns named "reference", "referencebase", "ref", or "refbase", case insensitive, and ignoring any extra punctuation marks.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-alt-base-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the name of the alternative base column in the header, case sensitive. By default, we look for columns named "alternative", "alternativebase", "alt", or "altbase", case insensitive, and ignoring any extra punctuation marks.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-sample-ref-count-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the exact prefix or suffix of the per-sample reference count columns in the header, case sensitive. By default, we look leniently for column names that combine any of "reference", "referencebase", "ref", or "refbase" with any of "counts", "count", "cnt", or "ct", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.ref_cnt" indicates the reference count column for sample "S1".</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-sample-alt-count-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the exact prefix or suffix of the per-sample alternative count columns in the header, case sensitive. By default, we look leniently for column names that combine any of "alternative", "alternativebase", "alt", or "altbase" with any of "counts", "count", "cnt", or "ct", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.alt_cnt" indicates the alternative count column for sample "S1".</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-sample-freq-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the exact prefix or suffix of the per-sample frequency columns in the header, case sensitive. By default, we look for column names having "frequency", "freq", "maf", "af", or "allelefrequency", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.freq" indicates the frequency column for sample "S1". Note that when the input data contains frequencies, but no reference or alternative base columns, such as HAF-pipe output tables, we cannot know the bases, and will hence guess. To properly set the reference bases, consider providing the <code>--reference-genome-file</code> option.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--frequency-table-sample-cov-column</code> &nbsp;&nbsp;&nbsp;<code>Needs: --frequency-table-path</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Specify the exact prefix or suffix of the per-sample coverage (i.e., depth) columns in the header, case sensitive. By default, we look for column names having "coverage", "cov", "depth", or "ad", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.cov" indicates the coverage column for sample "S1".</dd>
</dl>

## Input Settings

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--multi-file-locus-set</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{union,intersection}=union</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When multiple input files are provided, select whether the union of all their loci is used, or their intersection. For their union, input files that do not have data at a particular locus are considered to have zero counts at every base at that locus. Note that we allow to use multiple input files even with different file types.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--reference-genome-file</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Provide a reference genome in fasta format. This allows to correctly assign the reference bases in file formats that do not store them, and serves as an integrity check in those that do.</dd>
</dl>

## Sample Names and Filters

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sample-name-list</code> &nbsp;&nbsp;&nbsp;<code>TEXT Excludes: --sample-name-prefix</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, sample names can here be provided as either (1) a comma- or tab-separated list, or (2) as a file with one sample name per line, in the same order as samples are in the actual input file. We then use these names in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. If not provided, we simply use numbers 1..n as sample names for these files types. Note that this option can only be used if a single file is given as input. Alternatively, use <code>--sample-name-prefix</code> to provide a prefix for this sample numbering.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--sample-name-prefix</code> &nbsp;&nbsp;&nbsp;<code>TEXT Excludes: --sample-name-list</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, this prefix followed by indices 1..n can be used instead to provide unique names per sample that we use in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. For example, use "Sample_" as a prefix. If not provided, we simply use numbers 1..n as sample names for these files types. This prefix also works if multiple files are given as input. Alternatively, use <code>--sample-name-list</code> to directly provide a list of sample names.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-samples-include</code> &nbsp;&nbsp;&nbsp;<code>TEXT Excludes: --filter-samples-exclude</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Sample names to include (all other samples are excluded); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names. Note that this option can only be used if a single file is given as input.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-samples-exclude</code> &nbsp;&nbsp;&nbsp;<code>TEXT Excludes: --filter-samples-include</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Sample names to exclude (all other samples are included); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names. Note that this option can only be used if a single file is given as input.</dd>
</dl>

## Region Filters

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region</code> &nbsp;&nbsp;&nbsp;<code>TEXT=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic region to filter for, in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", or "chr:start..end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-list</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic regions to filter for, as a file with one region per line, either in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", "chr:start..end", or tab- or space-delimited "chr position" or "chr start end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-bed</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic regions to filter for, as a BED file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work. The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-gff</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic regions to filter for, as a GFF2/GFF3/GTF file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-map-bim</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic regions to filter for, as a MAP or BIM file as used in PLINK. This only uses the chromosome and coordinate per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-vcf</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Genomic regions to filter for, as a VCF/BCF file (such as a known-variants file). This only uses the chromosome and position per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--filter-region-set</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{union,intersection}=union</code><br></dt>
<dd style="margin: 10px 0 20px 1em">If multiple genomic region filters are set, decide on how to combine the loci of these filters.</dd>
</dl>

## Window

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-type</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{sliding,regions}=sliding</code><br></dt>
<dd style="margin: 10px 0 20px 1em"><strong>Required.</strong> Type of window to use: sliding windows over intervals along the genome, or windows corresponding to some regions of interest.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-sliding-width</code> &nbsp;&nbsp;&nbsp;<code>UINT=0</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type sliding</code>: Width of each window along the chromosome. Has to be provided when using sliding window.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-sliding-stride</code> &nbsp;&nbsp;&nbsp;<code>UINT=0</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type sliding</code>: Stride between windows along the chromosome, that is how far to move to get to the next window. If set to 0 (default), this is set to the same value as the <code>--window-width</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-region</code> &nbsp;&nbsp;&nbsp;<code>TEXT=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type regions</code>: Genomic region to process as windows, in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", or "chr:start..end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times to add region windows to be processed.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-region-list</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type regions</code>: Genomic regions to process as windows, as a file with one region per line, either in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", "chr:start..end", or tab- or space-delimited "chr position" or "chr start end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times to add region windows to be processed.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-region-bed</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type regions</code>: Genomic regions to process as windows, as a BED file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work. The option can be provided multiple times to add region windows to be processed.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-region-gff</code> &nbsp;&nbsp;&nbsp;<code>TEXT:FILE=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type regions</code>: Genomic regions to process as windows, as a GFF2/GFF3/GTF file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. The option can be provided multiple times to add region windows to be processed.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--window-region-skip-empty</code></dt>
<dd style="margin: 10px 0 20px 1em">When using <code>--window-type regions</code>: In cases where there is no data in the input files for a region window, by default, we produce some "empty" or NaN output. With this option however, regions without data are skipped in the output.</dd>
</dl>

## Settings

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--pool-sizes</code> &nbsp;&nbsp;&nbsp;<code>TEXT</code><br></dt>
<dd style="margin: 10px 0 20px 1em"><strong>Required.</strong> Pool sizes for all samples that are used (not filtered out). Either (1) a single pool size that is used for all samples, (2) a comma- or tab-separated list of pool sizes in the same order as the samples in the input file (including samples that will be filtered out), (3) a path to a file with one pool size per line, in the same order as the samples in the input file (that is, same as (2), but in a file instead of on the command line), or (4) a path to a file that contains a comma- or tab-separated list of sample names and pool sizes, with one name/size pair per line, in any order of lines.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--measure</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{all,theta-pi,theta-watterson,tajimas-d}=all</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Diversity measure to compute.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--min-allele-count</code> &nbsp;&nbsp;&nbsp;<code>UINT=2</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum allele count needed for a base count (<code>ACGT</code>) to be considered. Bases below this count are filtered out. Used for the identification of SNPs.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--min-coverage</code> &nbsp;&nbsp;&nbsp;<code>UINT=4</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum coverage of a site. Sites with a lower coverage will not be considered for SNP identification and coverage estimation.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--max-coverage</code> &nbsp;&nbsp;&nbsp;<code>UINT=1000000</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Maximum coverage used for SNP identification. Coverage in ALL populations has to be lower or equal to this threshold, otherwise no SNP will be called.</dd>
</dl>

## Formatting

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--separator-char</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{comma,tab,space,semicolon}=comma Excludes: --popoolation-format</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Separator char between fields of output tabular data.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--na-entry</code> &nbsp;&nbsp;&nbsp;<code>TEXT=NA Excludes: --popoolation-format</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Set the text to use in the output for n/a and NaN entries (e.g., resulting from positions with no counts, or windows with no variants). This is useful to match formatting expectations of downstream software.</dd>
</dl>

## Compatibility

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--popoolation-corrected-tajimas-d</code></dt>
<dd style="margin: 10px 0 20px 1em">If set, use the pool-sequencing correction term for Tajima's D as implemented in PoPoolation <=1.2.2, which contains two major bugs that alter numerical results. We here offer to imitate these bugs for comparability with PoPoolation.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--popoolation-format</code> &nbsp;&nbsp;&nbsp;<code>Excludes: --separator-char --na-entry</code><br></dt>
<dd style="margin: 10px 0 20px 1em">If set, instead of writing one output table for all measures and all samples, write the results in separate files for each sample and for each measure of Theta Pi, Theta Watterson, and Tajima's D, following the format of PoPoolation.</dd>
</dl>

## Output

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--out-dir</code> &nbsp;&nbsp;&nbsp;<code>TEXT=.</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Directory to write files to</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--file-prefix</code> &nbsp;&nbsp;&nbsp;<code>TEXT</code><br></dt>
<dd style="margin: 10px 0 20px 1em">File prefix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--file-suffix</code> &nbsp;&nbsp;&nbsp;<code>TEXT</code><br></dt>
<dd style="margin: 10px 0 20px 1em">File suffix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--compress</code></dt>
<dd style="margin: 10px 0 20px 1em">If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</dd>
</dl>

## Global Options

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--allow-file-overwriting</code></dt>
<dd style="margin: 10px 0 20px 1em">Allow to overwrite existing output files instead of aborting the command.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--verbose</code></dt>
<dd style="margin: 10px 0 20px 1em">Produce more verbose output.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--threads</code> &nbsp;&nbsp;&nbsp;<code>UINT</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Number of threads to use for calculations. If not set, we guess a reasonable number of threads, by looking at the environmental variables (1) <code>OMP_NUM_THREADS</code> (OpenMP) and (2) <code>SLURM_CPUS_PER_TASK</code> (slurm), as well as (3) the hardware concurrency, taking hyperthreads into account, in the given order of precedence.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--log-file</code> &nbsp;&nbsp;&nbsp;<code>TEXT</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Write all output to a log file, in addition to standard output to the terminal.</dd>
</dl>

note that relative theta pi and theta watterson are computed by using the whole window sizes.
this is because its inconvenient to provide coverage information via our command line interface
for formats that do not already support it, and so we opted at this point to not implement this.
use the abs value to compute it on your own if needed, which however should only make a difference
in low coverage data.

for low coverage data or regions, this can underestimate...




 According to PoPoolation, this is computed using only the number of SNPs with sufficient
     * coverage in the given window. This can for example be computed from BaseCountsFilterStats,
     * by using `coverage_count = BaseCountsFilterStats::passed + BaseCountsFilterStats::not_snp`.
     *
     * Alternaively, using the whole window size might also we a way to compute a relative value.
     * However, this might underestimate diversity in regions with low coverage, as then, we might
     * have positions with no coverage, so that we do not compute a value there, but they are still
     * used in the denominator here for computing the relative value.

# Citation

When using this method, please do not forget to cite

> Lucas Czech, Moises Exposito-Alonso.
> **Grenedalf: Genome Analyses of Differential Allele Frequencies.**
> *Manuscript in preparation*, 2021.
> doi:[](https://doi.org/)

> Robert Kofler, Pablo Orozco-terWengel, Nicola De Maio, Ram Vinay Pandey, Viola Nolte, Andreas Futschik, Carolin Kosiol, Christian Schlötterer.
> **PoPoolation: A Toolbox for Population Genetic Analysis of Next Generation Sequencing Data from Pooled Individuals.**
> *PLoS ONE*, vol. 6, no. 1, 2011.
> doi:[10.1371/journal.pone.0015925](https://doi.org/10.1371/journal.pone.0015925)
