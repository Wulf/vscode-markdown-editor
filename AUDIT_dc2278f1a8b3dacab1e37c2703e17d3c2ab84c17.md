# Markdown Editor for Humans security audit

- Audited version `0.4.8`
- Audited commit `dc2278f1a8b3dacab1e37c2703e17d3c2ab84c17`
- Method: static source review and npm advisory scans of the production and full lockfile graphs. The findings remain unverified in a live VS Code host or packaged VSIX.

## Quickstart

Install the VSIX from `dist/` on GitHub’s `main` branch. Run this in Bash or Zsh with `curl` and the VS Code `code` CLI on your `PATH`.

```sh
VERSION=0.4.8 && vsix_dir=$(mktemp -d) && curl -fL "https://raw.githubusercontent.com/Wulf/vscode-markdown-editor/main/dist/markdown-for-humans-$VERSION.vsix" -o "$vsix_dir/markdown-for-humans-$VERSION.vsix" && code --install-extension "$vsix_dir/markdown-for-humans-$VERSION.vsix"
```

From a local checkout containing the package, install it directly.

```sh
code --install-extension ./dist/markdown-for-humans-0.4.8.vsix
```

## Findings

### High · Workspace settings select the executable used for PDF export

In a trusted workspace, `markdownForHumans.chromePath` can come from repository settings. PDF export launches the configured path with the extension host's privileges. The validation step itself runs the executable. The user must initiate PDF export.

Make `chromePath` machine-scoped and reject workspace overrides in both executable lookup paths.

[Manifest](package.json#L394) · [Configured path](src/features/documentExport.ts#L1121) · [Process launch](src/features/documentExport.ts#L1184) · [Fallback lookup](src/features/documentExport.ts#L1567)

### Medium · Image writes can escape workspace roots through symlinks

Image import checks the destination lexically before writing. Rename and resize use the same incomplete check. A symlink can resolve outside the allowed roots during an image operation. The repository already tracks this issue for the image mutation handlers.

Check real paths for existing targets and destination parents before filesystem operations.

[Image import](src/editor/MarkdownEditorProvider.ts#L9319) · [Resize](src/editor/MarkdownEditorProvider.ts#L9457) · [Rename](src/editor/MarkdownEditorProvider.ts#L10066) · [Tracked issue](roadmap/pipeline/task-followups-postmerge.md#L20)

### Medium · Markdown rendering can contact third-party servers

The preview automatically loads document-authored HTTPS images. PDF export permits those requests too. A remote server can observe a document open through a per-document image URL. The privacy policy says no data is sent to external servers.

Require opt-in for remote content in preview and export and describe the behavior in the privacy policy.

[Preview](src/webview/extensions/customImage.ts#L376) · [Webview policy](src/editor/MarkdownEditorProvider.ts#L12198) · [Export](src/features/documentExport.ts#L975) · [Privacy policy](PRIVACY_POLICY.md#L15)

### Medium · Filesystem probes precede path containment checks

Image normalization can check file existence before rejecting an out-of-root path. Document Audit also stats authored paths without a root check. Windows network-share paths may trigger outbound SMB access. The Windows behavior remains unverified.

Reject out-of-root and unauthorized network paths before any filesystem probe.

[Image resolver](src/editor/MarkdownEditorProvider.ts#L12365) · [Literal filename probe](src/editor/MarkdownEditorProvider.ts#L12268) · [Audit probe](src/editor/MarkdownEditorProvider.ts#L8246)

## Dependency advisories

The production scan reported three affected package entries covering two advisories. The full scan reported 41 affected package entries, including four critical entries in development tooling. Advisory reachability in the extension remains unverified.

| Package | Locked | Fix |
|---|---|---|
| DOMPurify, via Mermaid | `3.4.18` | Update to `3.5.0` or later. `GHSA-hrxw-jjj6-2g2j`. |
| KaTeX, direct and via Mermaid | `0.16.47` | Update to `0.18.2` or later and ensure Mermaid resolves to a patched version. `GHSA-238p-pmpm-9mq7`. |

[DOMPurify lock entry](package-lock.json#L6357) · [KaTeX lock entry](package-lock.json#L8776) · [Mermaid lock entry](package-lock.json#L9121)
