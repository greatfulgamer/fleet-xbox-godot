# Xbox test matrix — what "tested on Xbox" means

| Area | Check | Pass criteria | Notes |
|---|---|---|---|
| Boot | App launches from Dev Home / Xbox app in < X s | No crash, visible title | record cold/warm start |
| Input | Gamepad: sticks, triggers, bumpers, D-pad, A/B/X/Y, Start/Back | All mapped, no stuck input | controller test scene in Godot |
| Display | 1080p / 4K, safe area, fullscreen | No clipping/letterbox issues | |
| Performance | FPS + frame time on target console/PC | Meets game target; no hitching | log average / 1% low |
| Audio | Music + SFX | No dropouts | |
| Save | Save/load + suspend/resume mid-game | State survives | Dev Mode suspend behavior |
| Network | Online services/sign-in (if used) | PlayFab/Xbox services login | Route A uses GDK/Xbox Services |
| Packaging | Clean install/update/uninstall | Repeatable from CI artifact | |
| Stability | 30-min soak | No crash/leak | |
| Localization | Text fit on TV | No overflow | |

QA seats (planned):
- **Christine** — visual QA / second pair of eyes; can halt the build loop on bad output (Dauntless
  battery H-gates: no fabrication, no rubber-stamp).
- **ThinkTank** — orchestrator + vision QA over RDP screenshots / builds when moved to site 1.
