fpocket 4.2.4-r1

Purpose:
  Detect protein pockets and analyze ensembles with the fpocket CLI suite.

Usage:
  taf-fpocket -f protein.pdb
  taf-fpocket -f protein.cif
  taf-fpocket -f '"protein with spaces.pdb"'
  taf-fpocket mdpocket --pdb_list snapshots.txt -f topology.pdb -o mdpout
  taf-fpocket dpocket -f complexes.txt
  taf-fpocket tpocket -L paired-complexes.txt

Common tasks:
  taf-fpocket createMDPocketInputFile.py snapshots snapshots.txt
  taf-fpocket extractISOPdb.py mdpout_dens.dx isosurface.pdb 8

Required inputs:
  fpocket: PDB/mmCIF structure; output is written beside that input.
  mdpocket list: one PDB path per line, plus reference structure (-f).
  dpocket list: structure path and ligand identifier per line.
  tpocket list: apo path, holo path and ligand identifier per line.
  Paths inside these lists must not contain whitespace. For generated lists,
  use a whitespace-free absolute snapshot directory.

Key outputs:
  <base>_out/      Pocket summaries, annotated structure, per-pocket files,
                  and scripts for an external PyMOL/VMD installation.
  mdpout_*        Ensemble density/frequency grids and isosurfaces.
  dpout_*         Descriptor tables; tpocket uses its upstream table names.

Immediate notes:
  Use a fresh writable work directory. Existing output files may be replaced;
  a failed run can leave partial files. Do not treat those as complete results.
  Space-containing arguments need retained inner quotes as shown above.
  No database download, GPU, browser service or network connection is needed.
  PyMOL/VMD are not included; this app generates their input/scripts only.

More help:
  taf-fpocket             Upstream fpocket usage (may exit nonzero).
  taf-fpocket mdpocket    Upstream mdpocket usage.
  taf-fpocket dpocket     Upstream dpocket usage.
  taf-fpocket tpocket     Upstream tpocket usage.
  https://github.com/taffish/fpocket#readme

Wrapper options:
  taf-fpocket --help       Show this TAFFISH help.
  taf-fpocket --version    Show TAFFISH wrapper version.
  taf-fpocket --compile    Print the generated wrapper shell.
