# Plan — Godot → Xbox (2026-12-23)

**Update:** console is already in **Developer Mode**; on-site testing starts **next week**.

## Recommendation (order of work)
1. **Route A first (Xbox on PC, official GDK sample)** — lowest risk, official code, can be tested on
   the commander's Windows PC via the Xbox app/GDK; validates Godot→GDK toolchain, input, packaging.
2. **In parallel: activate retail Xbox Developer Mode (Route B)** — free with Partner Center dev
   account; gives a real console test surface (UWP). Verify with a trivial UWP app before touching
   Godot packaging.
3. **Decide on console ambition (Route C)** — if Series X|S native is wanted, start ID@Xbox
   registration now (it gates XRAD/dev kit + GDKX). Without ID@Xbox, the retail Dev Mode UWP route is
   the only console testing channel.
4. **Only after A/B are validated**: invest in a Godot UWP export experiment (community fork or
   wrapper) and a repeatable CI build.

## Route A — XBOX on PC (GDK + Godot sample)
- Repo: `microsoft/XBOX-Godot-Sample` — source-only reference with GDExtension addons for GDK, Xbox
  Services (sign-in, achievements), PlayFab, GameInput; works from GDScript and C#/.NET.
- Requirements: Godot **4.7.1-stable** (default/tested in CI), Microsoft GDK (Oct 2025 Update #1 or
  newer; build-time edition selector), Windows PC dev environment, Partner Center product with
  appropriate device rows.
- Test surface: Xbox app on Windows PC ("XBOX on PC"). Not console.
- Deliverables: sample project builds; our Godot project with addons; input test (gamepad); package
  and launch checklist.

## Route B — Retail Xbox Developer Mode (UWP)
Steps (from Microsoft Learn):
1. On Xbox: install **Xbox Dev Mode** app from Microsoft Store, launch it, note the activation code.
2. Register/sign in with a **Partner Center** app developer account.
3. Go to `https://partner.microsoft.com/xboxconfig/devices`, enter the code, agree & activate.
4. Console restarts in Developer Mode (Dev Home). Switch back via "Leave developer mode".
5. From Windows PC: deploy UWP apps via Visual Studio / Windows Device Portal; sign in on console.

UWP/Godot reality check:
- Godot 4 removed/never shipped official UWP export; the legacy route is a community fork or
  wrapping the game (e.g., HTML5 export in a UWP WebView shell) — to be evaluated, not assumed.
- Publishing UWP games requires ID@Xbox or Xbox Live Creators Program. Dev Mode is testing only.
- **First experiment:** deploy a trivial UWP app to the console (proves account + network + Dev Mode
  works), then test a Godot-generated build wrapper.

## Route C — ID@Xbox / XRAD (true console GDKX)
- Requires ID@Xbox onboarding (`https://developer.microsoft.com/games/publish/`), GDKX access (NDA),
  and a dev kit / XRAD-enabled retail console (XRAD requires ID@Xbox).
- Godot on consoles: Godot Foundation does not ship console templates; console ports go through
  middleware providers (e.g., W4 Games) or custom GDKX integration. See `godotengine.org/consoles/`.
- This is the only path to *shipping* on Series X|S.

## Decisions needed from commander
- Which Xbox model/generation is the test console?
- Does the dev account have Partner Center access (for Dev Mode + Xbox on PC GDK), or only an Xbox
  network account?
- Is a Windows PC with Visual Studio + GDK available, or do we dual-boot / use a VM?
- Target: prototype testing (Dev Mode/UWP or Xbox-on-PC), or eventual store publishing (ID@Xbox)?

## Risks
- UWP is legacy; Godot 4 UWP packaging is unsupported and may need a wrapper/fork.
- GDK sample is "XBOX on PC" — don't expect console builds from it.
- Partner Center device activations are limited; don't burn them on random accounts.
- Console certification/store is a long lead-time item — start paperwork early if publishing matters.
