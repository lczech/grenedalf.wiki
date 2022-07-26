Compute the pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D, following the PoPoolation approach, for each sample, in windows along the genome.

Usage: `grenedalf diversity [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input SAM/BAM/CRAM</th></tr></thead>
<tbody>
<tr><td><code>--sam-path</code></td><td> <code>TEXT:PATH(existing)=[] ...</code><br> List of sam/bam/cram files or directories to process. For directories, only files with the extension <code>.sam[.gz]|.bam|.cram</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</td></tr>
<tr><td><code>--sam-min-map-qual</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br> Minimum phred-scaled mapping quality score [0-90] for a read in sam/bam/cram files to be considered. Any read that is below the given value of mapping quality will be completely discarded, and its bases not taken into account. Default is 0, meaning no filtering by base quality.</td></tr>
<tr><td><code>--sam-min-base-qual</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --sam-path</code><br> Minimum phred-scaled quality score [0-90] for a base in sam/bam/cram files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by base quality.</td></tr>
<tr><td><code>--sam-split-by-rg</code></td><td> <code>Needs: --sam-path</code><br> Instead of considering the whole sam/bam/cram file as one large colletion of reads, use the <code>@RG</code> read group tag to split reads. Each read group is then considered a sample. Reads with an invalid (not in the header) read group tag or without a tag are ignored.</td></tr>
<tr><td><code>--sam-flags-include-all</code></td><td> <code>Needs: --sam-path</code><br> Only use reads with all bits in the given value present in the FLAG field of the read. This is equivalent to the <code>-f</code> / <code>--require-flags</code> setting in <code>samtools view</code>. The value can be specified in hex by beginning with <code>0x</code> (i.e., <code>/^0x[0-9A-F]+/</code>), in octal by beginning with <code>0</code> (i.e., <code>/^0[0-7]+/</code>), as a decimal number not beginning with '0', or as a comma-, plus-, space-, or vertiacal-bar-separated list of flag names. We are more lenient in parsing flag names then <code>samtools</code>, and allow different capitalization and delimiteres such as dashes and underscores in the flag names as well.</td></tr>
<tr><td><code>--sam-flags-include-any</code></td><td> <code>Needs: --sam-path</code><br> Only use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>--rf</code> / <code>--incl-flags</code> / <code>--include-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</td></tr>
<tr><td><code>--sam-flags-exclude-all</code></td><td> <code>Needs: --sam-path</code><br> Do not use reads with all bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-G</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</td></tr>
<tr><td><code>--sam-flags-exclude-any</code></td><td> <code>Needs: --sam-path</code><br> Do not use reads with any bits set in the given value present in the FLAG field of the read. This is equivalent to the <code>-F</code> / <code>--excl-flags</code> / <code>--exclude-flags</code> setting in <code>samtools view</code>. See <code>--sam-flags-include-all</code> above for how to specify the value.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input (m)pileup</th></tr></thead>
<tbody>
<tr><td><code>--pileup-path</code></td><td> <code>TEXT:PATH(existing)=[] ...</code><br> List of (m)pileup files or directories to process. For directories, only files with the extension <code>.(plp|mplp|pileup|mpileup)[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</td></tr>
<tr><td><code>--pileup-min-base-qual</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --pileup-path</code><br> Minimum phred quality score [0-90] for a base in (m)pileup files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by phred quality score.</td></tr>
<tr><td><code>--pileup-quality-encoding</code></td><td> <code>TEXT:{sanger,illumina-1.3,illumina-1.5,illumina-1.8,solexa}=sanger Needs: --pileup-path</code><br> Encoding of the quality scores of the bases in (m)pileup files, when using --pileup-min-base-qual. Default is <code>"sanger"</code>, which seems to be the most common these days. Both <code>"sanger"</code> and <code>"illumina-1.8"</code> are identical and use an ASCII offset of 33, while <code>"illumina-1.3"</code> and <code>"illumina-1.5"</code> are identical with an ASCII offset of 64 (we provide different names for completeness). Lastly, <code>"solexa"</code> has an offset of 64, but uses a different equation (not phred score) for the encoding.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input sync</th></tr></thead>
<tbody>
<tr><td><code>--sync-path</code></td><td> <code>TEXT:PATH(existing)=[] ...</code><br> List of sync (as specified by PoPoolation2) files or directories to process. For directories, only files with the extension <code>.sync[.gz]</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input VCF</th></tr></thead>
<tbody>
<tr><td><code>--vcf-path</code></td><td> <code>TEXT:PATH(existing)=[] ...</code><br> List of vcf/bcf files or directories to process. For directories, only files with the extension <code>.vcf[.gz]|.bcf</code> are processed. To input more than one file or directory, either separate them with spaces, or provide this option multiple times. This expects that the input file has the per-sample VCF FORMAT field <code>AD</code> (alleleic depth) given, containing the counts of the reference and alternative base. This assumes that the data that was used to create the VCF file was actually a pool of individuals (e.g., from pool sequencing) for each sample (column) of the VCF file. We then interpret the <code>AD</code> field as the allele counts of each pool of individuals.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input Settings</th></tr></thead>
<tbody>
<tr><td><code>--multi-file-locus-set</code></td><td> <code>TEXT:{union,intersection}=union</code><br> When multiple input files are provided, select whether the union of all their loci is used, or their intersection. For their union, input files that do not have data at a particular locus are considered to have zero counts at every base at that locus. Note that we allow to use multiple input files even with different file types.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Sample Names</th></tr></thead>
<tbody>
<tr><td><code>--sample-name-list</code></td><td> <code>TEXT Excludes: --sample-name-prefix</code><br> Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, sample names can here be provided as either (1) a comma- or tab-separated list, or (2) as a file with one sample name per line, in the same order as samples are in the actual input file. We then use these names in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. If not provided, we simply use numbers 1..n as sample names for these files types. Note that this option can only be used if a single file is given as input. Alternatively, use <code>--sample-name-prefix</code> to provide a prefix for this sample numbering.</td></tr>
<tr><td><code>--sample-name-prefix</code></td><td> <code>TEXT Excludes: --sample-name-list</code><br> Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, this prefix followed by indices 1..n can be used instead to provide unique names per sample that we use in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. For example, use "Sample_" as a prefix. If not provided, we simply use numbers 1..n as sample names for these files types. This prefix also works if multiple files are given as input. Alternatively, use <code>--sample-name-list</code> to directly provide a list of sample names.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Filtering</th></tr></thead>
<tbody>
<tr><td><code>--filter-region</code></td><td> <code>TEXT=[] ...</code><br> Genomic region to filter for, in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", or "chr:start..end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-list</code></td><td> <code>TEXT:FILE=[] ...</code><br> Genomic regions to filter for, as a file with one region per line, either in the format "chr" (for whole chromosomes), "chr:position", "chr:start-end", "chr:start..end", or tab- or space-delimited "chr position" or "chr start end". Positions are 1-based and inclusive (closed intervals). The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-bed</code></td><td> <code>TEXT:FILE=[] ...</code><br> Genomic regions to filter for, as a BED file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position; simply using columns extracted from other file formats (such as vcf or gff) will not work. The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-gff</code></td><td> <code>TEXT:FILE=[] ...</code><br> Genomic regions to filter for, as a GFF2/GFF3/GTF file. This only uses the chromosome, as well as start and end information per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-map-bim</code></td><td> <code>TEXT:FILE=[] ...</code><br> Genomic regions to filter for, as a MAP or BIM file as used in PLINK. This only uses the chromosome and coordinate per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-vcf</code></td><td> <code>TEXT:FILE=[] ...</code><br> Genomic regions to filter for, as a VCF/BCF file (such as a known-variants file). This only uses the chromosome and position per line, and ignores everything else in the file. The option can be provided multiple times, see also <code>--filter-region-set</code>.</td></tr>
<tr><td><code>--filter-region-set</code></td><td> <code>TEXT:{union,intersection}=union</code><br> If multiple genomic region filters are set, decide on how to combine the loci of these filters.</td></tr>
<tr><td><code>--filter-samples-include</code></td><td> <code>TEXT Excludes: --filter-samples-exclude</code><br> Sample names to include (all other samples are excluded); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names. Note that this option can only be used if a single file is given as input.</td></tr>
<tr><td><code>--filter-samples-exclude</code></td><td> <code>TEXT Excludes: --filter-samples-include</code><br> Sample names to exclude (all other samples are included); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names. Note that this option can only be used if a single file is given as input.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Window</th></tr></thead>
<tbody>
<tr><td><code>--window-width</code></td><td><strong>Required.</strong> <code>UINT=0</code><br> Width of each window along the chromosome.</td></tr>
<tr><td><code>--window-stride</code></td><td> <code>UINT=0</code><br> Stride between windows along the chromosome, that is how far to move to get to the next window. If set to 0 (default), this is set to the same value as the <code>--window-width</code>.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--pool-sizes</code></td><td><strong>Required.</strong> <code>TEXT</code><br> Pool sizes for all samples that are used (not filtered out). Either (1) a single pool size that is used for all samples, (2) a comma- or tab-separated list of pool sizes in the same order as the samples in the input file (including samples that will be filtered out), (3) a path to a file with one pool size per line, in the same order as the samples in the input file (that is, same as (2), but in a file instead of on the command line), or (4) a path to a file that contains a comma- or tab-separated list of sample names and pool sizes, with one name/size pair per line, in any order of lines.</td></tr>
<tr><td><code>--measure</code></td><td> <code>TEXT:{all,theta-pi,theta-watterson,tajimas-d}=all</code><br> Diversity measure to compute.</td></tr>
<tr><td><code>--min-allele-count</code></td><td> <code>UINT=2</code><br> Minimum allele count of the minor allele. Used for the identification of SNPs.</td></tr>
<tr><td><code>--min-coverage</code></td><td> <code>UINT=4</code><br> Minimum coverage of a site. Sites with a lower coverage will not be considered for SNP identification and coverage estimation.</td></tr>
<tr><td><code>--max-coverage</code></td><td> <code>UINT=1000000</code><br> Maximum coverage used for SNP identification. Coverage in ALL populations has to be lower or equal to this threshold, otherwise no SNP will be called.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Formatting</th></tr></thead>
<tbody>
<tr><td><code>--separator-char</code></td><td> <code>TEXT:{comma,tab,space,semicolon}=tab Excludes: --popoolation-format</code><br> Separator char between fields of output tabular data.</td></tr>
<tr><td><code>--na-entry</code></td><td> <code>TEXT=NA Excludes: --popoolation-format</code><br> Set the text to use in the output for n/a and NaN entries (e.g., resulting from positions with no counts, or windows with no variants). This is useful to match formatting expectations of downstream software.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Compatibility</th></tr></thead>
<tbody>
<tr><td><code>--popoolation-corrected-tajimas-d</code></td><td> If set, use the pool-sequencing correction term for Tajima's D as implemented in PoPoolation <=1.2.2, which contains two major bugs that alter numerical results. We here offer to imitate these bugs for comparability with PoPoolation.</td></tr>
<tr><td><code>--popoolation-format</code></td><td> <code>Excludes: --separator-char --na-entry</code><br> If set, instead of writing one output table for all measures and all samples, write the results in separate files for each sample and for each measure of Theta Pi, Theta Watterson, and Tajima's D, following the format of PoPoolation.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files. Most grenedalf commands use the command name as the base name for file output. This option amends the base name, to distinguish runs with different data.</td></tr>
<tr><td><code>--compress</code></td><td> If set, compress the output files using gzip. Output file extensions are automatically extended by <code>.gz</code>.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Global Options</th></tr></thead>
<tbody>
<tr><td><code>--allow-file-overwriting</code></td><td> Allow to overwrite existing output files instead of aborting the command.</td></tr>
<tr><td><code>--verbose</code></td><td> Produce more verbose output.</td></tr>
<tr><td><code>--threads</code></td><td> <code>UINT</code><br> Number of threads to use for calculations.</td></tr>
<tr><td><code>--log-file</code></td><td> <code>TEXT</code><br> Write all output to a log file, in addition to standard output to the terminal.</td></tr>
</tbody>
</table>


## Citation

When using this method, please do not forget to cite

> Lucas Czech, Moises Exposito-Alonso.
> **Grenedalf: Genome Analyses of Differential Allele Frequencies.**
> *Manuscript in preparation*, 2021.
> doi:[](https://doi.org/)

> Robert Kofler, Pablo Orozco-terWengel, Nicola De Maio, Ram Vinay Pandey, Viola Nolte, Andreas Futschik, Carolin Kosiol, Christian Schlötterer.
> **PoPoolation: A Toolbox for Population Genetic Analysis of Next Generation Sequencing Data from Pooled Individuals.**
> *PLoS ONE*, vol. 6, no. 1, 2011.
> doi:[10.1371/journal.pone.0015925](https://doi.org/10.1371/journal.pone.0015925)
