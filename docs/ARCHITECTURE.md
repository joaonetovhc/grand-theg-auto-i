# Grand Theg Auto — I | Arquitetura Técnica

## Stack
- **Renderização**: Three.js (r128 → migrar para r160+)
- **Linguagem**: JavaScript ES6+ (migrar para TypeScript)
- **Bundler**: Vite (a configurar)
- **Plataforma**: Browser (PWA / Electron futuro)

## Estrutura de Módulos

```
src/
├── config/          Constantes e definições de dados (sem lógica)
├── core/            Infraestrutura: Engine, Input, Camera
├── world/           Geração de mundo: cidade, materiais, colisão
├── entities/        Objetos do jogo: Player, NPC, Vehicle, Bullet, Pickup
├── systems/         Sistemas transversais: Wanted, Combat, Traffic
└── ui/              Interface: HUD, Minimap, Screens
```

## Fluxo de Dados

```
InputManager ──► Player.update()
                 Vehicle.updateDriving()

Player / NPCs / Vehicles ──► CollisionSystem.resolve()

CombatSystem ──► BulletSystem.fire()
              ──► WantedSystem.add()

WantedSystem ──► TrafficSystem.spawnCop()

Engine.loop(dt) ──► update() de todos os sistemas
                ──► renderer.render(scene, camera)
```

## Convenções
- Nomes de classes em PascalCase
- Nomes de arquivos correspondentes ao nome da classe
- Configurações separadas em `config/` — nenhum "magic number" inline
- Sistemas não conhecem UI diretamente; usam callbacks/eventos
