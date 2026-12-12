# Reviewed server source for Global 9.1 r067

The archive covers 159 C# files. It includes the local SDK notice responses, startup data, Home menus, shops, Supply, stamina items, reward persistence, mission handling and Toy House work. The source audit compared local changes with the three r067 symbol files before packaging. All selected edits were replayed against the pinned baseline.

## Reconstruct the reviewed files

1. Start with the [Global 9.1 PemukulPaku fork](https://git.ely.my.id/Tenshi/PemukulPaku) at commit 97dc6f6b61eaa868a09a67bff6acfb019c815f43.
2. Extract the r067 reviewed source ZIP into a separate folder.
3. From that folder run `py -3 replay_reviewed_source.py BASELINE NEW-DIRECTORY` with the paths to the clean checkout and a new output directory outside it.

The script checks baseline and output hashes. It combines 57 standalone files under `custom-src` with 102 sets of edits or line references in `source-edits.json`. `SHA256SUMS` covers the archive contents.

## Boundaries

The output is a partial source backup. Building a full server still requires upstream code, matching data tables, protocol definitions and the omitted integrations. The archive leaves out account controls, session diagnostics, private settings, client files and save data. The exclusion list identifies omitted files and the partial dispatch changes. Use the portable server release for a fresh Windows backend.
