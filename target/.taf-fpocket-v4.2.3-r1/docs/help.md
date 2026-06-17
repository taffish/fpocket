fpocket 4.2.3-r1

Purpose:
  fpocket is a protein pocket detection suite. This TAFFISH app packages
  upstream fpocket 4.2.3 with fpocket, mdpocket, dpocket, and tpocket.

Usage:
  taf-fpocket
  taf-fpocket -f protein.pdb
  taf-fpocket -f protein.cif
  taf-fpocket mdpocket -L snapshots.txt -f topology.pdb
  taf-fpocket dpocket -f complexes.tsv
  taf-fpocket tpocket

Common workflows:
  taf-fpocket -f receptor.pdb
  taf-fpocket fpocket -f receptor.pdb
  taf-fpocket fpocket -f receptor.cif
  taf-fpocket mdpocket -L pdb_snapshots.txt -f reference.pdb
  taf-fpocket dpocket -f known_complexes.tsv

Packaged commands:
  fpocket     Predict pockets on a single protein structure.
  mdpocket    Analyze pockets across ensembles or MD trajectories.
  dpocket     Extract descriptors for predicted or explicit pockets.
  tpocket     Run the upstream pocket scoring/test utility.

Upstream help:
  taf-fpocket
  taf-fpocket mdpocket
  taf-fpocket dpocket
  taf-fpocket tpocket

Inputs:
  PDB/mmCIF structure    Protein structure for fpocket.
  snapshot list          One structure path per line for mdpocket ensembles.
  trajectory/topology    MD inputs supported by the bundled molfile plugin.
  complex list           dpocket input: structure path plus ligand identifier.

Key outputs:
  <base>_out/            fpocket output directory.
  <base>_info.txt        Pocket summary and descriptor table.
  <base>_out.pdb         Structure annotated with pocket information.
  pockets/               Per-pocket atoms and descriptors.
  dpout_*                dpocket descriptor outputs.
  mdpout_*               mdpocket density and descriptor outputs.

Platform and resources:
  The image is native linux/amd64 only. Docker and Podman runs request
  --platform linux/amd64 so arm64 hosts can use backend emulation when
  available. No external database, network access, GPU, or service port is
  required at run time.

Boundaries:
  PyMOL, VMD, and other graphical viewers are not bundled.
  Large trajectory validation and scientific threshold choices are outside the
  smoke test.
  Upstream fpocket does not provide a stable version flag for every command;
  the image records source tag, commit, checksum, and build architecture in
  /opt/fpocket/share/doc/fpocket/source.txt.

Detailed documentation:
  https://github.com/Discngine/fpocket
  https://github.com/Discngine/fpocket/blob/4.2.3/doc/MANUAL.md

Wrapper options:
  taf-fpocket --help       Show this TAFFISH help.
  taf-fpocket --version    Show TAFFISH wrapper version.
  taf-fpocket --compile    Compile the TAFFISH wrapper.
  taf-fpocket -- ARGS      Pass option-leading arguments to fpocket.

Notes:
  Command mode is enabled. Use taf-fpocket mdpocket ..., taf-fpocket dpocket
  ..., or taf-fpocket tpocket ... for non-default suite commands. For normal
  pocket prediction, taf-fpocket -f protein.pdb runs the default fpocket
  command. Upstream fpocket prints its usage summary when run without a valid
  input file; it does not provide a clean version/help flag for every command.
