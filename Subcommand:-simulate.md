Create a file with simulated random frequency data.

Usage: `grenedalf simulate [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Settings</th></tr></thead>
<tbody>
<tr><td><code>--format</code></td><td> <code>TEXT:{pileup,sync}=pileup</code><br> Select the output file format, either (m)pileup, or PoPollation2 sync.</td></tr>
<tr><td><code>--random-seed</code></td><td> <code>UINT=0</code><br> Set the random seed for generating values, which allows reproducible results. If not provided, the system clock is used to obtain a random seed.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Samples</th></tr></thead>
<tbody>
<tr><td><code>--coverages</code></td><td><strong>Required.</strong> <code>TEXT</code><br> Coverages of the samples to simulate, as a comma- or tab-separated list. The coverage of each sample is used at the total count per position to randomly distribute across nucleotides. Per sample, the list can either contain a single number, which will be used as the coverage for that sample at each position, or it can be two numbers separated by a slash, which will be used as min/max to generate random coverage at each position. The length of this list is also used to determine the number of samples to simulate.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Genome</th></tr></thead>
<tbody>
<tr><td><code>--chromosome</code></td><td> <code>TEXT=A</code><br> Name of the chromosome. This is simply used as the first column in the output file. At the moment, only one chromosome is supported.</td></tr>
<tr><td><code>--mutation-rate</code></td><td> <code>FLOAT:(FLOAT in [0 - 1]) AND (POSITIVE)=1e-08 Excludes: --mutation-count</code><br> Mutation rate to simulate. This rate times the <code>--length</code> is used as the number of mutations to generate in total (which can alternatively be directly provided via <code>--mutation-count</code>).</td></tr>
<tr><td><code>--mutation-count</code></td><td> <code>UINT=0 Excludes: --mutation-rate</code><br> Number of mutations to simulate in total across the chromosome, spread across the <code>--length</code>.</td></tr>
<tr><td><code>--length</code></td><td><strong>Required.</strong> <code>UINT=0</code><br> Total length of the chromosome to simulate. Mutations are spread across this length.</td></tr>
<tr><td><code>--omit-invariant-positions</code></td><td> If set, only write the mutated positions in the output file. Note that these are not standard (m)pileup or sync files any more; still this option might be useful.</td></tr>
</tbody>
<tr height=30px></tr>
<thead><tr><th colspan="2" align="left">Pileup</th></tr></thead>
<tbody>
<tr><td><code>--with-quality-scores</code></td><td> If set, phred-scaled quality scores are written when simulating an (m)pileup file, using the <code>--min-phred-score</code> and <code>--max-phred-score</code> settings. Ignored otherwise.</td></tr>
<tr><td><code>--min-phred-score</code></td><td> <code>UINT:UINT in [0 - 90]=10</code><br> Minimum phred score to use when simulating an (m)pileup file. Ignored otherwise.</td></tr>
<tr><td><code>--max-phred-score</code></td><td> <code>UINT:UINT in [0 - 90]=40</code><br> Maximum phred score to use when simulating an (m)pileup file. Ignored otherwise.</td></tr>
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
