# fpocket

`fpocket` packages the fpocket 4.2.4 protein pocket detection suite for TAFFISH.

Package identity:

- name: `fpocket`
- command: `taf-fpocket`
- kind: `tool`
- version: `4.2.4-r1`
- packaging license: Apache-2.0
- upstream: [Discngine/fpocket](https://github.com/Discngine/fpocket)

## What This App Packages

The official 4.2.4 source is fixed to commit
`467d058534cea9f12edde309648d6c4018573ab1`, archive SHA256
`c9bae58627319b2c4c3e2550158c7e9b010095ce7caffe9b1047ef267afd7433`.
It includes a disclosed [I/O-only patch](docker/patches/README.md).
Pocket detection, clustering, scoring, thresholds and coordinate calculations
are unchanged.

## Scope

This app provides PDB/mmCIF pocket detection, ensemble/trajectory analysis,
pocket descriptor extraction and the upstream pocket-testing utility.
It does not download structures, bundle a database or model, serve a browser
UI, or install PyMOL/VMD. Generated visualization scripts are downstream inputs
for a separately installed viewer, not an in-container GUI.

## Container Contents

- `fpocket`: default single-structure pocket detection.
- `mdpocket`: ensemble or trajectory pocket analysis.
- `dpocket`: predicted/explicit pocket descriptors.
- `tpocket`: upstream pocket testing.
- `createMDPocketInputFile.py`: naturally sorted absolute PDB snapshot list.
- `extractISOPdb.py`: DX grid to PDB isosurface; Python 3 and NumPy included.
- `/opt/fpocket/share/testdata`: bounded upstream smoke fixtures.
- `/opt/fpocket/share/doc/fpocket`: upstream manuals, source identity and
  installed binary/helper checksums.
- `/opt/fpocket/share/source`: the patch and compressed patched build inputs,
  including original source notices. Legacy scripts requiring extra modules
  or external viewers remain in that archive, not exposed as supported commands.

The upstream LINUXAMD64 molfile static library is linked into the programs;
duplicate build libraries, compilers and other-platform plugins are not installed
as runtime libraries. No `pymol_load.py` command is supplied.

## Installation

With TAFFISH and a supported container backend installed:

```sh
taf install fpocket
taf-fpocket --help
```

## Usage

Run in a writable project directory:

```sh
taf-fpocket -f protein.pdb
taf-fpocket fpocket -f protein.cif
taf-fpocket -f '"protein with spaces.pdb"'
taf-fpocket mdpocket --pdb_list snapshots.txt -f topology.pdb -o mdpout
taf-fpocket dpocket -f complexes.txt
taf-fpocket tpocket -L paired-complexes.txt
taf-fpocket createMDPocketInputFile.py snapshots snapshots.txt
taf-fpocket extractISOPdb.py mdpout_dens.dx isosurface.pdb 8
```

The retained inner quotes in the space-path example are needed by TAFFISH
0.12's generated shell. Shell metacharacters must likewise remain shell-quoted;
a programmatic caller can pass `shlex.quote(path)` as the wrapper argument.
The downstream C patch protects the executable's own file handling, not an
unquoted shell command supplied by a caller.

Docker/Podman execution is already configured to use the caller's UID/GID
(Podman keep-id); Apptainer uses the caller normally. Results remain owned by
the invoking user. All three backends expose the same CLI. Select a backend
with `TAFFISH_CONTAINER_BACKEND=docker`, `podman` or `apptainer` using the
normal wrapper command; no app-specific service flags are required.

## Command Mode

`taf-fpocket mdpocket ...`, `dpocket ...`, `tpocket ...` and the two named
Python helpers run in the same image. Running a suite executable without input
prints its upstream usage and may return nonzero:

```sh
taf-fpocket
taf-fpocket mdpocket
taf-fpocket dpocket
taf-fpocket tpocket
```

`--help` and `--version` belong to the TAFFISH wrapper. Upstream does not
implement a consistent version/help flag; do not use a fabricated version
command. Runtime identity is bound to source provenance and installed checksums.

## Inputs

| Input | Format and constraint |
| --- | --- |
| fpocket structure | PDB or mmCIF; names with spaces are supported when correctly quoted. |
| mdpocket snapshot list | One PDB path per line; list entries cannot contain whitespace. |
| mdpocket trajectory/topology | Formats supported by upstream's linked molfile plugins; format-specific scientific validation remains the user's responsibility. |
| dpocket list | Structure path and ligand identifier separated by whitespace. |
| tpocket list | Apo path, holo path and ligand identifier separated by whitespace. |
| DX helper input | Upstream orthogonal grid layout, three values per full data line, with one/two values allowed on the last line. |

The list parsers are unchanged. `createMDPocketInputFile.py` writes absolute
paths, so its snapshot directory's **whole physical path** must be whitespace-free.
Use a dedicated whitespace-free project path for MD/list workflows; shell quoting
does not add whitespace support to the list format.

## Output Notes

`fpocket -f protein.pdb` writes beside the input in `protein_out/`:
`protein_info.txt`, annotated `protein_out.pdb`, `pockets/` and external
PyMOL/VMD scripts. Launch those scripts in your separately installed viewer
environment. They locate their report directory even when launched elsewhere.
CIF data-block identifiers encode bytes not permitted in the identifier; filenames
and structure coordinates retain their meaning.

Other commands write their upstream tables/grids to the working directory or
selected prefix. Upstream profiling can also create `gmon.out`.
Use fresh output locations: existing files may be overwritten. This is not a
transactional/resumable database installer. I/O errors return nonzero, but partial
outputs may remain; preserve diagnostics and rerun in a new writable directory.
Do not run against untrusted, concurrently modified output trees.

## Resources, Databases, and Platform

No external reference collection, pretrained model, implicit download, GPU or
network service is required. Inputs are user project structures and trajectories, not a packaged
shared resource library. A download/discovery helper is therefore not applicable.

Native support remains **linux/amd64**. Upstream ships Linux x86 molfile plugins,
not a Linux ARM64 plugin set. Docker/Podman request linux/amd64; ARM hosts need
backend emulation and must not interpret this as native ARM support.
Memory, CPU and disk requirements depend on structure/trajectory size.

## Boundaries

Generated scripts are checked for correct quoting and file references; external
PyMOL/VMD rendering is outside this CLI package. There is no HTML report,
browser server, authentication, port or GUI session to manage.
Full production trajectories, biological interpretation and threshold selection
are not established by small packaging fixtures.

## Troubleshooting

- Missing output: inspect the exit code and stderr, input validity, and write
  access beside the input and in the current directory.
- Lists fail while single structures work: remove whitespace from every path
  represented in the list, including parent directories.
- Missing viewer/module: use an external PyMOL/VMD installation; only the two
  named Python helpers are supported here.
- Zero pockets: check biological assembly, missing atoms and upstream parameters;
  do not change thresholds merely to make a test pass.

## Testing

The manifest contains offline identity, dependency, four-command help, PDB,
mmCIF, long-chain `-d`, dpocket, tpocket, mdpocket, a two-frame Amber CRD
trajectory through molfile, Python-helper and I/O probes.
Each uses private scratch space and does not write into the installation tree.

Release acceptance requires native amd64 Docker/Podman exact normal and non-root
read-only runs, a real read-only SIF from the same OCI, and actual built-wrapper
calls on all three backends. The I/O patch also has original/patched comparisons
under the same test-only random seed conditions; no clock override is shipped.
Detailed acceptance receipts are maintained separately from this user guide.
These checks do not replace production scientific validation.

## License and Citation

TAFFISH packaging is Apache-2.0. Upstream's root license is MIT; retained source
also contains a GPL-3.0-or-later notice in `src/sort.c`, Qhull terms and UIUC
molfile notices. These original notices and GPL text are preserved under
`/opt/fpocket/share/licenses/fpocket`, with corresponding fpocket build inputs
in `/opt/fpocket/share/source`. The packaging license does not replace upstream
or third-party terms.

Le Guilloux V, Schmidtke P, Tuffery P. Fpocket: an open source platform for
ligand pocket detection. BMC Bioinformatics. 2009;10:168.
[DOI: 10.1186/1471-2105-10-168](https://doi.org/10.1186/1471-2105-10-168).
See the [upstream manual](https://github.com/Discngine/fpocket/blob/4.2.4/doc/MANUAL.md).
