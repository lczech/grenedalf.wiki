<table border="0">
<tr>
<td width="441" valign="top">

**Synopsis:** Print references to be cited when using grenedalf.

**Usage:** `grenedalf citation [options]`

Documentation for grenedalf v0.6.0

</td>
<td width="441" valign="top">

**Table of contents:**

  * [Description](#description)
  * [Options](#options)
      * [Options](#options)

</td>
</tr>
</table>

# Description

The auxiliary command prints references that need to be cited when using grenedalf. By default, it simply prints the grenedalf reference itself.

It can however also be used to print other references used by commands in grenedalf. Each reference has a citation key (similar to how BibTeX uses them). If such `keys` are listed after the command, only the specified references are printed:

    grenedalf citation Czech2021-grenedalf

The `--list` flag prints a list of all available citation keys.
Furthermore, the `--all` flag prints out all available references that are used in grenedalf commands.
Using the `--format` option, the output format can be chosen as needed.
# Options

## Options

<dl>
<dt><code>keys</code></dt><dd><code>TEXT:{Czech2023-grenedalf,Kofler2011-PoPoolation,Kofler2011-PoPoolation2}=[] ...</code><br />Only print the citations for the given keys.</dd>
<dt><code>--format</code></dt><dd><code>TEXT:{bibtex,markdown,both}=bibtex</code><br />Output format for citations.</dd>
<dt><code>--all</code></dt><dd><code>FLAG</code><br />Print all relevant citations used by commands in grenedalf.</dd>
<dt><code>--list</code></dt><dd><code>FLAG</code><br />List all available citation keys.</dd>
</dl>

