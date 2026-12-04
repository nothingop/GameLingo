# Actual update verification — 2026-12-05

- 39 pytest cases passed, including a real QThread update-button regression and a local TLS manifest/resume test.
- The corrected frozen 0.3.2 bootstrap was run in an isolated directory containing spaces. It was a local test build, never published.
- Its real GUI fetched the public `releases/latest/download/update.json`, found 0.3.3, downloaded the published installer, checked size and SHA-256, closed the old app, installed in place and automatically restarted as 0.3.3.
- Downloaded installer SHA-256: `cb02fd44acb2c924ef1aa13a15d8f37f1acd99c2353329af103d9f27e8501dc7`.
- The resulting executable matched the release build, the previous process exited, and a model-cache sentinel remained byte-identical. The path containing spaces worked.
- The normal per-user installation was also upgraded to 0.3.3. Installer exit 0, executable matched, settings unchanged, model files present, uninstall registration pointed back to the normal installation.

The earlier 0.3.1 public build exposed a signal-name conflict during a real button test and was superseded. Users of 0.3.0/0.3.1 need to install 0.3.3 manually once. The shipped source/installer documentation is a snapshot taken before the post-publication test; this file records that final result.

This validates the update flow, not game-translation quality, a clean Windows installation, digital publisher signing, or automatic rollback.
