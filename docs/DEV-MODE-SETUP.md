# Retail Xbox Developer Mode — setup checklist

Prepared from Microsoft Learn (Xbox Developer Mode activation / FAQ, XRAD vs UWP Dev Mode).
Use this when sitting at the console with the commander's account.

## Prerequisites
- [ ] Retail Xbox One / Series X|S console connected to network + display
- [ ] Microsoft account with **Partner Center app developer account** (free registration possible)
- [ ] Windows PC with Visual Studio (UWP workload) + Windows Device Portal access on same LAN
- [ ] Note: Dev Mode disables retail games/apps until you switch back ("Leave developer mode")

## Activation steps
1. On console: Microsoft Store → search **Xbox Dev Mode** → install → launch.
2. Note the **activation code** shown.
3. On PC: sign in to https://partner.microsoft.com/dashboard with the developer account.
4. Open https://partner.microsoft.com/xboxconfig/devices and enter the code.
5. Agree and activate → console shows progress, restarts into **Dev Home**.
6. From Dev Home you can switch back to Retail Mode; console appears in Partner Center devices.

## First smoke test (non-Godot)
- [ ] Create a minimal UWP app in Visual Studio (blank app)
- [ ] Pair Visual Studio with the Xbox (Device Portal / "Deploy to Device")
- [ ] Confirm app launches from Dev Home and responds to gamepad input
- [ ] Record device name, IP, OS version, Dev Mode status

## Godot experiment (after UWP smoke test)
- [ ] Identify current Godot 4 → UWP options (community fork vs HTML5-in-WebView UWP shell)
- [ ] Build a tiny Godot scene (sprite + gamepad input + exit)
- [ ] Wrap/package as UWP, deploy, measure startup + input latency
- [ ] Document whether it is viable for the fleet pipeline; log blockers as issues

## Security / hygiene
- [ ] Do not share activation codes; each console activation consumes a Partner Center slot
- [ ] Keep dev account credentials in the password manager (not in repo/chat)
- [ ] Record sandbox IDs, app identity, certificate steps in this doc (no secrets)
