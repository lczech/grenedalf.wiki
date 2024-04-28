# Overview

Most of the options are listed in the same order in which they are applied. That way, the list of options can be read top to bottom, to see what is happening to the flow of data at each point. We here walk through the options in that order as well.

[Input formats](../wiki/Input-formats)

# Windowing options

Memory requirements: The `sliding`, `queue`, and `regions` window types need to keep data in memory on the order of the window size, to allow for strides smaller than the window size to work in one pass through the data. On the other hand, the `single`, `chromosomes`, and `genome` window types only keep some buffer of data in memory for speed.