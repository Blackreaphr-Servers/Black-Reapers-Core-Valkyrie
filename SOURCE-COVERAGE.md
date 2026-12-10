# Reviewed custom server source

The server revision is Global 9.1 Americas r040. The baseline is the [Global 9.1 PemukulPaku fork](https://git.ely.my.id/Tenshi/PemukulPaku) at commit 97dc6f6b61eaa868a09a67bff6acfb019c815f43.

This expanded backup includes the initial 39 C# files plus 1 additional local file, 38 changes to existing files, and the reviewed resource-cache portions of DispatchController. It preserves the custom integration for Supply, Mirage, Memorial Arena, Superstring, shops, Foundry, team presets and saved currency transactions. Source files were matched to r040's portable PDB hashes before selection. The DispatchController changes intentionally omit gateway diagnostics. The standalone server requires the separately retained baseline, compatible local game tables and excluded account controls.

## Source layout

- custom-src contains local source files that can be read directly.
- source-edits.json contains our literal changes and positions in the pinned baseline. Substantive lines reused from the baseline are represented by file and line references.
- excluded-source.json lists the scoped changes kept separate.
- SHA256SUMS records the archive's source and metadata checksums.

To reconstruct the reviewed files, unpack the archive and run `py -3 replay_reviewed_source.py BASELINE NEW-DIRECTORY` with the matching local baseline checkout. The script verifies baseline hashes and writes a new directory containing only the reconstructed files. Keep the baseline and the local runtime dependencies separately for a full build.
