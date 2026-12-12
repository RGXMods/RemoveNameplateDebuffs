<div align="center">

<img src="media/rnd_logo.png" alt="Remove Nameplate Debuffs logo" width="144">

# <span style="color:#e74c3c">R</span>emove <span style="color:#e74c3c">N</span>ameplate <span style="color:#e74c3c">D</span>ebuffs<span style="color:#e74c3c">!</span>

### <span style="color:#e67e23">Clean enemy nameplates, on every supported client</span>

[![Release](https://img.shields.io/github/v/release/RGXMods/RemoveNameplateDebuffs?style=for-the-badge&logo=github&color=e74c3c)](https://github.com/RGXMods/RemoveNameplateDebuffs/releases)
[![WoW Retail](https://img.shields.io/badge/WoW-Retail-148eff?style=for-the-badge&logo=worldofwarcraft&logoColor=white)](https://worldofwarcraft.blizzard.com/)
[![License](https://img.shields.io/github/license/RGXMods/RemoveNameplateDebuffs?style=for-the-badge&color=2dc26b)](LICENSE)

[![CurseForge](https://img.shields.io/badge/CurseForge-Download-f16436?style=flat-square&logo=curseforge&logoColor=white)](https://www.curseforge.com/wow/addons/remove-nameplate-debuffs)
[![Wago](https://img.shields.io/badge/Wago-Download-b96ad9?style=flat-square)](https://addons.wago.io/addons/remove-nameplate-debuffs)
[![Discord](https://img.shields.io/badge/Discord-RealmGX-5865f2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/N7kdKAHVVF)

**[Features](#features) | [Installation](#installation) | [Commands](#commands) | [Compatibility](#compatibility) | [Support](#support)**

</div>

---

## <span style="color:#e74c3c">What Is RND?</span>

**RND** removes debuff icons from enemy nameplates so the plate shows the
target, its health, and your own cast information without a wall of auras.
It installs and works immediately; every behavior is a single toggle.

One package serves Retail, WoW Forever, Classic Era, Anniversary/TBC, and
Mists. The separate Forever and Classic downloads are retired.

## <span style="color:#e74c3c">Features</span>

| | Feature | What it provides |
|---|---|---|
| | **Clean nameplates** | Removes enemy debuff icons from the nameplate aura row |
| | **Zero configuration** | Works as soon as the addon is enabled |
| | **Nameplate addon support** | Blizzard default, ElvUI, KUI Nameplates, and TidyPlates |
| | **Runtime compatibility** | One package selects the right behavior per client |
| | **Persistent settings** | Enabled state and minimap visibility survive reloads |
| | **Twelve client locales** | Native text for every supported WoW language, with English fallback |
| | **Defensive error handling** | Nameplate code paths are guarded so a single frame cannot break the rest |

> Plater support is partial. Plater owns its own aura rendering, so some
> configurations keep their debuff display.

## <span style="color:#e74c3c">Commands</span>

```text
/rnd                 # Shows available commands
/rnd on | enable     # Enables debuff removal
/rnd off | disable   # Disables debuff removal
/rnd status          # Shows the current addon state
/rnd test            # Tests addon behavior
/rnd icon on | off   # Shows or hides the minimap icon
```

## <span style="color:#e74c3c">Compatibility and Requirements</span>

RND supports these clients from one package. The interface values live in
[`RemoveNameplateDebuffs.toc`](RemoveNameplateDebuffs.toc), which is the
source of truth.

- **Retail** — `120107`, `120105`
- **WoW Forever** — `16001`
- **Classic Era** — `11509`
- **Anniversary / TBC** — `20506`
- **Mists of Pandaria Classic** — `50504`
- [RGX-Framework](https://github.com/RGXMods/RGX-Framework) 2.19.0 or later is required.

## <span style="color:#e74c3c">Installation</span>

1. Install RND from [CurseForge](https://www.curseforge.com/wow/addons/remove-nameplate-debuffs), [Wago](https://addons.wago.io/addons/remove-nameplate-debuffs), or [GitHub Releases](https://github.com/RGXMods/RemoveNameplateDebuffs/releases).
2. Install the required [RGX-Framework](https://github.com/RGXMods/RGX-Framework) dependency if your addon manager does not resolve it automatically.
3. Launch your client and enable both addons in the AddOns menu.
4. Target an enemy and confirm the debuff row is gone. Use `/rnd status` if it is not.

Manual installs belong in the client's `Interface/AddOns` folder. If you used
an older Forever or Classic download, remove that folder first; the current
package replaces it.

## <span style="color:#e74c3c">Configuration</span>

RND is intentionally small: one enabled state, the minimap icon, and the
client-specific handling behind them. Toggle the addon with `/rnd on` or
`/rnd off`, and hide the minimap icon with `/rnd icon off`.

If a nameplate addon draws its own auras, RND cannot remove them. Disable that
addon's aura display or check whether it offers its own debuff filter.

## <span style="color:#e74c3c">Troubleshooting</span>

- **Debuffs still show** — run `/rnd status`; a Plater or custom nameplate layout may be drawing its own auras.
- **Nothing changed after enabling** — `/reload`, then recheck with `/rnd test`.
- **Minimap icon is missing** — `/rnd icon on`.
- **Errors after a patch** — update RND and RGX-Framework together.

## <span style="color:#e74c3c">Support</span>

- **Discord:** [RealmGX](https://discord.gg/N7kdKAHVVF)
- **Issues and source:** [GitHub](https://github.com/RGXMods/RemoveNameplateDebuffs)
- **Development:** [GitLab](https://gitlab.dicematrix.cloud/rgxmods/warcraft/RemoveNameplateDebuffs)

## <span style="color:#e74c3c">License</span>

See [`LICENSE`](LICENSE).

---

<div align="center">

**Part of the [RealmGX](https://realmgx.com) community project.**

</div>
