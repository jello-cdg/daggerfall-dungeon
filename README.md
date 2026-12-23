# Daggerfall Dungeon

![banner](banner.png)

**Você nasce dentro da dungeon. Sem mapa. Sem saída fácil. Boa sorte.**
*You spawn inside the dungeon. No map. No easy way out. Good luck.*

Mod Fabric para Minecraft **1.20.1** inspirado nas dungeons procedurais gigantes de
*The Elder Scrolls II: Daggerfall*: uma dimensão inteira de labirinto gerado por
jigsaw — salas, corredores, curvas, poço vertical com escada, sala secreta e
câmara grande com spawner e poço de água. Os mobs são os do vanilla, só que
**bufados e de armadura** (ferro/ouro/diamante): zumbi, esqueleto, pillager e
vindicator ganham +20 de vida, +8 de armadura, +3 de dano e resistência a knockback.

A Fabric mod for Minecraft **1.20.1** inspired by the huge procedural dungeons of
*The Elder Scrolls II: Daggerfall*: a whole jigsaw-generated labyrinth dimension —
rooms, corridors, turns, a vertical shaft with a ladder back up, a secret room and
a large chamber with a spawner and water well. Mobs are vanilla, but **buffed and
wearing armor** (iron/gold/diamond).

## Como jogar / How to play

1. Instala o mod + **Fabric API** (ver abaixo).
2. Entra num mundo (novo ou existente) e digita: `/dungeon enter`
3. Você é teleportado pra dentro da dungeon. Explora, luta, pega loot nos baús.
4. Pra sair: `/dungeon exit` (volta pro spawn do overworld).

> `/dungeon enter` localiza a dungeon gerada mais perto da origem da dimensão e
> te coloca num ponto seguro dentro dela. Cada mundo/seed gera um labirinto diferente.

## Instalação no Prism Launcher (passo a passo)

1. Baixa o `daggerfall-dungeon-0.1.0.jar` na aba **Releases** deste repositório.
2. No Prism Launcher: **Adicionar instância** → Minecraft **1.20.1** → **Fabric**
   (loader 0.15.11 ou mais novo).
3. Seleciona a instância → **Editar** → **Mods** → **Adicionar arquivo** →
   escolhe o `daggerfall-dungeon-0.1.0.jar`.
4. Ainda em **Mods**, clica em **Baixar mods** e instala o **Fabric API**
   para 1.20.1 (obrigatório).
5. **Jogar** → cria/abre um mundo → digita `/dungeon enter` no chat.

## Prism Launcher install (EN)

1. Download `daggerfall-dungeon-0.1.0.jar` from **Releases**.
2. Prism Launcher: **Add Instance** → Minecraft **1.20.1** → **Fabric**
   (loader 0.15.11+).
3. Select instance → **Edit** → **Mods** → **Add File** → pick the jar.
4. In **Mods**, **Download mods** and install **Fabric API** for 1.20.1 (required).
5. **Play** → open a world → type `/dungeon enter`.

## O que tem dentro / Features

- Dimensão própria `dungeonmod:dungeon` (sem céu, sempre noite, pedra em volta).
- Geração procedural jigsaw (size 7): entrada, corredor reto, curva, câmara
  pequena (loot), câmara grande (spawner + poço), sala secreta (loot raro),
  poço vertical de 16 blocos com escada de volta, beco sem saída.
- Templates NBT gerados por código, paleta Daggerfall: deepslate, mossy stone,
  soul torch, teia, correntes, osso.
- Mobs vanilla bufados com armadura só dentro da dungeon. No Peaceful, sem buff.
- Baús com loot tables próprias (normal e rara).
- Comandos `/dungeon enter` e `/dungeon exit`.

## Roadmap

- [ ] Mais salas e temas (cripta, esgoto, fortaleza)
- [ ] Chefão no fim do labirinto
- [ ] Armadilhas e portas secretas de verdade
- [ ] Port pra versões novas do Minecraft

## Compilar / Build

Requer JDK 17.

```bash
./gradlew build
# jar em build/libs/
```

## Créditos / Credits

Feito por **SobrinhoCDG** com o **Jello**, auditoria do DeepSeek e código do Qwen.
Inspirado em *Daggerfall* (Bethesda, 1996) — projeto de fã, sem afiliação.

Licença: MIT.
