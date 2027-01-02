# FastTree

FastTree estimates phylogenetic trees from protein or nucleotide alignments using an approximate maximum-likelihood method.

FastTree is developed by the [FastTree project](https://morgannprice.github.io/fasttree/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `fasttree` · `2.2.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/fasttree/2.2.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/fasttree) and [GHCR](https://github.com/taffish/fasttree/pkgs/container/fasttree).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

FastTree 2.2.0 infers trees from existing protein or nucleotide alignments.

- `FastTree` is the default serial program and `FastTreeMP` is the OpenMP build. Their aliases are `fasttree` and `fasttreeMP`.
- `CompareTree.pl` and `CompareToBootstrap.pl` compare trees and bootstrap results. `reroot.pl` changes the root and `GammaLogToPaup.pl` converts gamma logs for PAUP.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install fasttree 2.2.0-r1
```

## Quick Start

Place a protein multiple-sequence alignment in `alignment.fa` and use a new `tree.nwk` path in a writable directory.

```sh
taf-fasttree-v2.2.0-r1 FastTree -out tree.nwk alignment.fa
```

Open `tree.nwk` in a Newick viewer to inspect the inferred tree.

## Usage

Wrapper help and upstream help are different:

```bash
taf-fasttree --help
taf-fasttree --version
taf-fasttree -- -help
taf-fasttree FastTree -help
taf-fasttree FastTreeMP -help
```

For protein alignments:

```bash
taf-fasttree FastTree alignment.fa > tree.nwk
taf-fasttree FastTree -out tree.nwk alignment.fa
taf-fasttree < alignment.fa > tree.nwk
```

For nucleotide alignments:

```bash
taf-fasttree -- -nt -gtr alignment.fa > tree.nwk
taf-fasttree FastTree -nt -gtr alignment.fa > tree.nwk
```

For OpenMP:

```bash
taf-fasttree FastTreeMP alignment.fa > tree.nwk
taf-fasttree FastTreeMP -nt -gtr alignment.fa > tree.nwk
```

Set OpenMP thread count with the container environment in the usual backend way
when needed, for example through site policy or backend run arguments.
FastTreeMP itself reports the detected OpenMP thread count in its help banner.

TAFFISH command mode is enabled. If the first argument is a non-option
executable name, TAFFISH runs that executable inside the same container:

```bash
taf-fasttree FastTree -help
taf-fasttree FastTreeMP alignment.fa > tree.nwk
taf-fasttree reroot.pl -midpoint < tree.nwk > rooted.nwk
taf-fasttree perl -I/opt/fasttree/bin -MMOTree -e 'print "ok\n"'
```

Because upstream FastTree commonly accepts the alignment file as the first
positional argument, `taf-fasttree alignment.fa ...` is interpreted as command
mode and tries to run an executable named `alignment.fa`. Use
`taf-fasttree FastTree alignment.fa ...`, option-leading forms such as
`taf-fasttree -- -nt alignment.fa ...`, or standard input redirection.

### Common Options

- `-nt`: nucleotide alignment mode; otherwise protein mode is assumed
- `-gtr`: GTR model for nucleotide alignments
- `-lg`, `-wag`, `-trans FILE`: amino-acid transition model options
- `-gamma`: rescale branch lengths and compute Gamma20 likelihood
- `-log FILE`: save settings, intermediate trees and model details
- `-out FILE`: write Newick output to a file instead of stdout
- `-makematrix`: output a PHYLIP distance matrix
- `-n N`: process multiple PHYLIP alignments
- `-nosupport`: skip local support values
- `-intree FILE`, `-intree1 FILE`: use starting tree(s)

This README intentionally does not copy the full upstream manual. Run
`taf-fasttree -- -expert` or see the upstream documentation for detailed option
behavior.

### TAFFISH help

```sh
taf-fasttree-v2.2.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/fasttree/2.2.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

FastTree reads aligned sequences in FASTA or interleaved PHYLIP format. The
input must already be a multiple-sequence alignment; this app does not align raw
sequences. Tree output is Newick, normally written to stdout unless `-out` is
used. Logs, distance matrices and helper outputs are written only when the
corresponding upstream options are requested.

FastTree accepts sequence names with restrictions inherited from upstream. In
particular, names should be unique, and characters such as `:`, `,`, `(` and
`)` make downstream Newick parsing difficult unless the relevant upstream
quoting option is used.

## Technical Details

Release: [v2.2.0-r1](https://github.com/taffish/fasttree/tree/v2.2.0-r1) · [Package manifest](https://github.com/taffish/fasttree/blob/5fce41b024263915c1c1ee2c744e68596d3383e8/taffish.toml) · Image: `ghcr.io/taffish/fasttree:2.2.0-r1`

<details>
<summary>Package overview</summary>

FastTree packaged as a TAFFISH tool app.

FastTree infers approximately-maximum-likelihood phylogenetic trees from
protein or nucleotide multiple-sequence alignments. This app packages upstream
FastTree `v2.2.0` as `2.2.0-r1` and builds `FastTree` plus the OpenMP-enabled
`FastTreeMP` from the pinned upstream C source.

</details>

<details>
<summary>Package Identity</summary>

- Name: `fasttree`
- Command: `taf-fasttree`
- TAFFISH version: `2.2.0-r1`
- Kind: `tool`
- Container image: `ghcr.io/taffish/fasttree:2.2.0-r1`
- Upstream: `morgannprice/fasttree` tag `v2.2.0`
- Upstream commit: `29c5e62fbcd93230ee325f9c6a17b81f00e3c72a`
- Runtime version: `FastTree -help` prints `FastTree 2.2.0 Double precision`
- Upstream license: FastTree.c is GPL-2.0-or-later; the upstream distribution
  includes a GPL-3.0 license file
- TAFFISH packaging license: Apache-2.0

</details>

<details>
<summary>What Is Included</summary>

The image builds from the GitHub tag archive pinned by SHA256:

`db5f0d2d1e2b9099193a3a68a5c44f71166a870a7a4269398b9258b1e3478e12`

Packaged commands:

- `FastTree`: default double-precision single-process executable
- `FastTreeMP`: OpenMP-enabled executable
- `fasttree` and `fasttreeMP`: lowercase convenience aliases
- `CompareToBootstrap.pl`, `CompareTree.pl`, `GammaLogToPaup.pl`, `reroot.pl`
- `MOTree.pm` next to the Perl helper scripts

The image also retains upstream README, changelog, license text, `FastTree.c`,
web documentation snapshot, `wag.mat`, and source provenance under
`/opt/fasttree/share/doc/fasttree`.

</details>

<details>
<summary>Platform</summary>

Native container builds are declared for `linux/amd64` and `linux/arm64`. The
image compiles from source for each target platform and avoids `-march=native`
so the binary is not tied to the build host CPU. `FastTreeMP` links to Debian's
`libgomp1`; smoke tests run `ldd` to check that dynamic libraries are resolved.

The upstream web page also offers prebuilt x86 Linux executables, but this app
does not use them because source compilation gives native arm64 support and
keeps CPU feature requirements explicit.

</details>

<details>
<summary>Smoke Coverage</summary>

Smoke tests check:

- `FastTree`, `FastTreeMP`, lowercase aliases and Perl helper commands exist;
- runtime version/help banners match FastTree 2.2.0;
- source checksum provenance is retained;
- dynamic libraries for `FastTreeMP` resolve;
- a tiny protein alignment produces a Newick tree and can be midpoint rerooted;
- a tiny nucleotide alignment runs through `FastTreeMP -nt -gtr`;
- `-makematrix`, `-gamma -log`, `GammaLogToPaup.pl`, `CompareTree.pl`,
  `CompareToBootstrap.pl`, and `-trans wag.mat` execute on miniature inputs.

These checks verify packaging and representative command paths. They do not
replace biological validation, scaling benchmarks on very large alignments, or
review of model choice for a real dataset.

</details>

<details>
<summary>Boundaries</summary>

This app packages FastTree itself and its small upstream Perl helper scripts.
It does not include multiple-sequence aligners, sequence trimming tools,
traditional bootstrap generators such as PHYLIP `seqboot`, tree viewers,
model-selection frameworks, downstream phylogenomic workflows, or reference
datasets. Large upstream example archives and old historical source versions
are not shipped in the runtime image; the exact compiled `FastTree.c`, license,
README and provenance are retained.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-or-later for FastTree.c; upstream distribution includes GPL-3.0 LICENSE.

### License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged
upstream FastTree source and helper scripts keep their upstream GPL terms:
`FastTree.c` states GPL-2.0-or-later, while the upstream distribution includes a
GPL-3.0 license file. Bundled third-party components, datasets, models and
external resources keep their own license terms.

### Upstream

- Upstream repository: <https://github.com/morgannprice/fasttree>
- Upstream home page: <https://morgannprice.github.io/fasttree/>
- Upstream tag: <https://github.com/morgannprice/fasttree/tree/v2.2.0>
- Citation: Price MN, Dehal PS, Arkin AP. 2010. FastTree 2 --
  Approximately Maximum-Likelihood Trees for Large Alignments. PLOS ONE 5:e9490.
- DOI: <https://doi.org/10.1371/journal.pone.0009490>
- PMID: 20224823

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
