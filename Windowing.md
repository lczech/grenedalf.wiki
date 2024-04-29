Many statistics are typically computed within windows along the genome. We offer several window types, which should be sufficient for any type of analysis.

# Sliding interval window

This is the classical approach, where each window has a fixed length of genomic coordinates (positions on the genome). The window width and the stride (how far to move with each window) can be configured as needed. This is hence independent of the actual data - missing data, invariant positions, etc, will simply be part of the windows as they come in the data. 

When a reference genome `fasta`, `dict`, or `fai` file is given, the chromosome lengths from there will be used, so that intervals at the end of chromosomes, where there might be missing data, are still constructed properly. Without such reference, we can not distinguish missing data from the end of the chromosome, and just stop with the windows whenever the data ends.

# Queue window

This is also a sliding window approach, but instead of fixed window lengths along the chromosome, it uses a fixed number of positions in each window. For instance, each window then contains the same number of relevant positions (typically SNPs), independently of how far across these are spread out across the chromosome.

With `x` marking SNPs, and `-` marking either invariant or missing positions, and using a size of 2, we would for instance get the following windows:

     ---x--x---x-xx---x-xx-x--x----x-x-x---x--
     [     ][    ][   ][ ][   ][     ][      ]

Each window contains 2 SNPs, as well as the data from the positions in front of each SNP. The last window then also contains the trail of non-SNP data. This way, each input position is used in exactly one window (at least for the default case where the stride is equal to the count).

Note that the selection of which positions are relevant here (the `x` positions) is done _after_ all numerical filters have been applied. That is, any position that did not pass any of the filters will be considered as not relevant (the `-` positions). Typical statistics (diversity, FST) will then also add a filter for invariant positions, so that only true SNPs remain for these windows. This allows statistics to properly normalize their values per window.

This also means that the window positions along the genome will vary depending on the input. For instance, adding another population sample to the input might introduce new SNP positions that were invariant in the previous samples. In particular when running analyses on multiple samples, it hence makes sense to analyze all of them at once, in order to make sure that the same window boundaries are used for all of them.

# Single positions

This simply treats each position of the input as a "window" of size 1. This is hence equivalent to not using windows at all, and instead compute statistics per position. Depending on the filter settings, this might visit every position in the genome, or only those that have data, or only those that also pass all filter settings.

# Region windows

This is the most flexible approach, where the user defines the windows via some file, typically containing one window position per line (chromosome and start and end position of the window). These regions can be nested or overlapping as needed. The statistics are then computed for each such defined region, which for instance can be genes, LD-blocks, etc, depending on the analysis needs. With this approach, any a-typical use case that is not covered by the other window approaches can be achieved.

# Chromosomes and Genome

These two window types simply treat whole chromosomes, or the whole genome, as large windows. That is, they compute a single value of the statistic either per chromosome, for one value for the whole genome.

# Memory requirements

The `sliding`, `queue`, and `regions` window types need to keep data in memory on the order of the window size, to allow for strides smaller than the window size and overlapping regions to work in one pass through the data. On the other hand, the `single`, `chromosomes`, and `genome` window types only keep some small buffer of data in memory for speed, so that we never exceed typically available memory, even when processing whole genomes for many samples.