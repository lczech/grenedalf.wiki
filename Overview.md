Most of the options are listed in the same order in which they are applied. That way, the list of options can be read top to bottom, to see what is happening to the flow of data at each point. We here walk through the options in that order as well.

The general flow of data is as follows:

![Data Flow.](https://github.com/lczech/grenedalf/blob/master/doc/png/dataflow.png?raw=true)

That is, we start with the given input files, see [Input formats](../wiki/Input-formats). All input is read per position along the genome, and converted into a common data structure, which we named a (potential) Variant. It stores the chromosome and position, as well as the reference base and potentially the alternative base at the position. Then, for each sample (pooled population) of the input, we store the counts of all four nucleotides (`ACGT`), as well as counts for "any" and "deletion". This structure is very similar to the `sync` file format, see [Input formats: sync](../wiki/Input-formats#sync). If multiple files are provided as input, their data at a given position in the genome is simple added as different samples to the same Variant.

In other words, our internal data representation consists of six counts (integer numbers), for `ACGTND`, as shown above. All input formats are converted to this, for instance by counting the number of bases at the given position. All downstream steps, such as the [Filtering](../wiki/Filtering) work on that data. See there also for an explanation of how we identify SNPs from these counts.
