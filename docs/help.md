taf-fasttree 2.2.0-r1

FastTree 2.2.0 packaged for TAFFISH. FastTree infers approximate
maximum-likelihood phylogenetic trees from protein or nucleotide alignments.

Usage:
  taf-fasttree --help
  taf-fasttree --version
  taf-fasttree -- -help
  taf-fasttree -- -expert
  taf-fasttree FastTree alignment.fa > tree.nwk
  taf-fasttree FastTree -out tree.nwk alignment.fa
  taf-fasttree -- -nt -gtr alignment.fa > tree.nwk
  taf-fasttree FastTreeMP alignment.fa > tree.nwk
  taf-fasttree reroot.pl -midpoint < tree.nwk > rooted.nwk
  taf-fasttree --compile [arguments...]

Wrapper options:
  -h, --help       Show this TAFFISH help text
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running
  --               Stop wrapper option parsing for option-leading FastTree args

Default upstream command:
  FastTree

Command mode:
  TAFFISH command mode is enabled. If the first argument is a non-option
  executable name, it is run inside the same FastTree container environment:

      taf-fasttree FastTree alignment.fa > tree.nwk
      taf-fasttree FastTreeMP alignment.fa > tree.nwk
      taf-fasttree CompareTree.pl -tree a.nwk -versus b.nwk
      taf-fasttree perl -I/opt/fasttree/bin -MMOTree -e 'print "ok\n"'

  FastTree often takes the alignment file as the first positional argument.
  Do not use taf-fasttree alignment.fa ... for that case; command mode will
  try to execute a program named alignment.fa. Use taf-fasttree FastTree
  alignment.fa ..., option-leading calls such as taf-fasttree -- -nt
  alignment.fa ..., or stdin redirection.

Common workflows:
  Protein alignment to Newick:
      taf-fasttree FastTree proteins.fa > proteins.nwk

  Nucleotide GTR+CAT tree:
      taf-fasttree -- -nt -gtr dna.fa > dna.nwk

  Write output and log files explicitly:
      taf-fasttree FastTree -gamma -log run.log -out tree.nwk alignment.fa

  OpenMP executable:
      taf-fasttree FastTreeMP alignment.fa > tree.nwk

Common upstream options:
  -nt switches to nucleotide mode; -gtr selects the GTR nucleotide model.
  Protein model options include -lg, -wag and -trans FILE. Common output and
  run-control options include -gamma, -log FILE, -out FILE, -makematrix,
  -n N, -nosupport and -intree FILE.

Packaged commands:
  FastTree, FastTreeMP, fasttree, fasttreeMP, CompareToBootstrap.pl,
  CompareTree.pl, GammaLogToPaup.pl, reroot.pl, perl, bash, sh.

Inputs and outputs:
  Inputs must already be aligned sequences in FASTA or interleaved PHYLIP.
  FastTree writes Newick trees to stdout unless -out is used. Logs, distance
  matrices and helper outputs are created only when requested by upstream
  options. Sequence names should be unique and Newick-safe.

Platform:
  Native container builds: linux/amd64 and linux/arm64. The image compiles
  from upstream C source without -march=native. FastTreeMP uses Debian libgomp1.

Boundaries:
  This app packages FastTree and its small upstream Perl helper scripts. It
  does not align sequences, trim alignments, generate PHYLIP bootstrap
  replicates, view trees, choose scientific models for a dataset, or orchestrate
  a larger phylogenetics workflow. Large upstream example archives and old
  historical source versions are not shipped in the runtime image.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream FastTree: GPL terms. FastTree.c states GPL-2.0-or-later; the
  upstream distribution also includes a GPL-3.0 license file.

Citation:
  Price, Dehal and Arkin. FastTree 2 -- Approximately Maximum-Likelihood
  Trees for Large Alignments. PLOS ONE, 2010.
  DOI: 10.1371/journal.pone.0009490
