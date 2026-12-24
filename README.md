# Fleet Xbox + Godot — dev/test pipeline

**Created:** 2026-12-23 · **Goal:** get a Godot 4 game built with the fleet pipeline onto the Xbox
ecosystem for real testing with the commander's Xbox + developer account, and keep a clear record of
which path works, what each requires, and what we still need to obtain.

## TL;DR — there are three routes (don't mix them up)

| Route | Target | Needs | Godot support | Status |
|---|---|---|---|---|
| **A. XBOX on PC (GDK)** — `microsoft/XBOX-Godot-Sample` | Xbox app on **Windows PC** | Windows dev PC, Microsoft GDK (Oct 2025 Update #1+), Godot 4.7.1, Partner Center account | Official Microsoft source-only GDExtension (GDK, Xbox Services, PlayFab, GameInput). v0.2.0 (2026-07-30) added .NET; v0.3.0 renamed `GDK*` classes → `Xbox*` | **Start here for fastest technical proof** |
| **B. Retail Xbox Developer Mode (UWP)** | **Xbox One / Series X\|S console** in Dev Mode | Retail console + Xbox Dev Mode app + Partner Center developer account + activation at partner.microsoft.com/xboxconfig/devices; Windows PC + Visual Studio for UWP deployment | ⚠️ Godot 4 has **no official UWP export**; legacy UWP route only. Options: community UWP fork/wrapper or web/HTML5 shell inside UWP | **Test with a tiny UWP hello-world first; plan Godot packaging experiment separately** |
| **C. ID@Xbox / XRAD + GDKX** | **Xbox Series X\|S console** (native) | ID@Xbox partner onboarding, GDKX under NDA, XRAD dev-kit activation or dedicated dev kit; console middleware like W4 Games for Godot | Godot console ports are done via middleware/ID@Xbox (Godot Foundation doesn't ship console export templates) | **Long-term console path — start registration in parallel** |

Microsoft's sample is explicitly **XBOX on PC only** — it does **not** cover Series X|S / Xbox One.
Console Godot requires ID@Xbox + console SDK/middleware (see https://godotengine.org/consoles/).

## What lives here
- `docs/PLAN.md` — routes, decision points, recommended order, what to ask the commander / MS rep
- `docs/DEV-MODE-SETUP.md` — retail Xbox Developer Mode activation + UWP deployment checklist
- `docs/GODOT-EXPORT-PIPELINE.md` — Godot 4.7.1 project prep, GDK sample integration, export & CI
- `docs/TEST-MATRIX.md` — what "tested on Xbox" means (controller, suspend, perf, store)
- Issues: use GitHub issues for each blocker/decision (dev account, GDK version, sample build, UWP experiment)

## Current state (2026-12-23)
- **Commander's Xbox is already in Developer Mode** — console testing can start **next week**.
- Repo created; plan + checklists written. No console build yet — next actions are in `docs/PLAN.md`.

### Immediate plan for next week (console is in Dev Mode)
1. **UWP smoke deploy** (non-Godot): minimal Visual Studio UWP blank app → pair PC with the console
   (Device Portal / Visual Studio deploy) → launch from Dev Home, verify gamepad. Proves account +
   network + Dev Home before touching Godot.
2. **Godot UWP experiment**: tiny Godot scene (sprite + gamepad + quit) → test community UWP build or
   HTML5-in-UWP WebView wrapper → deploy → measure startup/gamepad. Go/no-go for the console pipeline.
3. **Route A (Xbox on PC, official GDK sample)**: if a Windows PC with Visual Studio + GDK is
   available, build `microsoft/XBOX-Godot-Sample` with Godot 4.7.1 and validate the official
   GDK/Xbox-services path (sign-in, GameInput) in parallel.
4. Record console model, OS version, Dev Home IP, Partner Center device entry in `docs/DEV-MODE-SETUP.md`.

- Fleet build pipeline (art/audio/models) is coming up separately: Christine (2× P100 + P4) for
  reasoning/QA + visual QA; ThinkTank for orchestrator/vision QA; asset creation on the big GPUs.

## Links
- Official sample: https://github.com/microsoft/XBOX-Godot-Sample
- MS article: https://developer.microsoft.com/en-us/games/articles/2026/07/xbox-godot-sample-v0-2-0
- GDK + Godot docs: https://devdocs.xbox.com/build/gdk-and-engines/godot
- Godot console porting: https://godotengine.org/consoles/
- Xbox Dev Mode (UWP): https://learn.microsoft.com/en-us/windows/uwp/xbox-apps/devkit-activation
- XRAD vs UWP Dev Mode: https://docs.xbox.com/home/setup-install/retail-console-dev-kits
