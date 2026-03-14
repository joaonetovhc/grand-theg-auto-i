<div align="center">

# 🚗 Grand Theg Auto — I

**Um jogo de mundo aberto inspirado em GTA, construído com Three.js direto no browser.**
Sem engines externas. Sem instalação. Só abrir e jogar.

[![THEG](https://img.shields.io/badge/THEG-I-f5c518?style=for-the-badge&labelColor=0d2137)](.)
[![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=three.js)](https://threejs.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/status-em%20desenvolvimento-orange?style=for-the-badge)](.)

</div>

---

## Índice

- [Sobre](#sobre)
- [Funcionalidades](#funcionalidades)
- [Como Rodar](#como-rodar)
- [Controles](#controles)
- [Arquitetura](#arquitetura)
- [Stack](#stack)
- [Roadmap](#roadmap)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

---

## Sobre

**Grand Theg Auto — I** é um protótipo jogável de mundo aberto 3D renderizado inteiramente no browser, usando [Three.js](https://threejs.org/) e JavaScript ES Modules — sem bundler, sem frameworks, sem instalação.

A cidade é **gerada proceduralmente** a cada sessão, com 14×14 quarteirões divididos em downtown, bairros e subúrbios. O jogo conta com combate, veículos, NPCs com IA, sistema de procurado (5 estrelas), HUD completo e minimapa em tempo real.

> Este é o projeto **Fase 1** — fundação e protótipo jogável. Veja o [Roadmap](#roadmap) para os próximos passos.

---

## Funcionalidades

| Sistema | Descrição |
|---|---|
| 🏙️ **Cidade Procedural** | 14×14 quarteirões (downtown, mid-city, subúrbios) gerados aleatoriamente |
| 🚗 **Veículos** | 35 carros de tráfego + física de condução (aceleração, frenagem, drift) |
| 🔫 **Armas** | Soco, Pistola, AK-47, Sniper — com spread, cadência e recarga reais |
| ⭐ **Sistema de Procurado** | 5 estrelas, decaimento automático, polícia com sirene e perseguição |
| 🚶 **NPCs** | 40 pedestres com IA de deambulação e fuga |
| 🗺️ **HUD + Minimapa** | Saúde, colete, dinheiro, munição e minimapa canvas 2D com bússola |
| 💥 **Partículas** | Sangue, faíscas e flash de disparo |
| 📦 **Pickups** | Saúde, colete, dinheiro, munição e armas coletáveis no mundo |

---

## Como Rodar

> **Requisito:** módulos ES6 não funcionam com `file://` — é necessário um servidor HTTP local.

### Opção 1 — VS Code Live Server *(recomendado)*

Instale a extensão [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer), abra o `index.html` e clique em **Go Live**.

### Opção 2 — Node.js

```bash
npx serve .
```

### Opção 3 — Python

```bash
python -m http.server 8080
```

Depois acesse `http://localhost:PORT` no browser e clique em **JOGAR**.

---

## Controles

| Ação | Tecla |
|---|---|
| Mover | `W A S D` ou `↑ ↓ ← →` |
| Câmera | Mouse |
| Correr | `Shift` |
| Pular | `Espaço` |
| Entrar / Sair de veículo | `F` |
| Atirar | `Botão esquerdo do mouse` |
| Recarregar | `R` |
| Trocar arma | `1` `2` `3` `4` |

---

## Arquitetura

O projeto usa **módulos ES6** com separação clara de responsabilidades:

```
src/
├── config/
│   ├── game.config.js        # Constantes do mundo (grid, velocidades, contagens)
│   └── weapons.config.js     # Definições de armas e munição
├── core/
│   ├── Engine.js             # WebGLRenderer, cena, iluminação, RAF loop
│   ├── Camera.js             # Câmera TPS (terceira pessoa)
│   └── InputManager.js       # Teclado, mouse e pointer lock
├── world/
│   ├── CityBuilder.js        # Geração procedural da cidade
│   ├── MaterialLibrary.js    # Pool de materiais Three.js
│   └── CollisionSystem.js    # AABB para edifícios e limites do mundo
├── entities/
│   ├── Player.js             # Mesh, estado e movimento do jogador
│   ├── Vehicle.js            # Carros, tráfego AI e condução
│   ├── NPC.js                # Pedestres com IA de deambulação/fuga
│   ├── Bullet.js             # Projéteis e sistema de partículas
│   └── Pickup.js             # Itens coletáveis
├── systems/
│   ├── WantedSystem.js       # Nível de procurado e decaimento
│   ├── CombatSystem.js       # Disparo, recarga, spread e dano
│   └── TrafficSystem.js      # IA da polícia (spawn, perseguição, tiro)
├── ui/
│   ├── HUD.js                # HP, dinheiro, arma, munição, estrelas
│   ├── Minimap.js            # Minimapa canvas 2D com bússola
│   └── ScreenManager.js      # Telas de título e "WASTED"
├── utils/
│   └── helpers.js            # box(), makeHumanoid(), normalizeAngle()
└── main.js                   # Orquestra todos os sistemas e game loop
```

Mais detalhes em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Stack

| Tecnologia | Uso |
|---|---|
| [Three.js r128](https://threejs.org/) | Renderização 3D WebGL (via CDN) |
| JavaScript ES2020 | Módulos nativos sem transpiler ou bundler |
| Canvas 2D API | Minimapa em tempo real |
| HTML5 + CSS3 | Interface e layout |

---

## Roadmap

| Fase | Status | Descrição |
|---|---|---|
| 1 — Fundação | ✅ Completo | Protótipo jogável com arquitetura modular ES6 |
| 2 — Qualidade de Código | 🔜 | TypeScript, ESLint, Prettier, testes unitários |
| 3 — Conteúdo | 🔜 | Missões, diálogos com NPCs, novos veículos e armas |
| 4 — Áudio | 🔜 | Web Audio API, SFX (tiros, motor, sirene), música ambiente |
| 5 — Gráficos | 🔜 | Modelos GLTF, texturas reais, pós-processamento, ciclo dia/noite |
| 6 — Polimento | 🔜 | Menu principal, configurações, achievements, PWA/Electron |

Roadmap detalhado em [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Contribuindo

Contribuições são bem-vindas! Para contribuir:

1. Faça um fork do repositório
2. Crie uma branch para sua feature: `git checkout -b feat/minha-feature`
3. Commit suas mudanças: `git commit -m 'feat: adiciona minha feature'`
4. Push para a branch: `git push origin feat/minha-feature`
5. Abra um Pull Request

Por favor, siga o padrão de commits [Conventional Commits](https://www.conventionalcommits.org/).

---

## Licença

[MIT](LICENSE) — use, modifique e distribua à vontade.

---

<div align="center">
  <sub>Feito com ❤️ e Three.js</sub>
</div>
