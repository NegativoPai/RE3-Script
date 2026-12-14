# BESTA FERA SCRIPT (RE3 Remake)

Modular REFramework Lua toolkit for **Resident Evil 3 Remake**, by **NegativoPai**.
Pick only the addons you want in your mod manager. Every addon changes the real game state through the game's own functions, not just the numbers on the HUD.

**[Download the latest release](../../releases/latest)** (`BESTA FERA SCRIPT v9.6.zip`).

> Built and tested on the **Game Pass / Microsoft Store** version (ray tracing build). The scripts do not replace any game file, so they should also work on Steam with REFramework, but that was not tested yet.

## Requirements

- [REFramework](https://github.com/praydog/REFramework) for RE3
- A mod manager. The package works with both:
  - [Fluffy Mod Manager](https://www.fluffyquack.com/)
  - **BestaFera ModMenu**, NegativoPai's own mod manager (coming soon), which reads the same format and adds backups and profiles

## Installation

1. Install REFramework for RE3 in the game folder.
2. Add `BESTA FERA SCRIPT v9.6.zip` to your mod manager:
   - **Fluffy:** drag the zip in, enable **BESTA FERA SCRIPT** (the base), click **+** and tick the addons you want.
   - **BestaFera ModMenu:** *Import .zip*, then tick the base and the addons you want.
4. In game, press **Insert** to open the panels.

Game Pass: point the mod manager to the game's `Content` folder (e.g. `XboxGames\RESIDENT EVIL 3\Content`).

## Addons

| Addon | What it does | Status |
|---|---|---|
| Base | main panel, **F8** pauses enemy modules, live performance meter | tested |
| Hitkill | one-hit kills; headshot-only and spare-Nemesis options | tested |
| Invincibility | real invincibility, removes parasite and poison | tested |
| Infinite Magazine | the weapon in your hands never runs out; can be locked to one weapon | tested |
| Teleport | 3 saved positions, kept between sessions | tested |
| Resizer | enemy body size; spares every Nemesis form | tested |
| Tame Nemesis | the stalker Nemesis stops attacking and targeting you | tested |
| Shop Points | points for the in-game Bonus Shop (does not touch paid DLC) | tested |
| Mr. Charlie Hunter | giant bobbleheads, list, teleport and on-screen counter | tested |
| Speed | character up to 12x faster | tested |
| Timer and Rank | rank timer on screen; freeze is experimental | tested |
| Enemy Inspector | lists enemies, rescues one that fell under the map | tested |
| Unstick Fight / Event | spawn, finish and trigger flags for stuck scripted parts | partial |
| Player Size | Jill or Carlos from 0.2x to 5x | untested |
| Free Saves | saves don't count against the rank | untested |
| Item X-Ray | items still on the floor, with name and distance | untested |
| Kill Counter | kills this session, this playthrough and overall | untested |
| Random Enemy | an enemy randomly becomes giant or tiny | untested |
| Secret Box | opening the item box doesn't count for the challenge | untested |
| Fly and Noclip | F6 fly, F7 walk through walls | untested |
| Carlos Punch | Carlos's punch kills | untested |
| Chaos Mode | enemies fight each other | untested |

Every panel remembers its options between sessions (`reframework/data/bf_cfg_*.json`).

## Known issues

- Tame Nemesis does not affect the boss fight forms.
- Skipping story steps with Teleport or noclip can leave a story flag off. Known case: in the RPD as Carlos, entering the armory through the wall makes the C4 timer refuse to work. Play those parts in order, or use the Unstick Event tool.
- Back up your save before using the repair tools.

## Credits

- **praydog** for REFramework, and **FluffyQuack** for Fluffy Mod Manager.
- All code in this pack was written from scratch for this mod.

## License

[MIT](LICENSE): free to use, modify and share, as long as the credit to NegativoPai is kept.

---

## Português (BR)

Pacote de scripts Lua para REFramework no **Resident Evil 3 Remake**, feito por **NegativoPai**. Funciona com o **Fluffy Mod Manager** e com o **BestaFera ModMenu** (o gerenciador próprio do NegativoPai, em breve): você ativa a base e escolhe só os addons que quiser. Todos mexem no estado real do jogo, não só no que aparece na tela.

**Instalação:**
1. Instale o REFramework.
2. Adicione o zip da [última versão](../../releases/latest) no Fluffy (arrastando) ou no BestaFera ModMenu (*Importar .zip*).
3. Ative a base e escolha os addons.
4. No jogo, aperte **Insert** para abrir os painéis e **F8** para pausar os módulos de inimigo.

No Game Pass, a pasta do jogo no gerenciador é a `Content`. Testado na versão Game Pass / Microsoft Store.
