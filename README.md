
---
> READ THE ENTIRE DESCRIPTION BEFORE COMMENTING
---

## 🚀 ABOUT SNTE

SNTE is available on the [workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1308262997)!

SNTE is a preventive security script against the use of exploit menu on your server, originally imagined by Meepen and then completely recoded by Maks et Zaros SNTE will be able to protect your server from the horde of young cheaters who try to exploit security holes through addons that are too old or poorly developed on the workshop and gmodstore.


SNTE works 	<ins>**quickly**</ins> and <ins>**smoothly**</ins> to capture as many dubious users as possible, you don't have a complicated menu, everything is set up to work without requiring too much fine-tuning.

## ✨ FEATURES

SNTE offers a wide range of features such as :
* Malicious net simulation to catch the cheaters.
* Automatic banning at the call of a suspicious net.
* Basic protection against the ulx luarun used excessively by hackers to exploit the backdoor. You can choose whether or not to enable security using the convar: `snte_luarunprotect 0/1 (default for "1" prevent security risk)`
* You can customize the player ban reason using the following convar: `snte_banreason yourcustomreason`. Default: `(SNTE) Network exploit detected!`

### Compatibility

Semi-automatic compatibility with different ban systems. Use the following convars to change the SNTE ban system.

| System | Convar | Description |
|---|---|---|
| Auto | `snte_bansystem auto` | Automatically detects and uses your ban system. Falls back to `base` if no compatible system is detected. |
| Base | `snte_bansystem base` | Default GMod method (ban by SteamID) with a custom reason. |
| [ULX](https://github.com/TeamUlysses/ulx) | `snte_bansystem ulx` | Uses the ULX ban system. |
| [FADMIN](https://github.com/FPtje/DarkRP) | `snte_bansystem fadmin` | Uses the FAdmin ban system. |
| [GEXTENSION](https://www.gmodstore.com/market/view/gextension-the-all-in-one-package-for-your-community/discussion?page=2) | `snte_bansystem gextension` | Uses the GExtension ban system. |
| [GBAN](https://www.gmodstore.com/market/view/global-ban-simple-way-to-ban-globally-gban) | `snte_bansystem gban` | Uses the GBan ban system. |
| [SAM](https://www.gmodstore.com/market/view/sam) | `snte_bansystem sam` | Uses the SAM ban system. |
| [SADMIN](https://www.gmodstore.com/market/view/sadmin-the-best-admin-mod) | `snte_bansystem sadmin` | Uses the SAdmin ban system. |
| [LYN](https://www.gmodstore.com/market/view/lyn) | `snte_bansystem lyn` | Uses the Lyn ban system. |
| [NOVA DEFENDER](https://github.com/Freilichtbuehne/nova-defender) | — | No dedicated convar listed. |

## 📦 SOURCEBAN SNTE
### The source ban has <u>not been updated for 4 years</u>. Former project not continued in which SNTE participated (JSON FORMAT):

👉 [Source Ban - SNTE](https://github.com/YohSambre/snte_sourceban)

Here is a submerged part of the iceberg that is SNTE in terms of banning list, the totality of steamid registered in this list are legitimate bans (No Freeban)
