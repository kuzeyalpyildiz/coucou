# Custom integration: Windows 0.5.9

Upstream baseline: `windows-v0.5.9`, commit `74363634b037108393e450428e5f207515c2c29b`.
Custom stable baseline: `e21eebe65e1cf5f8974975cb20e41ac47c9bc956`.

This is a history-preserving merge, not a copy of old files over upstream.
The experimental `dev` branch and Zipformer are not merged. Existing optional
Omnilingual preferences remain readable, with a switch-back path to Parakeet;
new normal builds keep its controls hidden. Parakeet remains the default.

## Preserved Custom behavior

- OpenCode patch previews, session routing, approvals/questions and deferred
  completion notifications, with guarded stock-plugin upgrades.
- Phone synchronization and early registration of saved Flow preferences.
- Saved history/settings retry behavior, organized Flow sections and model search.
- Local Windows app commands, idle speech unloading and voice queue limits.
- Work-area-aware panel sizing and fork-specific updater/bootstrap URLs.

## Upstream reconciliation

- Retain Claude Desktop approval/question support and the new approval queue.
- Retain external relay expiry, per-request timeouts, and selected-pill restoration.
- Retain custom keyboard combinations, additional pill edges, audio muting,
  closed-island modes, settings search, subscription chat and Mail pages.
- Retain the native `Option<(width, height)>` collapsed-window geometry API.
- Preserve upstream Japanese/Korean translations, adding Custom strings in both.

## Build and validation

Local frontend checks reuse existing dependencies through a node_modules junction;
no local toolchain is installed. The Actions workflow runs locked dependency
installation, TypeScript, frontend tests, native Rust tests, and the MSI build.
Artifacts include the MSI, executables, SHA256SUMS.txt and BUILD-REF.txt.

Native compilation, installation, memory behavior, microphone capture, approvals
and Android pairing must not be called verified merely because frontend tests pass.
The build does not delete settings, downloaded models, transcripts or pairing data.
