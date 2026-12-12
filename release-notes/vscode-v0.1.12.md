VS Code extension 0.1.12 indexes build files and CI pipeline definitions when the server asks for them (#60, #61).

- Full index and reconcile use a wider include glob (xml, properties, gradle) when the server reports `build_files_enabled: true`, and admit CI pipeline files under dot directories when it reports `pipeline_files_enabled: true`. With both off, the glob and digests are byte-identical to 0.1.11.
- The file watcher and incremental updates stay conservative, so edits to these files reach the server at the next full index or reconcile.

The package bundles SDK 0.1.8. Install with `code --install-extension corpuswire-vscode-0.1.12.vsix`. Roll back by reinstalling the 0.1.11 VSIX.
