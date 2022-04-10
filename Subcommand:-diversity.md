Compute the pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D, following the PoPoolation approach, for each sample, in windows along the genome.

Usage: `grenedalf diversity [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input SAM/BAM/CRAM</th></tr></thead>
<tbody>
<tr><td><code>--sam-file</code></td><td> <code>TEXT:FILE Excludes: --pileup-file --sync-file --vcf-file</code><br> Path to a sam/bam/cram file.</td></tr>
<tr><td><code>--min-map-qual</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --sam-file</code><br> Minimum phred-scaled mapping quality score [0-90] for a read in sam/bam/cram files to be considered. Any read that is below the given value of mapping quality will be completely discarded, and its bases not taken into account. Default is 0, meaning no filtering by base quality qual.</td></tr>
<tr><td><code>--min-base-qual</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --sam-file</code><br> Minimum phred-scaled quality score [0-90] for a base in sam/bam/cram files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by base quality qual.</td></tr>
<tr><td><code>--split-by-rg</code></td><td> <code>Needs: --sam-file</code><br> Instead of considering the whole sam/bam/cram file as one large colletion of reads, use the <code>@RG</code> read group tag to split reads. Each read group is then considered a sample. Reads with an invalid (not in the header) read group tag or without a tag are ignored.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input (m)pileup</th></tr></thead>
<tbody>
<tr><td><code>--pileup-file</code></td><td> <code>TEXT:FILE Excludes: --sam-file --sync-file --vcf-file</code><br> Path to an (m)pileup file.</td></tr>
<tr><td><code>--quality-encoding</code></td><td> <code>TEXT:{sanger,illumina-1.3,illumina-1.5,illumina-1.8,solexa}=sanger Needs: --pileup-file</code><br> Encoding of the quality scores of the bases in (m)pileup files. Default is <code>"sanger"</code>, which seems to be the most common these days. Both <code>"sanger"</code> and <code>"illumina-1.8"</code> are identical and use an ASCII offset of 33, while <code>"illumina-1.3"</code> and <code>"illumina-1.5"</code> are identical with an ASCII offset of 64 (we provide different names for completeness). Lastly, <code>"solexa"</code> has an offset of 64, but uses a different equation (not phred score) for the encoding.</td></tr>
<tr><td><code>--min-phred-score</code></td><td> <code>UINT:UINT in [0 - 90]=0 Needs: --pileup-file</code><br> Minimum phred quality score [0-90] for a base in (m)pileup files to be considered. Bases below this are ignored when computing allele frequencies. Default is 0, meaning no filtering by phred quality score.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input sync</th></tr></thead>
<tbody>
<tr><td><code>--sync-file</code></td><td> <code>TEXT:FILE Excludes: --sam-file --pileup-file --vcf-file</code><br> Path to a sync file, as specified by PoPoolation2.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Input VCF</th></tr></thead>
<tbody>
<tr><td><code>--vcf-file</code></td><td> <code>TEXT:FILE Excludes: --sam-file --pileup-file --sync-file</code><br> Path to a VCF file with per-sample <code>AD</code> (alleleic depth) fields. This assumes that the data that was used to create the VCF file was actually a pool of individuals (e.g., from pool sequencing) for each sample (column) of the VCF file. This expects that the VCF FORMAT field <code>AD</code> is given and contains the counts of the  reference and alternative base, which in this context can be interpreted as describing the allele frequencines of each pool of individuals.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left"></th></tr></thead>
<tbody>
<tr><td><code></code></td><td> <code>UINT=4096</code><br> Size of the buffer block that is used for the multithreaded file parsing in the background. This option is an optimization feature that can be experiment with for larger datasets.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">General Input</th></tr></thead>
<tbody>
<tr><td><code>--sample-name-list</code></td><td> <code>TEXT Excludes: --sample-name-prefix</code><br> Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, sample names can here be provided as either (1) a comma- or tab-separated list, or (2) as a file with one sample name per line, in the same order as samples are in the actual input file. We then use these names in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. If not provided, we simply use numbers 1..n as sample names for these files types. Alternatively, use <code>--sample-name-prefix</code> to provide a prefix for this sample numbering.</td></tr>
<tr><td><code>--sample-name-prefix</code></td><td> <code>TEXT Excludes: --sample-name-list</code><br> Some file types do not contain sample names, such as (m)pileup or sync files. For such file types, this prefix followed by indices 1..n can be used instead to provide unique names per sample that we use in the output and the <code>--filter-samples-include</code> and <code>--filter-samples-exclude</code> options. For example, use "Sample_" as a prefix. If not provided, we simply use numbers 1..n as sample names for these files types. Alternatively, use <code>--sample-name-list</code> to directly provide a list of sample names.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Filtering</th></tr></thead>
<tbody>
<tr><td><code>--filter-region</code></td><td> <code>TEXT</code><br> Genomic region to filter for, in the format "chr", "chr:position", "chr:start-end", or "chr:start..end".</td></tr>
<tr><td><code>--filter-region-bed</code></td><td> <code>TEXT:FILE</code><br> Genomic regions to filter for, as a BED file. In its simplest form, this file may contain a list of regions, one per line, with tab-separated chromosome and start and end positions. Note that BED uses 0-based positions, and a half-open <code>[)</code> interval for the end position.</td></tr>
<tr><td><code>--filter-samples-include</code></td><td> <code>TEXT Excludes: --filter-samples-exclude</code><br> Sample names to include (all other samples are excluded); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names.</td></tr>
<tr><td><code>--filter-samples-exclude</code></td><td> <code>TEXT Excludes: --filter-samples-include</code><br> Sample names to exclude (all other samples are included); either (1) a comma- or tab-separated list, or (2) a file with one sample name per line. If no sample filter is provided, all samples in the input file are used. The option considers <code>--sample-name-list</code> or <code>--sample-name-prefix</code> for file types that do not contain sample names.</td></tr>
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
