<style>
</style>

Create a file with simulated random frequency data.

Usage: `grenedalf simulate --coverages TEXT --length UINT [other options]`

# Options

## Settings

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--format</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{pileup,sync}=pileup</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Select the output file format, either (m)pileup, or PoPollation2 sync.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--random-seed</code> &nbsp;&nbsp;&nbsp;<code>UINT=0</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Set the random seed for generating values, which allows reproducible results. If not provided, the system clock is used to obtain a random seed.</dd>
</dl>

## Samples

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--coverages</code> &nbsp;&nbsp;&nbsp;<code>TEXT</code><br></dt>
<dd style="margin: 10px 0 20px 1em"><strong>Required.</strong> Coverages of the samples to simulate, as a comma- or tab-separated list. The coverage of each sample is used at the total count per position to randomly distribute across nucleotides. Per sample, the list can either contain a single number, which will be used as the coverage for that sample at each position, or it can be two numbers separated by a slash, which will be used as min/max to generate random coverage at each position. The length of this list is also used to determine the number of samples to simulate.</dd>
</dl>

## Genome

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--chromosome</code> &nbsp;&nbsp;&nbsp;<code>TEXT=A</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Name of the chromosome. This is simply used as the first column in the output file. At the moment, only one chromosome is supported.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--mutation-rate</code> &nbsp;&nbsp;&nbsp;<code>FLOAT:(FLOAT in [0 - 1]) AND (POSITIVE)=1e-08 Excludes: --mutation-count</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Mutation rate to simulate. This rate times the <code>--length</code> is used as the number of mutations to generate in total (which can alternatively be directly provided via <code>--mutation-count</code>).</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--mutation-count</code> &nbsp;&nbsp;&nbsp;<code>UINT=0 Excludes: --mutation-rate</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Number of mutations to simulate in total across the chromosome, spread across the <code>--length</code>.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--length</code> &nbsp;&nbsp;&nbsp;<code>UINT=0</code><br></dt>
<dd style="margin: 10px 0 20px 1em"><strong>Required.</strong> Total length of the chromosome to simulate. Mutations are spread across this length.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--omit-invariant-positions</code></dt>
<dd style="margin: 10px 0 20px 1em">If set, only write the mutated positions in the output file. Note that these are not standard (m)pileup or sync files any more; still this option might be useful.</dd>
</dl>

## Pileup

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--with-quality-scores</code></dt>
<dd style="margin: 10px 0 20px 1em">If set, phred-scaled quality scores are written when simulating an (m)pileup file, using the <code>--min-phred-score</code> and <code>--max-phred-score</code> settings. Ignored otherwise.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--min-phred-score</code> &nbsp;&nbsp;&nbsp;<code>UINT:UINT in [0 - 90]=10</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Minimum phred score to use when simulating an (m)pileup file. Ignored otherwise.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--max-phred-score</code> &nbsp;&nbsp;&nbsp;<code>UINT:UINT in [0 - 90]=40</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Maximum phred score to use when simulating an (m)pileup file. Ignored otherwise.</dd>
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


# Citation

When using this method, please do not forget to cite

> Lucas Czech, Moises Exposito-Alonso.
> **Grenedalf: Genome Analyses of Differential Allele Frequencies.**
> *Manuscript in preparation*, 2021.
> doi:[](https://doi.org/)
