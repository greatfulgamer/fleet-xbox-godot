# Godot → Xbox export pipeline (working notes)

## Route A (XBOX on PC, official GDK sample)
1. Install **Godot 4.7.1-stable** (or match the sample's CI version; v0.2.x default 4.7.1).
2. Clone `microsoft/XBOX-Godot-Sample`; read its README for the GDK edition selector.
3. Install **Microsoft GDK** (Oct 2025 Update #1 or newer) on the Windows dev PC; set env vars per
   sample docs.
4. Add the sample's GDExtension addons to the Godot project (`addons/...`); enable them in project
   settings. v0.3.0 renamed script classes `GDK*` → `Xbox*` and C# namespace `GodotGdk` → `GodotXbox`.
5. Enable required APIs in Partner Center product; configure Xbox services/PlayFab IDs in the sample
   config.
6. Export/build via the sample's documented commands; run through Xbox app on PC (XBOX on PC).
7. Log exact Godot + GDK versions and the commit hash of the sample in every build artifact.

## Route B (UWP Dev Mode experiment)
- No official Godot 4 UWP export template. Candidate approaches to evaluate (one issue each):
  1. Community Godot UWP fork/build — check maintenance + Godot version support.
  2. Godot HTML5 export wrapped in a minimal UWP WebView app — test gamepad + audio + performance.
  3. Native UWP C# shell hosting Godot via embedding — higher effort; only if 1/2 fail.
- Test matrix and go/no-go criteria in `TEST-MATRIX.md`.

## CI / build hygiene (fleet)
- Pin: Godot version, GDK edition, sample commit, export preset.
- Artifacts: keep `.pck`/exe/zips + sha256 + build log; no secrets in repo.
- Test on the real console early; don't polish a pipeline that has never produced a running binary.
- Fleet build farm: Christine (2× P100 + P4) = reasoning/visual QA; ThinkTank = orchestrator/vision
  QA; asset creation/renders on the big GPUs once roles are set.
