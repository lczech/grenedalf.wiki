grenedalf is a collection of commands for working with population genetic data.

Many commands in grenedalf are re-implementations of commands of the
[PoPoolation](https://sourceforge.net/projects/popoolation/) and
[PoPoolation2](https://sourceforge.net/projects/popoolation2/) tools.
However, being written in C++, grenedalf is much faster and needs less memory for most of the tasks.

## General usage

Most of the options are listed in the same order in which they are applied. That way, the list of options can be read top to bottom, to see what is happening to the flow of data at each point. We here walk through the options in that order as well.

  * [Build instructions](../wiki/Build-instructions)
  * [Input formats](../wiki/Input-formats)
  * [Windowing](../wiki/Windowing)

## Command Line Interface

grenedalf is used via its command line interface, with commands for each task.
The commands have the general structure:
<!-- grenedalf <module> <subcommand> <options> -->

    grenedalf <command> [options]

### Commands

| Command  | Description |
| ----------- | ----------- |
| [cathedral-plot](../wiki/Subcommand:-cathedral-plot) | Create a cathedral plot, using the pre-computated cathedral data. |
| [citation](../wiki/Subcommand:-citation) | Print references to be cited when using grenedalf. |
| [diversity](../wiki/Subcommand:-diversity) | Compute pool-sequencing corrected diversity measures Theta Pi, Theta Watterson, and Tajima's D. |
| [frequency](../wiki/Subcommand:-frequency) | Create a table with per-sample and/or total base counts and/or frequencies at positions in the genome. |
| [fst](../wiki/Subcommand:-fst) | Compute pool-sequencing corrected measures of FST. |
| [fst-cathedral](../wiki/Subcommand:-fst-cathedral) | Compute the data for an FST cathedral plot. |
| [license](../wiki/Subcommand:-license) | Show the license of grenedalf. |
| [simulate](../wiki/Subcommand:-simulate) | Create a file with simulated random frequency data. |
| [sync](../wiki/Subcommand:-sync) | Create a sync file that lists per-sample base counts at each position in the genome. |
| [version](../wiki/Subcommand:-version) | Extended version information about grenedalf. |

