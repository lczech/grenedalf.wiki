Create a table with per-sample base counts and frequencies at each position in the genome.

Usage: `grenedalf frequency [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Input</th></tr></thead>
<tbody>
<tr><td><code>--pileup-file</code></td><td> <code>TEXT:FILE Excludes: --vcf-file</code><br> Path to a (m)pileup file.</td></tr>
<tr><td><code>--pileup-sample-prefix</code></td><td> <code>TEXT=Sample_ Needs: --pileup-file</code><br> Pileup files do not contain sample names. This prefix followed by indices 1..n is used to obtain unique names per sample that we use in the output.</td></tr>
<tr><td><code>--vcf-file</code></td><td> <code>TEXT:FILE Excludes: --pileup-file</code><br> Path to a VCF file.</td></tr>
<tr><td><code>--region</code></td><td> <code>TEXT</code><br> Genomic region to filter for, in the format "chr", "chr:position", or "chr:start-end". If not provided, the whole input file is used.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--write-coverage</code></td><td> <code>Excludes: --write-all</code><br> If set, write a column 'COV' per sample containing the coverage (sum of REF and ALT) counts.</td></tr>
<tr><td><code>--write-frequency</code></td><td> <code>Excludes: --write-all</code><br> If set, write a column 'FREQ' per sample containing the frequency, computed as REF/(REF+ALT) counts.</td></tr>
<tr><td><code>--write-counts</code></td><td> <code>Excludes: --write-all</code><br> If set, write columns 'REF_CNT' and 'ALT_CNT' per sample containing the REF and ALT counts.</td></tr>
<tr><td><code>--write-all</code></td><td> <code>Excludes: --write-coverage --write-frequency --write-counts</code><br> If set, write all the above columns (COV, FREQ, REF_CNT, ALT_CNT).</td></tr>
<tr><td><code>--na-entry</code></td><td> <code>TEXT=NA</code><br> Set the text to use for n/a entries (such as frequencies of positions with zero counts). This is useful to match expectations of downstream software.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Output</th></tr></thead>
<tbody>
<tr><td><code>--out-dir</code></td><td> <code>TEXT=.</code><br> Directory to write files to</td></tr>
<tr><td><code>--file-prefix</code></td><td> <code>TEXT</code><br> File prefix for output files</td></tr>
<tr><td><code>--file-suffix</code></td><td> <code>TEXT</code><br> File suffix for output files</td></tr>
<tr><td><code>--compress</code></td><td> If set, compress the output files using gzip. Output file extensions are automatically extended by `.gz`.</td></tr>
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
