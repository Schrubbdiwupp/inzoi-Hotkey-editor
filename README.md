# inZOI Hotkey Editor (F6 Editor)

**English** · [Deutsch](#deutsch)

A small Windows tool for **inZOI** modders and players:

- **Mod hotkeys** – lists the hotkeys of **all installed UI mods**, shows **duplicates**, and lets you give any mod a new key combination **with Ctrl / Alt / Shift** (e.g. `Shift+F2`). Press the keys, click *Apply*, done.
- **Key guide (F6)** – edit the texts of the in-game key guide, hide rows and **add your own rows with real key icons** (e.g. `[Shift] + [F2]  Liveslider`) – one click adds all your mod hotkeys. The tool builds an override pak for the `~mods` folder.

> **Good to know:** the **Mod hotkeys** tab needs **nothing** but your mods folder – no .usmap, no AES key, no extra tools.
> Those are **only** needed for the optional F6 key guide editor.

## Mod hotkeys – how it works

Every UI mod has a plain-text `ui/<app>/uimod_manifest.json` with its `keybind` trigger. This file is **not** part of the mod's checksum list, so it can be changed safely. The editor:

- scans `Documents\inZOI\Mods` (also nested CurseForge folders) and lists key, mod, window and other triggers,
- marks duplicates red – windows that a mod has switched off in `uimod_apps.json` don't count,
- writes the new combination (`"key": "F2", "modifiers": ["Shift"]`), backing up the original first (*Original* button restores it),
- remembers your keys: if a mod update overwrites them, *Re-apply my keys* puts them back,
- **optional:** with the Zoi Terminal mod's `zoi-game.ps1` (gamelink) the mod is reloaded in the running game (`uimod.remount`), so the new key works immediately. Without it, the key works after the next game start.

Only `Ctrl`, `Alt` and `Shift` are allowed as modifiers and the combination must match exactly – `Shift+F2` and `F2` can belong to two different mods.

## Key guide (F6) – optional

Only this part needs extra tools (not included):

| What | How to get it |
|---|---|
| `retoc.exe` | https://github.com/trumank/retoc/releases |
| `UAssetGUI.exe` | https://github.com/atenfyr/UAssetGUI/releases |
| mapping file `.usmap` matching your game version | Install [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases), start the game, press **Ctrl + Num 6**. The file appears in `...\BlueClient\Binaries\Win64\ue4ss\` – click *Find automatically* in the settings and the app picks it up. Make a new one after every inZOI update. |
| the game's AES key | Drag `inZOI-Win64-Shipping.exe` (in `...\BlueClient\Binaries\Win64\`) onto [AESDumpster](https://github.com/GHFear/AESDumpster/releases) and paste the key (`0x...`) into the settings. |

Steps: *Load original from game* → edit texts / untick rows / *+ Add row* or *Add mod hotkeys* → *Install* → start the game. The normal F6 menu is the **top view** page; new rows go on all pages by default. *Remove override* brings the original back.

**After every inZOI update** (important):
1. The old key guide pak no longer matches the game and **can crash inZOI while loading**. The app shows *Override is older than the game* in red – click *Remove override* (or start the game once without it).
2. Make a **fresh .usmap** (UE4SS, **Ctrl + Num 6**). The new file has a different name; the app picks the newest one by itself on the next start.
3. *Load original from game* → *Install*. Your changes are kept.

If the key list shows **"?"** for the game keys, your .usmap is older than the game (e.g. inZOI 0.12 changed the key widget). The app then reads the key names directly, shows a red note and **blocks *Install*** – a pak built with a wrong mapping could crash the game.

## Settings

On the first start the app looks for the game (Steam libraries), the mods folder, the tools next to the exe and a UE4SS-made .usmap in the game folder. It only opens the **Settings** tab if the mods folder is missing – the F6 tools are optional and shown in grey when missing. Every path has a `...` button. Language: German / English (follows Windows, switch with the `EN`/`DE` tab). Settings are stored in `f6editor.ini` next to the exe, working files in `data\`.

## Building

Visual Studio 2022 (C++17, v143), `F6Editor.vcxproj`, Release x64. Uses [Dear ImGui](https://github.com/ocornut/imgui) 1.91.9b (DX11 + Win32) and [nlohmann/json](https://github.com/nlohmann/json) 3.11.3, both MIT, included in `external/`.

Command line (no window): `F6Editor.exe --load | --install | --remove | --hotkeys` → log in `data\letzter_lauf.log`.

---

## Deutsch

Ein kleines Windows-Werkzeug für **inZOI**:

- **Mod-Hotkeys** – listet die Tasten **aller installierten UI-Mods**, zeigt **doppelte Belegungen** und gibt jedem Mod per Tastendruck eine neue Kombination **mit Strg / Alt / Shift** (z. B. `Shift+F2`).
- **Tastenhilfe (F6)** – Texte der Tastenhilfe im Spiel ändern, Zeilen ausblenden und **eigene Zeilen mit echten Tastensymbolen hinzufügen** (z. B. `[Shift] + [F2]  Liveslider`) – ein Klick übernimmt alle Mod-Hotkeys. Das Werkzeug baut dafür ein Override-Pak für den `~mods`-Ordner.

### Mod-Hotkeys

Jeder UI-Mod hat eine Klartext-Datei `ui/<app>/uimod_manifest.json` mit seinem `keybind`. Sie steht **nicht** in der Prüfsummenliste des Mods und darf geändert werden. Der Editor liest alle Mods in `Dokumente\inZOI\Mods` (auch verschachtelte CurseForge-Ordner), markiert Doppelte rot, sichert vor dem Ändern das Original (Knopf *Original*) und merkt sich deine Tasten – überschreibt ein Mod-Update sie, trägt *Wünsche erneut anwenden* sie wieder ein. Optional lädt er den Mod mit dem `zoi-game.ps1` (gamelink) des Zoi-Terminal-Mods sofort im laufenden Spiel neu; sonst gilt die neue Taste ab dem nächsten Spielstart.

### Tastenhilfe (F6)

**Optional.** Nur dieser Teil braucht zusätzlich `retoc.exe`, `UAssetGUI.exe`, eine zur Spielversion passende `.usmap` und den AES-Schlüssel des Spiels (nicht enthalten). Für die Mod-Hotkeys brauchst du davon **nichts**.
- **.usmap:** [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) installieren, Spiel starten, **Strg + Num 6** drücken. Die Datei landet in `...\BlueClient\Binaries\Win64\ue4ss\`, in den Einstellungen auf *Automatisch suchen* klicken. Nach jedem inZOI-Update neu erzeugen.
- **AES-Schlüssel:** `inZOI-Win64-Shipping.exe` auf [AESDumpster](https://github.com/GHFear/AESDumpster/releases) ziehen und den Schlüssel (`0x...`) in den Einstellungen einfügen.

Ablauf: *Original aus Spiel laden* → Texte ändern / Haken entfernen / *+ Zeile hinzufügen* oder *Mod-Tasten übernehmen* → *Ins Spiel* → Spiel starten. Das normale F6-Menü ist die Seite **Draufsicht**. *Override entfernen* stellt das Original wieder her.

**Nach jedem inZOI-Update** (wichtig):
1. Das alte Tastenhilfe-Pak passt nicht mehr zum Spiel und **kann inZOI beim Laden abstürzen lassen**. Die App zeigt dann rot *Override ist älter als das Spiel* – *Override entfernen* klicken.
2. Eine **frische .usmap** erzeugen (UE4SS, **Strg + Num 6**). Die neue Datei heißt anders; die App nimmt beim nächsten Start selbst die neueste.
3. *Original aus Spiel laden* → *Ins Spiel*. Deine Änderungen bleiben erhalten.

Zeigt die Tastenliste **„?“** bei den Spieltasten, ist die .usmap älter als das Spiel (z. B. hat inZOI 0.12 das Tasten-Widget geändert). Die App liest die Tastennamen dann direkt, zeigt einen roten Hinweis und **sperrt *Ins Spiel*** – ein Pak mit falschem Mapping könnte das Spiel abstürzen lassen.

### Einstellungen

Beim ersten Start sucht die App Spiel (Steam), Mod-Ordner und Werkzeuge selbst und öffnet die **Einstellungen**, falls etwas fehlt. Jeder Pfad hat einen `...`-Knopf, die Sprache folgt Windows oder wird per `DE`/`EN` umgeschaltet. Überall gibt es Tooltips.

Made by **Schrubbi** (Schrubbdiwupp) · MIT License (see `LICENSE`, third-party notices in `THIRD_PARTY_LICENSES.txt`).

## Download

Ready-to-use exe: see [Releases](https://github.com/Schrubbdiwupp/inzoi-Hotkey-editor/releases). Unzip anywhere, start `F6Editor.exe`. / Fertige exe unter *Releases*: entpacken, `F6Editor.exe` starten.
