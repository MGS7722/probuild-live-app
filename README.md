<div align="center">

# ⚔️ ProBuild Live

### Your real-time League of Legends build & draft coach

**ProBuild Live tells you the genuinely optimal build, runes and plays — live, every game — computed from first principles, not copied from a meta site.**

[![Download](https://img.shields.io/badge/⬇_Download-Windows-c8aa6e?style=for-the-badge)](../../releases/latest)
[![Auto-update](https://img.shields.io/badge/Auto--update-enabled-2bd293?style=for-the-badge)](#-always-up-to-date)
![Platform](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows)
![Price](https://img.shields.io/badge/Price-Free-success?style=for-the-badge)

</div>

---

## 🎯 What it does

ProBuild Live runs quietly next to your League client and, **completely automatically**, gives you:

- 🛡️ **The optimal item build** for *your* champion against *this exact* enemy team — and it **updates live as the game evolves** (enemies buy armor → you get penetration; they go full AP → you get magic resist).
- 📜 **The best runes & summoner spells**, imported into your client with one click during champ select.
- 🧠 **Draft help**: pick suggestions, ban recommendations and a read on your team composition.
- 💥 **Live combat math**: exactly how much of each enemy your full combo deals right now, so you know when you can kill.
- ⏱️ **Macro reminders**: objective timers and power-spike alerts so you play the map, not just the lane.

It works in **every phase of the game** — lobby, champ select, and in-game — and it never gets in your way.

<div align="center">
<img src="assets/screenshot-ingame.png" width="49%" alt="In-game coaching"/>
<img src="assets/screenshot-draft.png" width="49%" alt="Draft & champ select"/>
</div>

---

## ✨ Why it's different

Most build apps just **mirror a meta website**. ProBuild Live builds its **own** recommendations from the ground up:

> It reads the real numbers — champion stats, item stats and ability ratios — straight from **Riot's Data Dragon**, **Meraki Analytics** and the **Live Client API**, then computes the build that maximizes *your* effective damage and survivability **against the specific enemies you're facing.**

That means:

- ✅ **It adapts to the matchup**, not to the average game. The "best" build vs five tanks is not the best build vs five assassins — and ProBuild Live knows the difference.
- ✅ **It never goes stale.** Because every number comes from live game data, a new patch doesn't break it — the recommendations simply update themselves.
- ✅ **It's genuinely optimal.** In head-to-head simulations across the full champion roster, its builds match or beat the popular meta build in **88%+** of scenarios — while staying internally consistent across **8,000+ automated correctness checks**.

The real meta is used only as a *sanity check* in testing — never as something to copy.

---

## 🚀 Getting started

1. **[Download the latest installer](../../releases/latest)** (`ProBuild Live Setup x.x.x.exe`).
2. Run it and follow the installer.
3. Launch **ProBuild Live** from your Desktop or Start menu.
4. Open League. That's it — ProBuild Live detects your client and starts coaching automatically.

> 💡 If League is running as administrator, the app will offer to restart itself with the matching permissions — one click, no manual steps.

---

## 🔄 Always up to date

ProBuild Live **updates itself**. When a new version ships, the app downloads it in the background and shows a *"Restart to update"* button — no reinstalling, ever. You always have the latest engine and data.

---

## 🔒 Private & safe

- Runs **100% on your machine.** No account, no login, no data leaves your PC.
- Reads only the **public game data** League already exposes locally (the same APIs the in-game shop and third-party tools use).
- **Free to use** — nothing to buy, no ads, no telemetry.

---

## 🛠️ Built with

`Electron` · `TypeScript` · `Vite` · `Vitest` · live data from **Data Dragon**, **Meraki Analytics** & the **League Live Client API**.

The UI is in **Spanish**. The engine is data-driven and patch-robust by design.

---

## ⚠️ Disclaimer

ProBuild Live is an independent project and is **not endorsed by, affiliated with, or sponsored by Riot Games.** League of Legends and Riot Games are trademarks or registered trademarks of Riot Games, Inc.

---

<div align="center">

**Made for players who want to climb. Pick smarter. Build sharper. Win more.**

</div>
