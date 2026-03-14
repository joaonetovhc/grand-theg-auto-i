# Grand Theg Auto — I

> Um jogo de mundo aberto inspirado em GTA, construído com **Three.js** diretamente no browser. Sem engines externas, sem instalação — só abrir e jogar.

![THEG Banner](https://img.shields.io/badge/THEG-I-f5c518?style=for-the-badge&labelColor=0d2137)
![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=three.js)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange?style=for-the-badge)

---

## Gameplay

| Ação | Tecla |
|---|---|
| Mover | `WASD` / `↑↓←→` |
| Câmera | Mouse |
| Correr | `Shift` |
| Pular | `Espaço` |
| Entrar / Sair de veículo | `F` |
| Atirar | `Clique esquerdo` |
| Recarregar | `R` |
| Trocar arma | `1` `2` `3` `4` |

---

## Funcionalidades

- **Cidade procedural** — 14×14 quarteirões com centro comercial, bairros e subúrbios gerados aleatoriamente a cada sessão
- **Veículos** — 35 carros de tráfego + sistema de condução com física básica
- **Armas** — Soco, Pistola, AK-47, Sniper Rifle (com spread e cadência reais)
- **Sistema de procurado** — 5 estrelas, polícia perseguidora com sirene
- **NPCs** — 40 pedestres com AI de fuga e deambulação
- **HUD completo** — Saúde, colete, dinheiro, arma, munição e minimapa
- **Minimapa** — Com bússola, edifícios, carros e NPCs em tempo real
- **Partículas** — Sangue, faíscas e flash de tiro
- **Pickups** — Saúde, colete, dinheiro, munição e armas rotacionando no mundo

---

## Arquitetura

O código está organizado em **módulos ES6** separados por responsabilidade:

```
src/
├── config/          # Constantes e definições de dados
│   ├── game.config.js
│   └── weapons.config.js
├── core/            # Infraestrutura do engine
│   ├── Engine.js        — Renderer, cena, iluminação, RAF loop
│   ├── Camera.js        — Controle de câmera TPS
│   └── InputManager.js  — Teclado, mouse e pointer lock
├── world/           # Geração e física do mundo
│   ├── CityBuilder.js       — Geração procedural da cidade
│   ├── MaterialLibrary.js   — Pool de materiais Three.js
│   └── CollisionSystem.js   — AABB para edifícios e limites
├── entities/        # Objetos do jogo
│   ├── Player.js    — Mesh, estado e movimento do jogador
│   ├── Vehicle.js   — Carros, tráfego AI e condução
│   ├── NPC.js       — Pedestres com AI
│   ├── Bullet.js    — Tiros e sistema de partículas
│   └── Pickup.js    — Itens coletáveis
├── systems/         # Sistemas transversais
│   ├── WantedSystem.js   — Nível de procurado e decaimento
│   ├── CombatSystem.js   — Disparo, recarga e dano
│   └── TrafficSystem.js  — AI da polícia
├── ui/              # Interface
│   ├── HUD.js           — HP, dinheiro, armas
│   ├── Minimap.js       — Minimapa canvas 2D
│   └── ScreenManager.js — Telas de título e wasted
├── utils/
│   └── helpers.js       — box(), makeHumanoid()
└── main.js          # Ponto de entrada — orquestra todos os sistemas
```

---

## Como rodar

**Precisa de um servidor HTTP local** (módulos ES6 não funcionam com `file://`).

### Opção 1 — VS Code Live Server
Instale a extensão **Live Server** e clique em **Go Live** com o `index.html` aberto.

### Opção 2 — Node.js
```bash
npx serve .
```

### Opção 3 — Python
```bash
python -m http.server 8080
```

Depois acesse `http://localhost:PORT` no browser.

---

## Roadmap

| Fase | Status | Descrição |
|---|---|---|
| 1 — Fundação | ✅ | Protótipo jogável + arquitetura modular |
| 2 — Qualidade | 🔜 | TypeScript, ESLint, testes unitários |
| 3 — Conteúdo | 🔜 | Missões, diálogos, mais veículos e armas |
| 4 — Áudio | 🔜 | Web Audio API, SFX, música ambiente |
| 5 — Gráficos | 🔜 | Modelos GLTF, texturas, pós-processamento, dia/noite |
| 6 — Polimento | 🔜 | Menu, opções, achievements, PWA/Electron |

Roadmap detalhado em [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Stack

- **[Three.js r128](https://threejs.org/)** — Renderização 3D WebGL
- **JavaScript ES2020** — Módulos nativos sem transpiler
- **Canvas 2D API** — Minimapa

---

## Licença

MIT — use, modifique e distribua à vontade.
