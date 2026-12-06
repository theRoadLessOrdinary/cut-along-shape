
## Notes copied from Claude memory (2026-12-06)

## project_inkscape_cut_along_shape

Built 2026-08-28: a custom Inkscape extension solving repeated-strain pain from manually double-clicking to add path nodes (e.g. showing one embroidery stitch line passing "under" another).

**Location:** `~/.var/app/org.inkscape.Inkscape/config/inkscape/extensions/cut-along-shape/` (real Inkscape install is the Flatpak `org.inkscape.Inkscape` 1.4.4, NOT the apt `/usr/bin/inkscape` 1.2.2 - extensions must go in the flatpak config path or Inkscape never sees them). Files: `cut_along_shape.inx`, `cut_along_shape.py`, `bezier_geom.py` (pure-numpy cubic Bezier intersection/split, no inkex dependency, has a standalone `python3 bezier_geom.py` self-test).

**What it does:** select one closed shape + one-or-more open paths, run once (bindable to a single keyboard shortcut via Preferences > Keyboard Shortcuts). Every exact intersection between the shape's boundary and each path gets a node inserted via proper De Casteljau splitting (curve shape stays exact - no boolean-op distortion/stroke-to-fill conversion), the path breaks there, whichever piece(s) fall inside the shape are discarded, the shape is deleted, surviving pieces become separate path objects. A path with zero intersections is left completely untouched.

**Two real bugs found+fixed during build** (worth remembering if this needs future debugging):
1. inkex represents straight `L` segments as cubic Beziers with BOTH control points collapsed onto the endpoints (P1=P0, P2=P3) - geometrically straight but parametrically non-linear/eased. A naive line-line intersection's chord-fraction is NOT the true Bezier `t` unless refined (Newton-Raphson in `_refine_t`).
2. When reconnecting to an untouched downstream node after a cut, must use the split segment's P1 (out-handle, near the start) not P2 (in-handle, near the end) to restore the previous node's outgoing handle - using P2 silently corrupts curve segments downstream of any cut, even ones the cut never touched.

**Testing method** (since flatpak sandboxes system python3, `import inkex` fails without setup): `flatpak run --env=PYTHONPATH=/app/share/inkscape/extensions --filesystem=/tmp --command=python3 org.inkscape.Inkscape cut_along_shape.py --id=<elem1> --id=<elem2> input.svg` - mimics exactly how Inkscape itself invokes extensions (selection via repeated `--id=`, result SVG to stdout).

Related: [[project-inkstitch-params-dev]] (separate Ink/Stitch extension work in the same extensions directory, unrelated tool).


## Index summary (moved from MEMORY.md 2026-10-08)

Custom Inkscape extension (built 2026-08-28): cuts open paths at exact intersection with a closed shape, deletes the enclosed piece, in one action; real Inkscape here is the Flatpak install, not apt
