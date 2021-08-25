grenedalf is a collection of commands for working with population genetic data.

Many commands in grenedalf are re-implementations of commands of the
[PoPoolation](https://sourceforge.net/projects/popoolation/) and
[PoPoolation2](https://sourceforge.net/projects/popoolation2/) tools.
However, being written in C++, grenedalf is much faster and needs less memory for most of the tasks.

## Command Line Interface

grenedalf is used via its command line interface, with commands for each task.
The commands have the general structure:
<!-- grenedalf <module> <subcommand> <options> -->

    grenedalf <command> [options]

### Commands:

| Command  | Description |
| ----------- | ----------- |
| [afs-heatmap](../wiki/Subcommand:-afs-heatmap) | Create a per-window heatmap of the allele frequency spectrum along the genome. |
| [citation](../wiki/Subcommand:-citation) | Print references to be cited when using grenedalf. |
| [diversity](../wiki/Subcommand:-diversity) | Compute the pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D, following the PoPoolation approach, for each sample, in windows along the genome. |
| [frequency](../wiki/Subcommand:-frequency) | Create a table with per-sample and/or total base counts and frequencies at each position in the genome. |
| [fst](../wiki/Subcommand:-fst) | Compute F_ST in windows or at individual positions along the genome. |
| [license](../wiki/Subcommand:-license) | Show the license of grenedalf. |
| [simulate](../wiki/Subcommand:-simulate) | Create a file with simulated random frequency data. |
| [sync-file](../wiki/Subcommand:-sync-file) | Create a PoPoolation2 sync file that lists per-sample base counts at each position in the genome. |
| [version](../wiki/Subcommand:-version) | Extended version information about grenedalf. |

