grenedalf is a collection of commands for working with population genetic data.

Many commands in grenedalf are re-implementations of commands of the
[PoPoolation](https://sourceforge.net/projects/popoolation/) and
[PoPoolation2](https://sourceforge.net/projects/popoolation2/) tools.
However, being written in C++, grenedalf is much faster and needs less memory for most of the tasks.

## Command Line Interface

grenedalf is used via its command line interface, with commands for each task.
The commands have the general structure:
<!-- grenedalf <module> <subcommand> <options> -->

    grenedalf <command> <options>

### Commands:

| Command  | Description |
| ----------- | ----------- |
| [citation](../wiki/Subcommand:-citation) | Print references to be cited when using grenedalf. |
| [frequency](../wiki/Subcommand:-frequency) | Create a table with per-sample base counts and frequencies at each position in the genome. |
| [license](../wiki/Subcommand:-license) | Show the license of grenedalf. |
| [version](../wiki/Subcommand:-version) | Extended version information about grenedalf. |

