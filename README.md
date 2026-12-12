# Human body model

Part of the Aspectaris body demo. The manifest describes the public entrypoints.

## Hosted model passthrough

`docs/heart/` contains a homepage, manifest, part UUID index, and attribution.
The manifest points to the Human Reference Atlas versioned GLB URL. The browser
fetches that asset directly. The GLB is unchanged, and its SHA-256 is recorded
in the attribution file. The existing schematic body remains a separate object.

Open the [heart preview](https://swormald.github.io/aspectaris-3d-human-body/heart/).
