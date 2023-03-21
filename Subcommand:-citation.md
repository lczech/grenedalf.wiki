<style>
</style>

Print references to be cited when using grenedalf.

Usage: `grenedalf citation [options]`

# Options

## Options

<dl>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>keys</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{Czech2021-grenedalf,Kofler2011-PoPoolation,Kofler2011-PoPoolation2}=[] ...</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Only print the citations for the given keys.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--format</code> &nbsp;&nbsp;&nbsp;<code>TEXT:{bibtex,markdown,both}=bibtex</code><br></dt>
<dd style="margin: 10px 0 20px 1em">Output format for citations.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--all</code></dt>
<dd style="margin: 10px 0 20px 1em">Print all relevant citations used by commands in grenedalf.</dd>
<dt style="font-style: normal; margin: 1em 0 1en;"><code>--list</code></dt>
<dd style="margin: 10px 0 20px 1em">List all available citation keys.</dd>
</dl>

## Description

The auxiliary command prints references that need to be cited when using grenedalf. By default, it simply prints the grenedalf reference itself.

It can however also be used to print other references used by commands in grenedalf. Each reference has a citation key (similar to how BibTeX uses them). If such `keys` are listed after the command, only the specified references are printed:

    grenedalf citation Czech2021-grenedalf

The `--list` flag prints a list of all available citation keys.
Furthermore, the `--all` flag prints out all available references that are used in grenedalf commands.
Using the `--format` option, the output format can be chosen as needed.
