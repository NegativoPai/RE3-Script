# BESTA FERA SCRIPT (RE3 Remake)

Modular REFramework Lua toolkit for **Resident Evil 3 Remake**, by **NegativoPai**.
Pick only the addons you want in your mod manager. Every addon changes the real game state through the game's own functions, not just the numbers on the HUD.

**[Download the latest release](../../releases/latest)** (`BESTA FERA SCRIPT v9.6.zip`).

## Demo

[![BESTA FERA SCRIPT in game](https://img.youtube.com/vi/5C5pkSDDYWU/hqdefault.jpg)](https://www.youtube.com/live/5C5pkSDDYWU)

Gameplay with the mods running, on the NegativoPai YouTube channel: [Testando um RE3](https://www.youtube.com/live/5C5pkSDDYWU).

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

Pacote modular de scripts Lua para REFramework no **Resident Evil 3 Remake**, feito por **NegativoPai**.
Você escolhe só os addons que quiser no seu gerenciador de mods. Todos mexem no estado real do jogo, usando as funções do próprio jogo, e não só nos números que aparecem na tela.

**[Baixar a última versão](../../releases/latest)** (`BESTA FERA SCRIPT v9.6.zip`).

### Demonstração

Gameplay com os mods rodando, no canal do NegativoPai no YouTube: [Testando um RE3](https://www.youtube.com/live/5C5pkSDDYWU) (a imagem lá em cima também abre o vídeo).

> Feito e testado na versão **Game Pass / Microsoft Store** (build com ray tracing). Os scripts não substituem nenhum arquivo do jogo, então devem funcionar também na Steam com o REFramework, mas essa versão ainda não foi testada.

### Requisitos

- [REFramework](https://github.com/praydog/REFramework) para o RE3
- Um gerenciador de mods. O pacote funciona com os dois:
  - [Fluffy Mod Manager](https://www.fluffyquack.com/)
  - **BestaFera ModMenu**, o gerenciador próprio do NegativoPai (em breve), que lê o mesmo formato e ainda faz backup e perfis

### Instalação

1. Instale o REFramework do RE3 na pasta do jogo.
2. Adicione o `BESTA FERA SCRIPT v9.6.zip` no seu gerenciador:
   - **Fluffy:** arraste o zip, ative o **BESTA FERA SCRIPT** (a base), clique no **+** e marque os addons que quiser.
   - **BestaFera ModMenu:** *Importar .zip* e marque a base e os addons que quiser.
3. No jogo, aperte **Insert** para abrir os painéis.

No Game Pass, a pasta do jogo no gerenciador é a `Content` (ex.: `XboxGames\RESIDENT EVIL 3\Content`).

### Addons

| Addon | O que faz | Estado |
|---|---|---|
| Base | painel geral, **F8** pausa os módulos de inimigo, medidor de desempenho ao vivo | testado |
| Hitkill | inimigo morre com 1 hit; opções de só na cabeça e de poupar o Nemesis | testado |
| Invencibilidade | invencível de verdade; tira o parasita e o veneno | testado |
| Pente Infinito | a arma na mão nunca esvazia; pode travar numa arma só | testado |
| Teleporte | 3 posições salvas, que continuam salvas entre sessões | testado |
| Deformador | muda o tamanho dos inimigos; poupa todas as formas do Nemesis | testado |
| Nemesis Manso | o Nemesis perseguidor para de atacar e de te mirar | testado |
| Pontos da Loja | pontos para a loja de extras do jogo (não mexe em DLC paga) | testado |
| Caçador de Charlies | bonecos Mr. Charlie gigantes, lista, teleporte e contador na tela | testado |
| Velocidade | personagem até 12x mais rápido | testado |
| Cronômetro e Rank | tempo de rank na tela; congelar é experimental | testado |
| Inspetor de Inimigos | lista os inimigos e resgata quem caiu embaixo do mapa | testado |
| Destravar Luta e Eventos | flags de spawn, de fim de luta e de gatilhos travados | parcial |
| Tamanho do Jogador | Jill ou Carlos de 0.2x a 5x | sem teste |
| Saves Livres | save não conta no rank | sem teste |
| Raio-X de Itens | itens que ainda estão no chão, com nome e distância | sem teste |
| Contador de Abates | abates da sessão, da partida e no geral | sem teste |
| Inimigo Aleatório | de tempos em tempos um inimigo vira gigante ou mini | sem teste |
| Baú Secreto | abrir o baú não conta para o desafio | sem teste |
| Voo e Noclip | F6 voa, F7 atravessa parede | sem teste |
| Soco do Carlos | o soco do Carlos mata | sem teste |
| Modo Caos | os inimigos brigam entre si | sem teste |

Cada painel lembra as próprias opções entre uma sessão e outra (`reframework/data/bf_cfg_*.json`).

### Atalhos

- **Insert:** menu do REFramework, com todos os painéis "BF | ...".
- **F8:** pausa os módulos de inimigo (use em luta de chefe).
- **F6 / F7:** voo e atravessar parede.

### Problemas conhecidos

- O Nemesis Manso não afeta as formas de chefe do Nemesis.
- Pular etapas da história com Teleporte ou noclip pode deixar uma flag da história desligada. Caso conhecido: na delegacia com o Carlos, entrar na sala de armas atravessando a parede faz o temporizador da C4 não funcionar. Faça essas partes na ordem, ou use a ferramenta Destravar Evento.
- Faça backup do seu save antes de usar as ferramentas de reparo.

### Créditos

- **praydog**, pelo REFramework, e **FluffyQuack**, pelo Fluffy Mod Manager.
- Todo o código deste pacote foi escrito do zero para este mod.

### Licença

[MIT](LICENSE): pode usar, modificar e compartilhar à vontade, desde que mantenha o crédito ao NegativoPai.
