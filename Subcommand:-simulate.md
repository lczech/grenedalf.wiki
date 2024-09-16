<table border="0">
<tr>
<td width="441" valign="top">

**Synopsis:** Create a file with simulated random frequency data.

**Usage:** `grenedalf simulate [options]`

**Required options:**

  * `--read-depths`
  * `--length`

Documentation for grenedalf v0.6.2

</td>
<td width="441" valign="top">

**Table of contents:**

  * [Options](#options)
      * [Settings](#settings)
      * [Samples](#samples)
      * [Genome](#genome)
      * [Pileup](#pileup)
      * [Output](#output)
      * [Global Options](#global-options)
  * [Citation](#citation)

</td>
</tr>
</table>

# Options

## Settings

<dl>
<dt><code>--format</code></dt><dd><code>TEXT:{pileup,sync}=pileup</code><br />Select the output file format, either (m)pileup, or PoPoolation2 sync.</dd>
<dt><code>--random-seed</code></dt><dd><code>UINT=0</code><br />Set the random seed for generating values, which allows reproducible results. If not provided, the system clock is used to obtain a random seed.</dd>
</dl>

## Samples

<dl>
<dt><code>--read-depths</code></dt><dd><code>TEXT</code><br /><strong>Required.</strong> Read depths of the samples to simulate, as a comma- or tab-separated list. The read depth of each sample is used at the total count per position to randomly distribute across nucleotides. Per sample, the list can either contain a single number, which will be used as the read depth for that sample at each position, or it can be two numbers separated by a slash, which will be used as min/max to generate random read depth at each position. The length of this list is also used to determine the number of samples to simulate.</dd>
</dl>

## Genome

<dl>
<dt><code>--chromosome</code></dt><dd><code>TEXT=A</code><br />Name of the chromosome. This is simply used as the first column in the output file. At the moment, only one chromosome is supported.</dd>
<dt><code>--mutation-rate</code></dt><dd><code>FLOAT:(FLOAT in [0 - 1]) AND (POSITIVE)=1e-08 Excludes: --mutation-count</code><br />Mutation rate to simulate. This rate times the <code>--length</code> is used as the number of mutations to generate in total (which can alternatively be directly provided via <code>--mutation-count</code>).</dd>
<dt><code>--mutation-count</code></dt><dd><code>UINT=0 Excludes: --mutation-rate</code><br />Number of mutations to simulate in total across the chromosome, spread across the <code>--length</code>.</dd>
<dt><code>--length</code></dt><dd><code>UINT=0</code><br /><strong>Required.</strong> Total length of the chromosome to simulate. Mutations are spread across this length.</dd>
<dt><code>--omit-invariant-positions</code></dt><dd><code>FLAG</code><br />If set, only write the mutated positions in the output file. Note that these are not standard (m)pileup or sync files any more; still this option might be useful.</dd>
</dl>

## Pileup

<dl>
<dt><code>--with-quality-scores</code></dt><dd><code>FLAG</code><br />If set, phred-scaled quality scores are written when simulating an (m)pileup file, using the <code>--min-phred-score</code> and <code>--max-phred-score</code> settings. Ignored otherwise.</dd>
<dt><code>--min-phred-score</code></dt><dd><code>UINT:UINT in [0 - 90]=10</code><br />Minimum phred score to use when simulating an (m)pileup file. Ignored otherwise.</dd>
<dt><code>--max-phred-score</code></dt><dd><code>UINT:UINT in [0 - 90]=40</code><br />Maximum phred score to use when simulating an (m)pileup file. Ignored otherwise.</dd>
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
