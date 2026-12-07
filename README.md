# Murakhy

A turn-based artificial-life simulation in Unreal Engine 4 (C++). Small creatures ("murakhy" is Ukrainian for ants) live on a procedurally generated tile map, look for the resource they are shortest on, eat, reproduce, age and die.

## How it works

**The world.** `ATerraFormer` builds a grid of tiles. Each tile gets a random type (Water, Desert, Glow or Snow) from a weighted likelihood map, then a smoothing pass pulls each tile toward the most common type among its neighbors so the map forms regions instead of noise.

**Resources.** Every turn a tile produces one of three resources, depending on its type: Food, DNA or Light. Each has a per-turn yield, a random bonus and a storage cap.

**Creatures.** Each `AMurakha` tracks its own level of Food, DNA and Light. Every parameter has a maximum, a "sufficient" threshold and a per-turn upkeep cost. A creature has a lifespan with a random deviation and is removed from the simulation when it reaches it.

**Behavior.** Creatures are driven by a behavior tree with custom C++ tasks:

| Task | What it does |
|---|---|
| `UpdatePriorities` | Picks the resource the creature is lowest on |
| `SearchForPrioritized` | Scans tiles within vision radius for the richest source of that resource, then decides to stay and eat, move toward it, or wander |
| `Move` | Steps one tile in one of eight directions, staying inside the map |
| `Consume` | Takes the resource from the tile under the creature |
| `IsReadyToReproduce` | Succeeds once the creature's parameters are above their "sufficient" thresholds |
| `EndTurn` | Hands control back to the turn manager |

**Turns.** `ATurnManager` keeps a list of everything implementing the `IUpdatable` interface (tiles, creatures, AI controllers) and advances them together, so the simulation can be stepped one turn at a time.

## Project layout

```
Source/Murakhy/
├── TerraFormer.*        map generation and smoothing
├── GridMap.*            tile storage, neighbor queries, movement rules, spawning
├── Tile.*               tile types and resource production
├── Murakha.*            the creature: parameters, movement, consumption, aging
├── MurakhyAIController.* blackboard setup and per-turn updates
├── BTTask_*.*           behavior tree tasks
└── TurnManager.*        turn loop over IUpdatable objects
Content/
├── Blueprints/          Blueprint subclasses, behavior tree, HUD and map-gen widget
└── Maps/Rassvet.umap    the main level
```

## Running it

1. Install Unreal Engine 4.21 and Visual Studio with the C++ game development workload.
2. Right-click `Murakhy.uproject` and choose **Generate Visual Studio project files**.
3. Open `Murakhy.uproject`, let it compile the module, and press Play on the `Rassvet` map.

## Status

A 2019 prototype, no longer in active development. Priority curves for creature needs were the planned next step.

## License

MIT. See [LICENSE](LICENSE).
