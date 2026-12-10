# GhostPin HUD + SaveVault Time-Machine

[![Get GhostPin on itch.io](https://img.shields.io/badge/Get_GhostPin_on_itch.io-%245.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/ghostpin-hud-savevault)
[![Platform Windows 10/11](https://img.shields.io/badge/Platform-Windows_10%2F11_64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://yjynkiaw.itch.io/ghostpin-hud-savevault)
[![Pure External Win32](https://img.shields.io/badge/Win32_Safe-0_Bytes_Memory_Access-2EA44F?style=for-the-badge)](https://yjynkiaw.itch.io/ghostpin-hud-savevault)
[![GitHub Issues](https://img.shields.io/badge/Feedback_%26_Support-GitHub_Issues-24292F?style=for-the-badge&logo=github)](https://github.com/Aa8601213213/ghostpin-hud-savevault/issues)

> **Transparent Click-Through Map Overlay (`Alt+M` / `Alt+X`) + Anti-Cloud-Overwrite Save Backup Time-Machine & No-Admin C-to-D NTFS Junction Mover.**  
> **Built for *Elden Ring*, *Black Myth: Wukong*, *Monster Hunter Wilds*, *Baldur's Gate 3*, *Cyberpunk 2077*, and 24+ PC games.**

![GhostPin HUD + SaveVault Banner](./itch_banner_en_1280x720.png)

---

## Why GhostPin HUD + SaveVault?

Single-monitor PC gamers face two universal headaches:
1. **Alt-Tabbing to check interactive maps/guides** stutters games, breaks immersion, and forces you to lose track of explored bosses, collectibles, and puzzle routes.
2. **Corrupted saves & accidental Steam Cloud overwrites** wipe dozens of hours—while bloated `AppData` save folders silently eat up C: drive SSD space.

**GhostPin HUD + SaveVault** solves both in one **lightweight, portable Win32 utility**—zero Overwolf, zero Electron, zero memory hooks, and a clean **`$5.99` one-time license**.

👉 **[Download GhostPin HUD + SaveVault on itch.io ($5.99 One-Time)](https://yjynkiaw.itch.io/ghostpin-hud-savevault)**

---

## Key Capabilities

### 1. GhostPin Overlay HUD (`Alt+M` / `Alt+X`)
- **Paste any clipboard screenshot/map** (`Ctrl+V`) or load local map PNGs/guides directly onto a floating borderless canvas.
- **Scroll-zoom & pan**, then drop auto-saved **Teal Checkmark (`✓`)** and **Amber Star (`★`)** pins to track cleared bosses, shrines, and hidden loot.
- **`Alt+M` Instant Show/Hide:** Uses true `SW_HIDE` for **0% CPU** when tucked away—zero Alt-Tab stutter on single-monitor rigs.
- **`Alt+X` 100% Mouse Click-Through:** Uses native `WS_EX_LAYERED | WS_EX_TRANSPARENT` so clicks pass straight into your game while the map remains visible.

### 2. SaveVault Time-Machine (Anti-Cloud-Overwrite Protection)
- **Auto-detects 24+ hit PC games** (*Black Myth: Wukong*, *Elden Ring*, *Monster Hunter Wilds*, *Baldur's Gate 3*, *Cyberpunk 2077*, *Palworld*, *Terraria*, etc.) plus any custom save folder you add.
- **5-Second Write-Idle Auto-Snapshots:** Watches for game save writes and creates clean versioned snapshots automatically once writing settles.
- **Mandatory `pre_rollback_safety.zip`:** Before restoring any older save, SaveVault automatically snapshots your current state first so you can never lose progress on an accidental rollback.

### 3. No-Admin C-to-D Save Junction Mover (`mklink /J`)
- Free up C: drive space safely without breaking game paths!
- Copies your save directory to D: (or any secondary drive), **verifies 100% byte-count parity**, and replaces the original folder with a transparent **NTFS directory junction (`mklink /J`)**—with **no Administrator rights required** and **one-click restore** back to C:.

### 4. Auto Bilingual UI (`EN / 中文` with `F11`)
- Automatically detects your Windows UI language on launch and supports instant `F11` switching between **English** and **Simplified Chinese**.

---

## Pure External Win32 Guarantee

<img src="./itch_cover_630x500.png" alt="GhostPin HUD + SaveVault Cover" width="380" align="right" />

- **0 bytes** read from or written to any game process memory
- **0 DLL injections** and **0 kernel drivers**
- **0 keyboard hooks** (uses official Windows `RegisterHotKey` API) and **0 simulated inputs**
- **Standalone portable Windows 10 / 11 executable** — zero ads, zero Overwolf, zero cloud account lock-in.

<br clear="all" />

---

## Quick FAQ

**Q: Is it safe for games with anti-cheat (e.g., Elden Ring EAC)?**  
Yes. GhostPin never attaches to, reads, or injects into any game process. Its overlay uses standard Win32 `WS_EX_LAYERED | WS_EX_TRANSPARENT` windows and `RegisterHotKey`, while SaveVault only operates on local save files on disk.

**Q: Can moving saves from C: to D: corrupt my files?**  
No. The C-to-D Junction Mover copies all files first, verifies 100% byte-count parity, and only then swaps in the NTFS junction (`mklink /J`)—with a one-click revert button back to C:.

**Q: Where do I get updates or report a game save path?**  
Submit requests or bug reports anytime via **[GitHub Issues](https://github.com/Aa8601213213/ghostpin-hud-savevault/issues)**.

---

<div align="center">

[![Download GhostPin on itch.io](https://img.shields.io/badge/Download_GhostPin_on_itch.io-%245.99_One--Time-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://yjynkiaw.itch.io/ghostpin-hud-savevault)

</div>
