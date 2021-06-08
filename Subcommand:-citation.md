Print references to be cited when using grenedalf.

Usage: `grenedalf citation [options]`

## Options

<table>
<thead><tr><th colspan="2" align="left">Options</th></tr></thead>
<tbody>
<tr><td><code>keys</code></td><td> <code>TEXT:{Czech2021-grenedalf,Kofler2011-PoPoolation,Kofler2011-PoPoolation2}=[] ...</code><br> Only print the citations for the given keys.</td></tr>
<tr><td><code>--format</code></td><td> <code>TEXT:{bibtex,markdown,both}=bibtex</code><br> Output format for citations.</td></tr>
<tr><td><code>--all</code></td><td> Print all relevant citations used by commands in grenedalf.</td></tr>
<tr><td><code>--list</code></td><td> List all available citation keys.</td></tr>
</tbody>
</table>

## Description

The auxiliary command prints references that need to be cited when using grenedalf. By default, it simply prints the grenedalf reference itself.

It can however also be used to print other references used by commands in grenedalf. Each reference has a citation key (similar to how BibTeX uses them). If such `keys` are listed after the command, only the specified references are printed:

    grenedalf citation Czech2021-grenedalf

The `--list` flag prints a list of all available citation keys.
Furthermore, the `--all` flag prints out all available references that are used in grenedalf commands.
Using the `--format` option, the output format can be chosen as needed.
