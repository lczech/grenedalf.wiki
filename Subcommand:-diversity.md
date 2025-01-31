<table border="0">
<tr>
<td width="441" valign="top">

**Synopsis:** Compute pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D.

**Usage:** `grenedalf diversity [options]`

**Required options:**

  * `--filter-sample-min-count`
  * `--window-type`
  * `--window-average-policy`
  * `--pool-sizes`

Documentation for grenedalf v0.6.2

</td>
<td width="441" valign="top">

**Table of contents:**

  * [Description](#description)
  * [Options](#options)
      * [Input SAM/BAM/CRAM](#input-sambamcram)
      * [Input (m)pileup](#input-mpileup)
      * [Input sync](#input-sync)
      * [Input VCF/BCF](#input-vcfbcf)
      * [Input frequency table](#input-frequency-table)
      * [Input Settings](#input-settings)
      * [Sample Names, Groups, and Filters](#sample-names-groups-and-filters)
      * [Region Filters](#region-filters)
      * [Masking Filters](#masking-filters)
      * [Numerical Filters](#numerical-filters)
      * [Sample Subsampling](#sample-subsampling)
      * [Window](#window)
      * [Window Averaging](#window-averaging)
      * [Settings](#settings)
      * [Formatting](#formatting)
      * [Output](#output)
      * [Global Options](#global-options)
  * [Citation](#citation)

</td>
</tr>
</table>

# Description

Compute Pool-seq corrected estimators of nucleotide diversity. In short, we correct for the two sources of noise in pool sequencing: First, when selecting individuals from a population, we have sampling bias due to the finite number of individuals in the pool; second, when selecting reads in the sequencing, a second level of sampling bias is introduced due to the finite coverage per position.

We compute three common estimators that correct for these noises:

  * Theta Pi
  * Theta Watterson
  * Tajima's D

For details on the statistics and the derivation of the estimators, please refer to our [publication](https://doi.org/10.1093/bioinformatics/btae508) and in particular our [equations document](https://github.com/lczech/pool-seq-pop-gen-stats).

As described there, we recommend to be careful when numerically interpreting Tajima's D for Pool seq data, as the estimator is not well suited to work well with the noises introduced by the nested sampling process.

The estimators use the following filter settings internally as well as part of their corrections: `--filter-sample-min-count`, `--filter-sample-min-read-depth`, and `--filter-sample-max-read-depth`. See the equations document above for details on how these parameters influence the estimators. Note that the `total` filters are applied for filtering here as well (as far as provided), but have no influence on the estimators themselves. We offer them here for convenience only.

The `--filter-sample-min-count` has to be set to exactly 2 when computing Tajima's D. This is a consequence of the equations, which only work out when exactly filtering out singleton counts, according to Kofler et al. Furthermore, the correction terms for Theta Pi and Theta Watterson make use of the `--filter-sample-min-read-depth`, by computing a sum over values in that range. Due to the exact way that this correction works, it is recommended to use a minimum read depth of at least twice the minimum per-base count:

    --filter-sample-min-count 2
    --filter-sample-min-read-depth 4

Lastly, the values per window are computed using the window averaging as described [here](../wiki/Windowing#window-averaging-policy), in order to scale the results per base pair. See [Output](../wiki/Output) for a description of the columns of the produced table.

**Note on subsampling**: If the `--subsample-max-read-depth` option is provided (to reduce the counts of high coverage positions), all numerical filters are applied *twice*, once before, and once after subsampling. This is for the following reason: Filters for `max` counts need to be applied before the subsampling, so that positions with spuriously high coverage can be filtered out _before_ they get subsampled. On the other hand, filters for `min` counts need to be applied _after_ the subsampling, as for instance the `--filter-sample-min-count`, which has to be set to exactly 2 on the final counts used when computing Tajima's D. As the `max` filters will not trigger again after subsampling to lower read depth, and the `min` filters will need to be triggered after subsampling anyway, this double filtering should be valid in all cases. It would probably be possible to selectively apply these filters before and after subsampling, but that is both cumbersome to implement, and cumbersome to reflect in the command line interface and documentation here. If you can conceive of a use case where the double filter approach is not correct, please submit an [Issue](https://github.com/lczech/grenedalf/issues).
# Options

## Input SAM/BAM/CRAM

<dl>
<dt><code>--sam-path</code></dt><dd><code>TEXT:PATH(existing)=[] ...</code><br />List of sam/bam/cram files or directories to process. For directories, only files with the extension <code>.sam[.gz]|.bam|.cram</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt><code>--sam-min-map-qual</code></dt><dd><code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br />Minimum phred-scaled mapping quality score [0-90] for a read in sam/bam/cram files to be considered. Any read that is below the given value of mapping quality will be completely discarded, and its bases not taken into account. Default is 0, meaning no filtering by base quality.</dd>
<dt><code>--sam-min-base-qual</code></dt><dd><code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br />Minimum phred-scaled quality score [0-90] for a base in sam/bam/cram files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by base quality.</dd>
<dt><code>--sam-split-by-rg</code></dt><dd><code>FLAG  Needs: --sam-path</code><br />Instead of considering the whole sam/bam/cram file as one large colletion of reads, use the <code>@RG</code> read group tag to split reads. Each read group is then considered a sample. Reads with an invalid (not in the header) read group tag or without a tag are ignored.</dd>
<dt><code>--sam-flags-include-all</code></dt><dd><code>TEXT Needs: --sam-path</code><br />Only use reads with all bits in the given value present in the FLAG field of the read. This is equivalent to the <code>-f</code> / <code>--require-flags</code> setting in <code>samtools view</code>, and uses the same flag names and their corresponding binary values. The value can be specified in hex by beginning with <code>0x</code> (i.e., <code>/^0x[0-9A-F]+/</code>), in octal by beginning with <code>0</code> (i.e., <code>/^0[0-7]+/</code>), as a decimal number not beginning with '0', or as a comma-, plus-, space-, or vertiacal-bar-separated list of flag names as specified by samtools. We are more lenient in parsing flag names than <code>samtools</code>, and allow different capitalization and delimiteres such as dashes and underscores in the flag names as well.</dd>
<dt><code>--sam-flags-include-any</code></dt><dd><code>TEXT Needs: --sam-path</code><br />Only use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>--rf</code> / <code>--incl-flags</code> / <code>--include-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
<dt><code>--sam-flags-exclude-all</code></dt><dd><code>TEXT Needs: --sam-path</code><br />Do not use reads with all bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-G</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
<dt><code>--sam-flags-exclude-any</code></dt><dd><code>TEXT Needs: --sam-path</code><br />Do not use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-F</code> / <code>--excl-flags</code> / <code>--exclude-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</dd>
</dl>

## Input (m)pileup

<dl>
<dt><code>--pileup-path</code></dt><dd><code>TEXT:PATH(existing)=[] ...</code><br />List of (m)pileup files or directories to process. For directories, only files with the extension <code>.(plp|mplp|pileup|mpileup)[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt><code>--pileup-min-base-qual</code></dt><dd><code>UINT:UINT in [0 - 90]=0 Needs: --pileup-path</code><br />Minimum phred quality score [0-90] for a base in (m)pileup files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by phred quality score.</dd>
<dt><code>--pileup-quality-encoding</code></dt><dd><code>TEXT:{sanger,illumina-1.3,illumina-1.5,illumina-1.8,solexa}=sanger Needs: --pileup-path</code><br />Encoding of the quality scores of the bases in (m)pileup files, when using <code>--pileup-min-base-qual</code>. Default is <code>"sanger"</code>, which seems to be the most common these days. Both <code>"sanger"</code> and <code>"illumina-1.8"</code> are identical and use an ASCII offset of 33, while <code>"illumina-1.3"</code> and <code>"illumina-1.5"</code> are identical with an ASCII offset of 64 (we provide different names for completeness). Lastly, <code>"solexa"</code> has an offset of 64, but uses a different equation (not phred score) for the encoding.</dd>
</dl>

## Input sync

<dl>
<dt><code>--sync-path</code></dt><dd><code>TEXT:PATH(existing)=[] ...</code><br />List of sync (as specified by PoPoolation2) files or directories to process. For directories, only files with the extension <code>.sync[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
</dl>

## Input VCF/BCF

<dl>
<dt><code>--vcf-path</code></dt><dd><code>TEXT:PATH(existing)=[] ...</code><br />List of vcf/bcf files or directories to process. For directories, only files with the extension <code>.vcf[.gz]|.bcf</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times. This expects that the input file has the per-sample VCF FORMAT field <code>AD</code> (alleleic depth) given, containing the counts of the reference and alternative base. This assumes that the data that was used to create the VCF file was actually a pool of individuals (e.g., from pool sequencing) for each sample (column) of the VCF file. We then interpret the <code>AD</code> field as the allele counts of each pool of individuals. Note that only SNP positions are used; positions that contain indels and other non-SNP variants are skipped.</dd>
</dl>

## Input frequency table

<dl>
<dt><code>--frequency-table-path</code></dt><dd><code>TEXT:PATH(existing)=[] ...</code><br />List of frequency table files or directories to process. For directories, only files with the extension <code>.(csv|tsv)[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</dd>
<dt><code>--frequency-table-separator-char</code></dt><dd><code>TEXT:{comma,tab,space,semicolon}=comma Needs: --frequency-table-path</code><br />Separator char between fields of the frequency table input.</dd>
<dt><code>--frequency-table-missing-value</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Marker for denoting missing values in the table. By default, we use <code>.</code>, <code>nan</code>, and <code>na</code>.</dd>
<dt><code>--frequency-table-depth-factor</code></dt><dd><code>FLOAT:POSITIVE=0 Needs: --frequency-table-path</code><br />For frequency table input that only contains allele frequencies, without any information on read depth, we need to transform those frequencies into counts for our internal processing. This number is multiplied by the frequency to obtain these pseudo-counts. By default, we use 1000000, to get a reasonable interger approximation of the floating point frequency. This is of course above any typical read depth, but allows for more accurate counts when using for instance haplotype-corrected frequencies such as those from HAF-pipe.</dd>
<dt><code>--frequency-table-freq-is-ref</code></dt><dd><code>FLAG  Needs: --frequency-table-path</code><br />For frequency table input that contains allele frequencies, we need to decide whether those frequencies represent the reference or the alternative allele. By default, we assume the latter, i.e., values are interpreted as alternative allele frequencies. Use this flag to instead interpret them as reference allele frequencies.</dd>
<dt><code>--frequency-table-chr-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the name of the chromosome column in the header, case sensitive. By default, we look for columns named "chromosome", "chrom", "chr", or "contig", case insensitive.</dd>
<dt><code>--frequency-table-pos-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the name of the position column in the header, case sensitive. By default, we look for columns named "position" or "pos", case insensitive.</dd>
<dt><code>--frequency-table-ref-base-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the name of the reference base column in the header, case sensitive. By default, we look for columns named "reference", "referencebase", "ref", or "refbase", case insensitive, and ignoring any extra punctuation marks.</dd>
<dt><code>--frequency-table-alt-base-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the name of the alternative base column in the header, case sensitive. By default, we look for columns named "alternative", "alternativebase", "alt", or "altbase", case insensitive, and ignoring any extra punctuation marks.</dd>
<dt><code>--frequency-table-sample-ref-count-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the exact prefix or suffix of the per-sample reference count columns in the header, case sensitive. By default, we look leniently for column names that combine any of "reference", "referencebase", "ref", or "refbase" with any of "counts", "count", "cnt", or "ct", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.ref_cnt" indicates the reference count column for sample "S1".</dd>
<dt><code>--frequency-table-sample-alt-count-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the exact prefix or suffix of the per-sample alternative count columns in the header, case sensitive. By default, we look leniently for column names that combine any of "alternative", "alternativebase", "alt", or "altbase" with any of "counts", "count", "cnt", or "ct", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.alt_cnt" indicates the alternative count column for sample "S1".</dd>
<dt><code>--frequency-table-sample-freq-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the exact prefix or suffix of the per-sample frequency columns in the header, case sensitive. By default, we look for column names having "frequency", "freq", "maf", "af", or "allelefrequency", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.freq" indicates the frequency column for sample "S1". Note that when the input data contains frequencies, but no reference or alternative base columns, such as HAF-pipe output tables, we cannot know the bases, and will hence guess. To properly set the reference bases, consider providing the <code>--reference-genome-fasta</code> option.</dd>
<dt><code>--frequency-table-sample-depth-column</code></dt><dd><code>TEXT Needs: --frequency-table-path</code><br />Specify the exact prefix or suffix of the per-sample read depth columns in the header, case sensitive. By default, we look for column names having "readdepth", "depth", "coverage", "cov", or "ad", case insensitive, and ignoring any extra punctuation marks, as a prefix or suffix, with the remainder of the column name used as the sample name. For example, "S1.read-depth" indicates the read depth column for sample "S1".</dd>
</dl>

## Input Settings

<dl>
<dt><code>--multi-file-locus-set</code></dt><dd><code>TEXT:{union,intersection}=union</code><br />When multiple input files are provided, select whether the union of all their loci is used (outer join), or their intersection (inner join). For their union, input files that do not have data at a particular locus are considered as missing at that locus. Note that we allow to use multiple input files even with different file types.</dd>
<dt><code>--make-gapless</code></dt><dd><code>FLAG</code><br />By default, we only operate on the positions for which there is data. In particular, positions that are absent in the input are completely ignored; they do not even show up in the <code>missing</code> column of output tables. This is because for the statistics, data being absent or (marked as) missing is merely a sementic distinction, but it does not change the results. However, it might make processing with downstream tools easier if the output contains all positions, for instance when using <code>single</code> windows. With this option, all absent positions are filled in as missing data, so that they show up in the <code>missing</code> column and as entries in single windows. If a referene genome or dictionary is given, this might also include positions beyond where there is input data, up until the length of each chromosome. Note that this can lead to large ouput tables when processing single positions.</dd>
<dt><code>--reference-genome-fasta</code></dt><dd><code>TEXT:FILE Excludes: --reference-genome-dict --reference-genome-fai</code><br />Provide a reference genome in <code>.fasta[.gz]</code> format. This allows to correctly assign the reference bases in file formats that do not store them, and serves as an integrity check in those that do. It further is used as a sequence dictionary to determine the chromosome order and length, on behalf of a dict or fai file.</dd>
<dt><code>--reference-genome-dict</code></dt><dd><code>TEXT:FILE Excludes: --reference-genome-fasta --reference-genome-fai</code><br />Provide a reference genome sequence dictionary in <code>.dict</code> format. It is used to determine the chromosome order and length, without having to provide the full reference genome.</dd>
<dt><code>--reference-genome-fai</code></dt><dd><code>TEXT:FILE Excludes: --reference-genome-fasta --reference-genome-dict</code><br />Provide a reference genome sequence dictionary in <code>.fai</code> format. It is used to determine the chromosome order and length, without having to provide the full reference genome.</dd>
</dl>

## Sample Names, Groups, and Filters

<dl>
<dt><code>--rename-samples-list</code></dt><dd><code>TEXT:FILE</code><br />Allows to rename samples, by providing a file that lists the original and new sample names, one per line, separating original and new names by a comma or tab.<br />By default, we use sample names as provided in the input files. Some file types however do not contain sample names, such as (m)pileup or sync files (unless the non-standard sync header line is provided). For such file types, sample names are automatically assigned by using their input file base name (without path and extension), followed by a dot and numbers 1..n for all samples in that file. For instance, samples in <code>/path/to/sample.sync</code> are named <code>sample.1</code>, <code>sample.2</code>, etc.<br />Using this option, those names can be renamed as needed. Use verbose output (<code>--verbose</code>) to show a list of all sample names. We then use these names in the output as well as in the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. </dd>
<dt><code>--filter-samples-include</code></dt><dd><code>TEXT Excludes: --filter-samples-exclude</code><br />Sample names to include (all other samples are excluded); either (1) a comma- or tab-separated list given on the command line (in a typical shell, this list has to be enclosed in quotation marks), or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option is applied after potentially renaming the samples with <code>--rename-samples-list</code>.</dd>
<dt><code>--filter-samples-exclude</code></dt><dd><code>TEXT Excludes: --filter-samples-include</code><br />Sample names to exclude (all other samples are included); either (1) a comma- or tab-separated list given on the command line (in a typical shell, this list has to be enclosed in quotation marks), or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option is applied after potentially renaming the samples with <code>--rename-samples-list</code>.</dd>
<dt><code>--sample-group-merge-table</code></dt><dd><code>TEXT:FILE</code><br />When the input contains multiple samples (either within a single input file, or by providing multiple input files), these can be merged into new samples, by summing up their nucleotide base counts at each position. This has essentially the same effect as having merged the raw fastq files or the mapped sam/bam files of the samples, that is, all reads from those samples are treated as if they were a single sample. For this grouping, the option takes a simple table file (comma- or tab-separated), with the sample names (after the above renaming, if provided) in the first column, and their assigned group names in the second column. All samples in the same group are then merged into a grouped sample, and the group names are used as the new sample names for the output. Note that the <code>--pool-sizes</code> option then need to contain the summed up pool sizes for each group, using the group names.</dd>
</dl>

## Region Filters

<dl>
<dt><code>--filter-region</code></dt><dd><code>TEXT=[] ...</code><br />Genomic region to filter for, in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", or "chr:start..end". Positions are 1-based and inclusive (closed intervals). The filter keeps all listed positions, and removes all that are not listed. Multiple region options can be provided, see also <code>--filter-region-set</code>.</dd>
<dt><code>--filter-region-list</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic regions to filter for, as a file with one region per line, either in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", "chr:start..end", or tab- or space-delimited "chr position" or "chr start end". Positions are 1-based and inclusive (closed intervals). The filter keeps all listed positions, and removes all that are not listed. Multiple region options can be provided, see also <code>--filter-region-set</code>.</dd>
<dt><code>--filter-region-bed</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic regions to filter for, as a BED file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work. The filter keeps all listed positions, and removes all that are not listed.</dd>
<dt><code>--filter-region-gff</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic regions to filter for, as a GFF2/GFF3/GTF file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. The filter keeps all listed positions, and removes all that are not listed.</dd>
<dt><code>--filter-region-map-bim</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic positions to filter for, as a MAP or BIM file as used in PLINK. This only uses the chromosome and coordinate per line, and ignores everything else in the file. The filter keeps all listed positions, and removes all that are not listed.</dd>
<dt><code>--filter-region-vcf</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic positions to filter for, as a VCF/BCF file (such as a known-variants file). This only uses the chromosome and position per line, and ignores everything else in the file. The filter keeps all listed positions, and removes all that are not listed.</dd>
<dt><code>--filter-region-fasta</code></dt><dd><code>TEXT:FILE=[] ...</code><br />Genomic positions to filter for, as a FASTA-like mask file (such as used by vcftools). The file contains a sequence of integer digits <code>[0-9]</code>, one for each position on the chromosomes, which specify if the position should be filtered out or not. Any positions with digits above the <code>--filter-region-fasta-min</code> value are removed. Note that this conceptually differs from a mask file, and merely uses the same format.</dd>
<dt><code>--filter-region-fasta-min</code></dt><dd><code>UINT:INT in [0 - 9]=0 Needs: --filter-region-fasta</code><br />When using <code>--filter-region-mask-fasta</code>, set the cutoff threshold for the filtered digits. Only positions with that value or lower will be kept. The default is 0, meaning that all positions with digits greater than 0 will be removed.</dd>
<dt><code>--filter-region-fasta-invert</code></dt><dd><code>:INT in [0 - 9] Needs: --filter-region-fasta</code><br />When using <code>--filter-region-mask-fasta</code>, invert the mask. This option has the same effect as the equivalent in vcftools, but instead of specifying the file, this here is a flag. When it is set, the mask specified above is inverted.</dd>
<dt><code>--filter-region-set</code></dt><dd><code>TEXT:{union,intersection}=union</code><br />It is possible to provide multiple of the above region filter options, even of different types. In that case, decide on how to combine the loci of these filters.</dd>
</dl>

## Masking Filters

<dl>
<dt><code>--filter-mask-samples-bed-list</code></dt><dd><code>TEXT:FILE Excludes: --filter-mask-samples-fasta-list</code><br />For each sample, genomic positions to mask (mark as missing), as a set of BED files.<br />See the below <code>--filter-mask-total-bed</code> for details. Here, individual BED files can be provided for each sample, for fine-grained control over the masking. The option takes a path to a file that contains a comma- or tab-separated list of sample names and BED file paths, with one name/path pair per line, in any order of lines.</dd>
<dt><code>--filter-mask-samples-bed-invert</code></dt><dd><code>FLAG  Needs: --filter-mask-samples-bed-list</code><br />When using <code>--filter-mask-samples-bed-list</code>, set this flag to invert the specified mask. Needs one of <code>--reference-genome-fasta</code>, <code>--reference-genome-dict</code>, <code>--reference-genome-fai</code> to determine chromosome lengths.</dd>
<dt><code>--filter-mask-samples-fasta-list</code></dt><dd><code>TEXT:FILE Excludes: --filter-mask-samples-bed-list</code><br />For each sample, genomic positions to mask, as a FASTA-like mask file.<br />See the below <code>--filter-mask-total-fasta</code> for details. Here, individual FASTA files can be provided for each sample, for fine-grained control over the masking. The option takes a path to a file that contains a comma- or tab-separated list of sample names and FASTA file paths, with one name/path pair per line, in any order of lines.</dd>
<dt><code>--filter-mask-samples-fasta-min</code></dt><dd><code>UINT:INT in [0 - 9]=0 Needs: --filter-mask-samples-fasta-list</code><br />When using <code>--filter-mask-samples-fasta-list</code>, set the cutoff threshold for the masked digits. All positions above that value are masked. The default is 0, meaning that only exactly the positons with value 0 will not be masked.</dd>
<dt><code>--filter-mask-samples-fasta-invert</code></dt><dd><code>FLAG  Needs: --filter-mask-samples-fasta-list</code><br />When using <code>--filter-mask-samples-fasta-list</code>, invert the mask. When this flag is set, the mask specified above is inverted.</dd>
<dt><code>--filter-mask-total-bed</code></dt><dd><code>TEXT:FILE Excludes: --filter-mask-total-fasta</code><br />Genomic positions to mask (mark as missing), as a BED file.<br />The regions listed in the BED file are masked; this is in line with, e.g., smcpp, but is the inverse of the above usage of a BED file for selection regions, where instead the listed regions are kept. Note that this also conceptually differs from the region BED above. We here do not remove the masked positions, but instead just mark them as masked, so that they can still contribute to, e.g., denominators in the statistics for certain settings.<br />This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work.</dd>
<dt><code>--filter-mask-total-bed-invert</code></dt><dd><code>FLAG  Needs: --filter-mask-total-bed</code><br />When using <code>--filter-mask-total-bed</code>, set this flag to invert the specified mask. Needs one of <code>--reference-genome-fasta</code>, <code>--reference-genome-dict</code>, <code>--reference-genome-fai</code> to determine chromosome lengths.</dd>
<dt><code>--filter-mask-total-fasta</code></dt><dd><code>TEXT:FILE Excludes: --filter-mask-total-bed</code><br />Genomic positions to mask, as a FASTA-like mask file (such as used by vcftools).<br />The file contains a sequence of integer digits <code>[0-9]</code>, one for each position on the chromosomes, which specify if the position should be masked or not. Any positions with digits above the <code>--filter-mask-total-fasta-min</code> value are tagged as being masked. Note that this conceptually differs from the region fasta above. We here do not remove the the masked positions, but instead just mark them as masked, so that they can still contribute to, e.g., denominators in the statistics for certain settings.</dd>
<dt><code>--filter-mask-total-fasta-min</code></dt><dd><code>UINT:INT in [0 - 9]=0 Needs: --filter-mask-total-fasta</code><br />When using <code>--filter-mask-total-fasta</code>, set the cutoff threshold for the masked digits. All positions above that value are masked. The default is 0, meaning that only exactly the positons with value 0 will not be masked.</dd>
<dt><code>--filter-mask-total-fasta-invert</code></dt><dd><code>FLAG  Needs: --filter-mask-total-fasta</code><br />When using <code>--filter-mask-total-fasta</code>, invert the mask. This option has the same effect as the equivalent in vcftools, but instead of specifying the file, this here is a flag. When it is set, the mask specified above is inverted.</dd>
</dl>

## Numerical Filters

<dl>
<dt><code>--filter-sample-min-count</code></dt><dd><code>UINT:POSITIVE=0</code><br /><strong>Required.</strong> Minimum base count for a nucleotide (in <code>ACGT</code>) to be considered as an allele. Counts below that are set to zero, and hence ignored as an allele/variant. For example, singleton read sequencing errors can be filtered out this way. </dd>
<dt><code>--filter-sample-max-count</code></dt><dd><code>UINT=0</code><br />Maximum base count for a nucleotide (in <code>ACGT</code>) to be considered as an allele. Counts above that are set to zero, and hence ignored as an allele/variant. For example, spuriously high read counts can be filtered out this way.</dd>
<dt><code>--filter-sample-deletions-limit</code></dt><dd><code>UINT=0</code><br />Maximum number of deletions at a position before being filtered out. If this is set to a value greater than 0, and the number of deletions at the position is equal to or greater than this value, the sample is filtered out.</dd>
<dt><code>--filter-sample-min-read-depth</code></dt><dd><code>UINT=0</code><br />Minimum read depth expected for a position in a sample to be considered covered. If the sum of nucleotide counts (in <code>ACGT</code>) at a given position in a sample is less than the provided value, the sample is ignored at this position.</dd>
<dt><code>--filter-sample-max-read-depth</code></dt><dd><code>UINT=0</code><br />Maximum read depth expected for a position in a sample to be considered covered. If the sum of nucleotide counts (in <code>ACGT</code>) at a given position in a sample is greater than the provided value, the sample is ignored at this position. This can for example be used to filter spuriously high read depth positions.</dd>
<dt><code>--filter-total-min-read-depth</code></dt><dd><code>UINT=0</code><br />Minimum read depth expected for a position in total to be considered covered. If the sum of nucleotide counts (in <code>ACGT</code>) at a given position in total (across all samples) is less than the provided value, the position is ignored.</dd>
<dt><code>--filter-total-max-read-depth</code></dt><dd><code>UINT=0</code><br />Maximum read depth expected for a position in total to be considered covered. If the sum of nucleotide counts (in <code>ACGT</code>) at a given position in total (across all samples) is greater than the provided value, the position is ignored. This can for example be used to filter spuriously high read depth positions.</dd>
<dt><code>--filter-total-deletions-limit</code></dt><dd><code>UINT=0</code><br />Maximum number of deletions at a position before being filtered out, summed across all samples. If this is set to a value greater than 0, and the number of deletions at the position is equal to or greater than this value, the position is filtered out.</dd>
<dt><code>--filter-total-only-biallelic-snps</code></dt><dd><code>FLAG</code><br />Filter out any positions that do not have exactly two alleles across all samples. That is, after applying all previous filters, if not exactly two counts (in <code>ACGT</code>) are non-zero in total across all samples, the position is not considered a biallelic SNP, and ignored.</dd>
<dt><code>--filter-total-snp-min-count</code></dt><dd><code>UINT=0</code><br />When filtering for positions that are SNPs, use this minimum count (summed across all samples) to identify what is considered a SNP. Positions where the counts are below this are filtered out.</dd>
<dt><code>--filter-total-snp-max-count</code></dt><dd><code>UINT=0</code><br />When filtering for positions that are SNPs, use this maximum count (summed across all samples) to identify what is considered a SNP. Positions where the counts are above this are filtered out; probably not relevant in practice, but offered for completeness.</dd>
<dt><code>--filter-total-snp-min-frequency</code></dt><dd><code>FLOAT=0</code><br />Minimum allele frequency that needs to be reached for a position to be used. Positions where the allele frequency <code>af</code> across all samples, or <code>1 - af</code>, is below this value, are ignored. If both the reference and alternative base are known, allele frequencies are computed based on those; if only the reference base is known, the most frequent non-reference base is used as the alternative; if neither is known, the first and second most frequent bases are used to compute the frequency.</dd>
</dl>

## Sample Subsampling

<dl>
<dt><code>--subsample-max-read-depth</code></dt><dd><code>UINT=0</code><br />If provided, the nucleotide counts of each sample are subsampled so that they do not exceed this given maximum total read depth (sum of the four nucleotide counts <code>ACGT</code>, as well as the any <code>N</code> and deleted <code>D</code> counts). If they are below this value anyway, they are not changed. This transformation is useful to limit the maximum read depth. For instance, the diversity estimators for Theta Pi and Theta Watterson have terms that depend on read depth. In particular when merging samples such as with <code>--sample-group-merge-table</code>, having an upper limit can hence avoid long compute times. Furthermore, a very low Tajima's D, usually indicative of a selective sweep, may be found as an artifact in highly covered regions, as such regions have just more sequencing errors. To avoid these kinds of biases we recommend to subsample to an uniform read depth. This transformation is applied after the numerical filters, so that, e.g., filters for high read depth are able to remove any unwanted positions first. See <code>--subsample-method</code> for the subsampling method.</dd>
<dt><code>--subsample-method</code></dt><dd><code>TEXT:{subscale,subsample-with-replacement,subsample-without-replacement}=subscale Needs: --subsample-max-read-depth</code><br />When using <code>--subsample-max-read-depth</code>, decide which method to use. The default <code>subscale</code> simply re-scales the base counts to the given max read depth, and hence maintains the allele frequencies (within integer precision). We recommend to use this to subsample to, e.g., a max read depth of 10,000, which is a good compromise in most cases. The two alternative options re-sample instead, with and without replacement, by drawing from a multinomial or multivariate hypergeometric distribution, respectively, based on the original counts of the sample.</dd>
</dl>

## Window

<dl>
<dt><code>--window-type</code></dt><dd><code>TEXT:{interval,queue,single,regions,chromosomes,genome}=interval</code><br /><strong>Required.</strong> Type of window to use. Depending on the type, additional options might need to be provided. <br />(1) <code>interval</code>: Typical sliding window over intervals of fixed length (in bases) along the genome. <br />(2) <code>queue</code>: Sliding window, but instead of using a fixed length of bases along the genome, it uses a fixed number of positions of the input data. Typically used for windowing over variant positions such as (biallelic) SNPs, and useful for example when SNPs are sparse in the genome. <br />(3) <code>single</code>: Treat each position of the input data as an individual window of size 1. This is typically used to process single SNPs, and equivalent to <code>interval</code> or <code>queue</code> with a width/count of 1, except that positions that are removed by some filter are skipped. <br />(4) <code>regions</code>: Windows corresponding to some regions of interest, such as genes. The regions need to be provided, and can be overlapping or nested as needed. <br />(5) <code>chromosomes</code>: Each window covers a whole chromosome. <br />(6) <code>genome</code>: The whole genome is treated as a single window.</dd>
<dt><code>--window-interval-width</code></dt><dd><code>UINT=0</code><br />Required when using <code>--window-type interval</code>: Width of each window along the chromosome, in bases.</dd>
<dt><code>--window-interval-stride</code></dt><dd><code>UINT=0</code><br />When using <code>--window-type interval</code>: Stride between windows along the chromosome, that is how far to move to get to the next window. If set to 0 (default), this is set to the same value as the <code>--window-interval-width</code>, in which case windows do not overlap.</dd>
<dt><code>--window-queue-count</code></dt><dd><code>UINT=0</code><br />Required when using <code>--window-type queue</code>: Number of positions in the genome in each window. This is most commonly used when also filtering for variant positions such as (biallelic) SNPs (which most commands do implicitly), so that each window of the analysis conists of a fixed number of SNPs, instead of a fixed length along the genome.</dd>
<dt><code>--window-queue-stride</code></dt><dd><code>UINT=0</code><br />When using <code>--window-type queue</code>: Stride of positions between windows along the chromosome, that is how many positions does the window move forward each time. If set to 0 (default), this is set to the same value as the <code>--window-queue-count</code>, meaning that each new window consists of new positions.</dd>
<dt><code>--window-region</code></dt><dd><code>TEXT=[] ...</code><br />When using <code>--window-type regions</code>: Genomic region to process as windows, in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", or "chr:start..end". Positions are 1-based and inclusive (closed intervals). Multiple region options can be provided to add region windows to be processed.</dd>
<dt><code>--window-region-list</code></dt><dd><code>TEXT:FILE=[] ...</code><br />When using <code>--window-type regions</code>: Genomic regions to process as windows, as a file with one region per line, either in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", "chr:start..end", or tab- or space-delimited "chr position" or "chr start end". Positions are 1-based and inclusive (closed intervals). Multiple region options can be provided to add region windows to be processed.</dd>
<dt><code>--window-region-bed</code></dt><dd><code>TEXT:FILE=[] ...</code><br />When using <code>--window-type regions</code>: Genomic regions to process as windows, as a BED file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work. Multiple region options can be provided to add region windows to be processed.</dd>
<dt><code>--window-region-gff</code></dt><dd><code>TEXT:FILE=[] ...</code><br />When using <code>--window-type regions</code>: Genomic regions to process as windows, as a GFF2/GFF3/GTF file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Multiple region options can be provided to add region windows to be processed.</dd>
<dt><code>--window-region-skip-empty</code></dt><dd><code>FLAG</code><br />When using <code>--window-type regions</code>: In cases where there is no data in the input files for a region window, by default, we produce some "empty" or NaN output. With this option however, regions without data are skipped in the output.</dd>
</dl>

## Window Averaging

<dl>
<dt><code>--window-average-policy</code></dt><dd><code>TEXT:{window-length,available-loci,valid-loci,valid-snps,sum,provided-loci}</code><br /><strong>Required.</strong> Denominator to use when computing the average of a metric in a window: <br />(1) <code>window-length</code>: Simply use the window length, which likely underestimates the metric, in particular in regions with low coverage and high missing data.<br />(2) <code>available-loci</code>: Use the number of positions for which there was data at all (that is, absent or missing data is excluded), independent of all other filter settings.<br />(3) <code>valid-loci</code>: Use the number of positions that passed all quality and numerical filters (that is, excluding the SNP-related filters). This uses all positions of high quality, and is the recommended policy when the input contains data for all positions.<br />(4) <code>valid-snps</code>: Use the number of SNPs only. This might overestimate the metric, but can be useful when the data only consists of SNPs.<br />(5) <code>sum</code>: Simply report the sum of the per-site values, with no averaging applied to it. This can be used to apply custom averaging later.<br />(6) <code>provided-loci</code>: Use the exact loci provided via <code>--window-average-loci-bed</code> or <code>--window-average-loci-fasta</code> to determine the denominator for the window averaging, by counting all positions set in this mask in the given window.</dd>
<dt><code>--window-average-loci-bed</code></dt><dd><code>TEXT:FILE Needs: --window-average-policy Excludes: --window-average-loci-fasta</code><br />Genomic positions to use for <code>--window-average-policy provided-loci</code>, as a BED file. The regions listed in the BED file are counted towards the window average denominator.<br />This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work.</dd>
<dt><code>--window-average-loci-bed-invert</code></dt><dd><code>FLAG  Needs: --window-average-loci-bed</code><br />When using <code>--window-average-loci-bed</code>, invert the set of loci. When this flag is set, the loci that are not set are used for the denominator. Needs one of <code>--reference-genome-fasta</code>, <code>--reference-genome-dict</code>, <code>--reference-genome-fai</code> to determine chromosome lengths.</dd>
<dt><code>--window-average-loci-fasta</code></dt><dd><code>TEXT:FILE Needs: --window-average-policy Excludes: --window-average-loci-bed</code><br />Genomic positions to use for <code>--window-average-policy provided-loci</code>, as a FASTA-like mask file (such as used by vcftools).<br />The file contains a sequence of integer digits <code>[0-9]</code>, one for each position on the chromosomes, which specify if the position should be counted towards the window denominator. Any positions with digits above the <code>--window-average-loci-fasta-min</code> value are used. </dd>
<dt><code>--window-average-loci-fasta-min</code></dt><dd><code>UINT:INT in [0 - 9]=0 Needs: --window-average-loci-fasta</code><br />When using <code>--window-average-loci-fasta</code>, set the cutoff threshold for the counted digits. All positions above that value are counted. The default is 0, meaning that only exactly the positons with value 0 will not be counted.</dd>
<dt><code>--window-average-loci-fasta-invert</code></dt><dd><code>FLAG  Needs: --window-average-loci-fasta</code><br />When using <code>--window-average-loci-fasta</code>, invert the set of loci. When it is set, all positions in the FASTA-like file below or equal to the threshold are counted towards the window average denominator.</dd>
</dl>

## Settings

<dl>
<dt><code>--pool-sizes</code></dt><dd><code>TEXT</code><br /><strong>Required.</strong> Pool sizes for all samples that are used (not filtered out). These are the number of haploids, so 100 diploid individuals correspond to a pool size of 200. Either <br />(1) a single pool size that is used for all samples, specified on the command line, or <br />(2) a path to a file that contains a comma- or tab-separated list of sample names and pool sizes, with one name/size pair per line, in any order of lines.</dd>
<dt><code>--tajima-d-denominator-policy</code></dt><dd><code>TEXT:{empirical-min-read-depth,provided-min-read-depth,popoolation-bugs,pool-size,uncorrected}=empirical-min-read-depth</code><br />Estimator for the expected number of distinct individuals sequenced in the denominator of the Achaz (2008) correction of Tajima's D, following its adaptation by PoPoolation. With pool seq data, there is no simple way to obtain a statistic that is numerically comparable to the classic Tajima's D with individual data. Hence, all of the below are simplicications that introduce some bias.<br />(1) <code>empirical-min-read-depth</code>: Use the lowest empirical read depth found in each window, and the pool size, to compute the expected number of individuals sequenced. This is a conservative estimator that we recommend by default.<br />(2) <code>provided-min-read-depth</code>: Same as (1), but use the user-provided <code>--filter-sample-min-read-depth</code> instead of the empirical minum read depth. This is what PoPoolation uses.<br />(3) <code>popoolation-bugs</code>: Same as (2), but additionally re-introduce their bugs. We offer this for comparability with PoPoolation.<br />(4) <code>pool-size</code>: Directly use the pool size as an estimate of the number of individuals, instead of computing the expected value. This assumes the number of individuals sequenced to be equal to the pool size, and is good under high read depths.<br />(5) <code>uncorrected</code>: The Achaz correction is not applied, so that the result is simply Theta Pi minus Theta Watterson. Hence, magnitudes of values are not comparable to classic Tajima's D. Still, using their sign, and comparing them across windows can be useful.</dd>
<dt><code>--no-theta-pi</code></dt><dd><code>FLAG</code><br />Do not compute or output Theta Pi. Note that if Tajima's D is computed, we also need to compute the two thetas, but will then not print them in the output.</dd>
<dt><code>--no-theta-watterson</code></dt><dd><code>FLAG</code><br />Do not compute or output Theta Watterson. Note that if Tajima's D is computed, we also need to compute the two thetas, but will then not print them in the output.</dd>
<dt><code>--no-tajima-d</code></dt><dd><code>FLAG</code><br />Do not compute Tajmias' D.</dd>
<dt><code>--no-extra-columns</code></dt><dd><code>FLAG</code><br />Do not output the extra columns containing counts for each position and sample pair that summarize the effects of the filtering. Only the window coordinates and the fst values are printed in that case.</dd>
</dl>

## Formatting

<dl>
<dt><code>--separator-char</code></dt><dd><code>TEXT:{comma,tab,space,semicolon}=comma Excludes: --popoolation-format</code><br />Separator char between fields of output tabular data.</dd>
<dt><code>--na-entry</code></dt><dd><code>TEXT=nan Excludes: --popoolation-format</code><br />Set the text to use in the output for n/a and NaN entries (e.g., resulting from positions with no counts, or windows with no variants). This is useful to match formatting expectations of downstream software.</dd>
<dt><code>--popoolation-format</code></dt><dd><code>FLAG  Excludes: --separator-char --na-entry</code><br />If set, instead of writing one output table for all measures and all samples, write the results in separate files for each sample and for each measure of Theta Pi, Theta Watterson, and Tajima's D, following the format of PoPoolation.</dd>
</dl>

## Output

<dl>
<dt><code>--out-dir</code></dt><dd><code>TEXT=.</code><br />Directory to write files to</dd>
<dt><code>--file-prefix</code></dt><dd><code>TEXT</code><br />File prefix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</dd>
<dt><code>--file-suffix</code></dt><dd><code>TEXT</code><br />File suffix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</dd>
<dt><code>--compress</code></dt><dd><code>FLAG</code><br />If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</dd>
</dl>

## Global Options

<dl>
<dt><code>--allow-file-overwriting</code></dt><dd><code>FLAG</code><br />Allow to overwrite existing output files instead of aborting the command. By default, we abort if any output file already exists, to avoid overwriting by mistake.</dd>
<dt><code>--verbose</code></dt><dd><code>FLAG</code><br />Produce more verbose output.</dd>
<dt><code>--threads</code></dt><dd><code>UINT</code><br />Number of threads to use for calculations. If not set, we guess a reasonable number of threads, by looking at the environmental variables (1) <code>OMP_NUM_THREADS</code> (OpenMP) and (2) <code>SLURM_CPUS_PER_TASK</code> (slurm), as well as (3) the hardware concurrency (number of CPU cores), taking hyperthreads into account, in the given order of precedence.</dd>
<dt><code>--log-file</code></dt><dd><code>TEXT</code><br />Write all output to a log file, in addition to standard output to the terminal.</dd>
</dl>


# Citation

When using this method, please do not forget to cite

> Lucas Czech, Jeffrey Spence, Moises Exposito-Alonso.
> **grenedalf: population genetic statistics for the next generation of pool sequencing.**
> *Bioinformatics*, vol. 40, no. 8, 2024.
> doi:[10.1093/bioinformatics/btae508](https://doi.org/10.1093/bioinformatics/btae508)

> Robert Kofler, Pablo Orozco-terWengel, Nicola De Maio, Ram Vinay Pandey, Viola Nolte, Andreas Futschik, Carolin Kosiol, Christian Schlötterer.
> **PoPoolation: A Toolbox for Population Genetic Analysis of Next Generation Sequencing Data from Pooled Individuals.**
> *PLoS ONE*, vol. 6, no. 1, 2011.
> doi:[10.1371/journal.pone.0015925](https://doi.org/10.1371/journal.pone.0015925)
