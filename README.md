# 3D Wireframe Mini-Golf

A two-player C++ mini-golf game with a custom 3D engine, built for the **2024–2025 Ubisoft Toronto NEXT Programming Challenge**. The starter kit can only draw 2D lines. Everything between the keyboard and those lines—sparse-set ECS, rigid-body physics, perspective projection, and CPU hidden-line removal—is custom code.

<img src="MiniGolfScreenshot.png" width="800" alt="Screenshot of the 3D wireframe mini-golf course">

---

## Contents

1. [Why this exists](#why-this-exists)
2. [Restrictions](#restrictions)
3. [The game](#the-game)
4. [Controls](#controls)
5. [Build and run](#build-and-run)
6. [Architecture](#architecture)
7. [Application loop and scenes](#application-loop-and-scenes)
8. [Entity-component system](#entity-component-system)
9. [Resource loading and sharing](#resource-loading-and-sharing)
10. [Custom math](#custom-math)
11. [Rendering](#rendering)
12. [Physics and collision](#physics-and-collision)
13. [Events and gameplay](#events-and-gameplay)
14. [Particle system](#particle-system)
15. [Concurrency and preallocation](#concurrency-and-preallocation)
16. [Design choices](#design-choices)
17. [Tests](#tests)

---

## Why this exists

NEXT is Ubisoft Toronto’s annual competition for Ontario students and recent graduates. The 2025 Programming Challenge asked each entrant to build an original C++ mini-golf game. Judging weighed code structure, technical ambition, and gameplay.

I spent several weeks before the jam weekend building the engine: a cache-conscious sparse-set ECS, a CPU wireframe renderer, and a rigid-body physics stack. Over the challenge weekend I used that engine to ship a playable two-player course.

The hard problem was deliberate. The starter kit is a 2D Win32 API. I wanted a 3D game anyway, so the engine does the 3D work on the CPU and ends every frame as a list of visible 2D segments.

[Early brief](https://static-wordpressv2.ubisoft.com/toronto.ubisoft.com/wp-content/uploads/2024/09/Ubisoft-Toronto-NEXT-2024-2025-ProgrammingEarlyBrief.pdf) · [Final brief](https://static-wordpressv2.ubisoft.com/toronto.ubisoft.com/wp-content/uploads/2025/01/Ubisoft-Toronto-NEXT-2024-2025-ProgrammingFinalBrief.pdf) 

---

## Restrictions

The challenge limited game input and output to the supplied starter API and prohibited external libraries and custom OpenGL. The kit provides:

- The application loop (`Init`, `Update`, `Render`, `Shutdown`)
- 2D lines, sprites, and text
- Keyboard, mouse, and controller input
- WAV playback

It does not provide cameras, depth buffers, triangle submission, shaders, or any 3D transform API. 

Those limits define the engine’s shape. Meshes are projected on the CPU. Visibility is decided by subtracting covered edge fragments. Physics and collision are custom. Drawing is always `App::DrawLine`.

---

## The game

Two players share a keyboard and take turns on a single hole. Grass, ice, sand, ramps, and bumpers change how the ball moves. A ball that falls off the course respawns at its start. When both players hole out, the results screen shows who took fewer strokes, or a tie.

The course is authored in C++ as rows of mesh instances and hand-placed obstacles: checkerboard grass, cyan ice, red boundaries, yellow sand around a raised green, two ramps, and three blue bumpers. [Course layout](GameTest/Game/Scenes/LevelOneScene.cpp)

---

## Controls

| Input | Action |
| --- | --- |
| **1** | Start the course from the menu |
| **A / D** | Aim left / right |
| **W / S** | Adjust shot pitch |
| **Space** (hold / release) | Charge, then fire. On results, return to the menu |
| **Esc** | Exit |

---

## Build and run

1. Open [GameTest.sln](GameTest.sln) in Visual Studio with the **Desktop development with C++** workload, **MSVC v143**, and a **Windows SDK (10.0)**.
2. Select **Release | x64** and build. The project copies `freeglut.dll` into the output folder.
3. Set the debugger working directory to `$(ProjectDir)` so `assets/` resolves, or launch from PowerShell:

```powershell
Set-Location GameTest
& ..\x64\Release\GameTest.exe
```

---

## Architecture

The starter kit owns the window and the outer loop. The game owns scenes, entities, systems, and the 3D world between those callbacks.

```mermaid
flowchart LR
    StarterKit[Starter kit] --> Callbacks[Init Update Render Shutdown]
    Callbacks --> SceneManager[SceneManager]
    SceneManager --> Shared[Graphics Event Player managers]
    SceneManager --> ActiveScene[Active scene]
    ActiveScene --> Registry[Entity registry]
    ActiveScene --> Systems[Systems]
    Systems --> Registry
    Systems --> Shared
```

| Layer | Responsibility |
| --- | --- |
| Starter kit | Window, timing, input polling, 2D draw/sound calls |
| Scene manager | Scene switches; shared graphics, events, and player state |
| Scene | Owns a registry and camera; runs the systems it needs |
| ECS | Entities, sparse-set component pools, typed views |
| Systems | Physics, collision, rendering, player, particles, UI |
| Math / graphics | Vectors, matrices, quaternions, spatial trees, hidden-line pass |

Shared across scenes: loaded OBJ models, the event bus, and stroke/turn state. Local to each scene: the entity registry and camera. That split lets results read final scores after the course registry is gone. [Entry point](GameTest/GameTest.cpp) · [Scene manager](GameTest/Game/Managers/SceneManager.h)

---

## Application loop and scenes

### Host loop

The Win32/FreeGLUT entry point creates the window, polls input, and measures elapsed milliseconds with `QueryPerformanceCounter`. `GameTest.cpp` converts that value to seconds, clamps it to **0.2 s**, and forwards it to the active scene. [Win32 loop](GameTest/App/main.cpp) · [Game callbacks](GameTest/GameTest.cpp)

### Scene hierarchy

- `MainMenuScene` — title text; **1** loads the course
- `PlayScene` → `LevelOneScene` — course entities, physics, gameplay, render prep
- `ResultsScene` — winner or tie; **Space** returns to the menu

Each scene gets a fresh registry and camera. Base `Scene` always constructs a render system and a physics system; play scenes add collision, player, particle, and UI systems.

### Frame order during play

```mermaid
flowchart TD
    A[Starter Update] --> B[Integrate rigid bodies]
    B --> C[Broad and narrow phase collision]
    C --> D[Update particles]
    D --> E[Update HUD]
    E --> F[Aim camera and apply shot input]
    F --> G[Project meshes and find visible edges]
    G --> H[Starter Render]
    H --> I[Draw lines then text then particles]
```

Shot force is applied in the player step, after physics, so it takes effect on the next update. Render preparation runs in `Update`; the later render callback only submits prepared lines and overlays. [Play scene](GameTest/Game/Scenes/PlayScene.cpp)

---

## Entity-component system

### Goal

Systems that run every frame should touch only the data they need. An entity is a recyclable `unsigned int` ID. Each component type lives in its own packed array. Physics walks transforms and rigid bodies without pulling model names or HUD text into the same traversal.

### Sparse-set storage

Each `ComponentArray<T>` keeps three parallel structures:

| Structure | Role |
| --- | --- |
| Sparse array | Maps entity ID → dense slot |
| Dense array | Packed owner IDs |
| Component array | Packed `T` values at the same slots |

Lookup is constant time: read the sparse slot, confirm the dense owner matches, then index the payload. The owner check matters because unused sparse entries store `0`, which is also a valid dense index.

**Add.** Append the entity ID and value to the packed arrays. Point the sparse entry at the new slot.

**Remove.** Swap the target with the last packed entry, update the moved entity’s sparse index, and pop the tail. The pool stays packed.

Each pool reserves space for **10,000** sparse entries and **10,000** dense IDs and values. The registry issues IDs **1–9999**; ID `0` is reserved as invalid. [Component storage](GameTest/Game/Storage/ComponentArray.h) · [Registry](GameTest/Game/Storage/Registry.cpp)

### Cache locality

Same-type payloads sit next to each other in memory. That is the locality goal of this layout. It is type-separated storage, not archetype/chunk storage. A multi-component view still jumps between separate pools through sparse lookups, so the win is strongest when a system mostly iterates one packed type at a time.

### Views

A system declares the components it needs with `View<T...>`. Examples:

- `View<TransformComponent, RigidBodyComponent>` — bodies to integrate
- `View<TransformComponent, ModelComponent>` — meshes to project
- `View<ParticleComponent>` — particles to age

**Refresh.** A single-component view copies that pool’s dense IDs. A multi-component view intersects sorted copies of the relevant ID lists with `std::set_intersection`. The match list is a snapshot until the next explicit refresh. Multi-component matches are ordered by ascending entity ID; the underlying component pools stay packed, but the view order is the intersection order.

**Iterate.** `ForEach` visits matches sequentially. `ParallelForEach` distributes the match list with MSVC’s Parallel Patterns Library. Each iteration looks up live component references through the sparse maps. [Views](GameTest/Game/Storage/View.h)

### How entities are composed

There are eleven component types. Typical recipes:

| Object | Components |
| --- | --- |
| Golf ball | Transform, player, sphere model, rigid body, sphere collider/bounds, camera-follow |
| Aim arrow | Transform, arrow model, arrow target |
| Floor tile | Transform, cube model |
| Floor collider | Transform, static box collider, box bounds |
| HUD line | Text |

Visible meshes and colliders are separate entities. The opening grass and ice sections each use **48** cube tiles and **one** invisible floor collider, so the ball has a continuous surface and the individual tiles stay out of the broad phase. The course starts at roughly **318** entities before particles. [Entity factory](GameTest/Game/Core/EntityFactory.cpp) · [Components](GameTest/Game/Core/Components.h)

---

## Resource loading and sharing

### Models

`GraphicsManager` loads a fixed set of OBJ files at construction and stores them in a hash map under names such as `CubeOBJ` and `SphereOBJ`. The cache survives scene changes. An entity’s `ModelComponent` holds only the resource name, wireframe color, and visibility flag. Both balls share one sphere model; dozens of tiles share one cube model.

The custom parser supports:

- `v` positions
- Triangulated `f` faces with plain positive indices
- `o` / `g` mesh boundaries

Faces are expanded into self-contained `Triangle3D` values. Normals, UVs, slash-form indices, and polygons are not supported. [Graphics manager](GameTest/Game/Managers/GraphicsManager.cpp)

### Audio

Shot and hole sounds go through the starter kit’s WAV API. That wrapper caches a sound on first play and seeks back to the start on later plays, so successive hits reuse the loaded file.

---

## Custom math

The renderer, camera, and physics share one math layer. [Math source](GameTest/Game/Math)

| Type | Used for |
| --- | --- |
| `Vector2` / `Vector3` / `Vector4` | Screen points, world motion, homogeneous clip space |
| `Matrix4` | Model, view, and perspective transforms |
| `Matrix3` | Local and world-space inertia tensors |
| `Quaternion` | Aiming, camera orientation, rigid-body spin |

Vectors provide arithmetic, dots, crosses, and squared lengths so overlap tests can avoid square roots until a contact is confirmed. Matrices are column-major. Quaternions cover axis-angle construction, vector rotation, and conversion to rotation matrices. Physics builds a sphere or box inertia tensor, inverts it, and rotates the inverse into world space as `R * I⁻¹ * Rᵀ`.

---

## Rendering

### Why a CPU renderer

`App::DrawLine` is the only geometry path available. To show a 3D course, the engine projects triangles, decides which edge pieces are visible, clips them to the viewport, and submits 2D segments.

### Pipeline

1. **Load.** OBJ meshes become model-space triangles in the shared cache.
2. **Place.** Each entity builds a model matrix from position, inverse quaternion rotation, and scale. The camera supplies view and perspective matrices once per update.
3. **Project.** Triangles are transformed with model × view × projection, then divided by `w`. Back faces are rejected by projected winding. Survivors keep an average projected depth.
4. **Index occluders.** A screen-space **quadtree** (capacity 4, max depth 4) indexes the projected triangles. Triangles that span a split stay in the parent node.
5. **Subtract covered segments.** For each edge, candidate faces are filtered by bounds and average depth. Intersections split the edge; midpoint tests drop fragments inside an occluder. Shared projected vertices with the source triangle are skipped to preserve adjacent edges.
6. **Clip and draw.** Liang–Barsky clipping trims survivors to NDC `[-1, 1]²`. Endpoints map to the starter kit’s **1280 × 720** virtual screen and become `App::DrawLine` calls.

Projection runs in parallel per renderable entity. Hidden-line batches run in parallel with **four** reusable scratch buffers gated by a counting semaphore. Drawing stays serial on the starter kit’s render callback. [Render system](GameTest/Game/Systems/RenderSystem.cpp) · [Hidden-line removal](GameTest/Game/Graphics/HiddenLineRemoval.cpp) · [Renderer](GameTest/Game/Graphics/Renderer.cpp)

```mermaid
flowchart LR
    OBJ[OBJ triangles] --> World[Model transform]
    World --> Clip[View and projection]
    Clip --> Cull[Back-face cull]
    Cull --> Tree[Quadtree of projected faces]
    Tree --> Vis[Edge fragment tests]
    Vis --> Draw[App DrawLine]
```

### What this buys under the restrictions

There is no GPU depth buffer and no filled triangles. The course still reads as solid wireframe geometry because covered fragments are removed before draw. Cost scales with projected overlap: dense on-screen piles of triangles mean more candidate tests per edge.

---

## Physics and collision

### Integration

`PhysicsSystem` applies gravity `(0, -9.81, 0)` and advances bodies with semi-implicit Euler: update velocity, then advance position with the new velocity. Angular velocity updates a quaternion orientation, which is normalized each step. Linear and angular damping shrink velocities exponentially. Shape inertia is computed once per body and transformed into world space for torque response. [Physics system](GameTest/Game/Systems/PhysicsSystem.cpp)

Ball defaults from the factory: mass `0.4`, linear drag `0.6`, angular drag `0.3`, elasticity `0.8`, friction `0.5`.

### Broad phase

A world-space **octree** (capacity 4, max depth 10) indexes collider AABBs inside fixed course bounds. Static colliders stay in the tree. Moving colliders are removed and reinserted each update. Candidate pairs are canonicalized and deduplicated before narrow phase. Static–static pairs are skipped. [Octree](GameTest/Game/Math/Octree.cpp)

### Narrow phase

Supported shape tests:

| Pair | Test |
| --- | --- |
| Sphere–sphere | Center distance versus summed radii |
| Sphere–box | Closest point by clamping the sphere center in the box’s local axes |
| Box–box | Separating axis theorem, up to 15 axes; smallest overlap chooses the normal |

Confirmed contacts store two entity IDs, a point, a normal, and a penetration depth. Detection runs in parallel; records merge into one list afterward. [Collision system](GameTest/Game/Systems/CollisionSystem.cpp)

### Response, friction, and bounce

Response runs serially so two contacts cannot mutate the same body at once.

Contact velocity includes spin: `v + ω × r`, where `r` is the offset from center of mass to the contact. A normal impulse handles bounce. A tangential impulse opposes slip and is clamped by Coulomb friction using the geometric mean of the two friction coefficients. Collider elasticity values are multiplied together for restitution. Position correction removes 80% of penetration beyond a small slop.

Course materials make those rules playable:

| Surface | Elasticity | Friction |
| --- | --- | --- |
| Grass | 0.5 | 0.8 |
| Ice | 0.5 | 0.2 |
| Sand | 0.1 | 0.9 |
| Bumpers | 3.0 | 0.1 |
| Boundaries | 0.3 | 0.3 |

Against the ball’s elasticity of `0.8`, bumpers produce an effective restitution of `2.4` and can add speed on impact. Ice stays slippery; sand grabs.

---

## Events and gameplay

### Typed events

Collision detection should not know about scoring, particles, or scene changes. `EventManager` is a publish–subscribe bus keyed by event name and argument signature.

Gameplay subscriptions during play:

- `CollisionEvent(entityA, entityB)` → player hole handling
- `EmitParticles(position, count, color)` → particle burst
- `SceneChange(name)` → scene manager load

Listeners hold a `weak_ptr` to their owner and are pruned when that owner is gone. Dispatch is synchronous on the publishing thread. [Event manager](GameTest/Game/Managers/EventManager.h) · [Event](GameTest/Game/Core/Event.h)

### Player systems

The player system composes yaw and pitch into a shot direction, places the aiming arrow, and offsets the camera behind the ball. Holding Space increases charge; releasing applies force and an initial spin, increments the stroke count, and plays the hit sound.

Turns advance when the moving ball’s speed falls below `2`. A ball below `y = -3` respawns at its start. Hole contact marks the player finished, hides the ball, removes its collider, emits particles, and—when both players are done—requests the results scene. Scores live in `PlayerManager`, which outlives the course registry. [Player system](GameTest/Game/Systems/PlayerSystem.cpp) · [Player manager](GameTest/Game/Managers/PlayerManager.cpp)

---

## Particle system

Holing out emits **100** particle entities. Each gets a random 2D velocity, spin rate, and lifetime between **0.6 and 1.5** seconds. Updates run through `View<ParticleComponent>` in parallel. Expired IDs are collected during the pass and destroyed afterward so swap-and-pop removal does not disturb live iteration.

Particles draw after the 3D scene and HUD as short spinning 2D lines. [Particle system](GameTest/Game/Systems/ParticleSystem.cpp)

---

## Concurrency and preallocation

### What runs in parallel

| Stage | Parallelism |
| --- | --- |
| Rigid-body integration | PPL over matching bodies |
| Narrow-phase contact tests | PPL over candidate pairs |
| Model projection | PPL per renderable entity |
| Hidden-line batches | PPL with 4 scratch contexts |
| Particle motion | PPL over particles |

### What stays serial

Octree rebuild and pair collection, contact impulse resolution, particle spawn/despawn, player input, HUD updates, and final drawing all stay on the main update/render path. Impulse resolution is serial because multiple contacts can affect the same ball.

### Buffer reuse

- Component pools reserve 10,000 entries up front
- Projection merges into a list reserved for 2,000 triangles
- Visibility merges into a list reserved for 10,000 edges
- Four hidden-line contexts each start with room for 100 candidates and 100 fragments, and keep capacity after growth
- A custom semaphore limits concurrent visibility jobs to those four contexts; a scoped guard returns the permit

Worker-local PPL vectors collect triangles, edges, and contacts, then merge at the end of each pass. [Semaphore](GameTest/Game/Core/Semaphore.cpp) · [Hidden-line buffers](GameTest/Game/Graphics/HiddenLineRemoval.h)

---

## Design choices

These decisions shaped the engine more than any single algorithm:

**Sparse-set ECS over inheritance.** Gameplay objects share transforms and diverge everywhere else. Packed per-type storage keeps hot loops narrow.

**Separate visuals and colliders.** Forty-eight floor tiles can share one collider. Broad-phase work stays small while the wireframe still reads as a detailed grid.

**CPU hidden-line removal over raw projected edges.** Unfiltered edges make the course look transparent. Average-depth occlusion is an approximation, but it is enough for a readable wireframe under a 2D-only API.

**Parallel detect, serial resolve.** Narrow phase is parallel. Impulse application is not. Splitting those stages avoids concurrent writes to the same rigid body.

**Preallocate the hot paths.** Component pools, projection lists, and visibility scratch buffers reserve capacity up front so steady-state frames avoid repeated heap growth in those containers.

**Shared managers, scene-local registries.** Models and scores must survive scene changes. Entity IDs must not. The split matches those lifetimes.

**Course authored in code.** With one hole and a short jam window, C++ layout code was faster than building an editor. Mesh instances and material constants live next to the systems that consume them.

---

## Tests

A framework-free C++ harness runs during `Init()`. Each test is an ordinary function that returns a `TestResult` with a name, pass/fail flag, and diagnostic message. Failures are logged; startup continues.

The startup runner registers **87 checks across seven suites**:

| Suite | Focus |
| --- | --- |
| Vector2 / Vector3 / Vector4 | Arithmetic and products |
| Matrix4 | Transforms and perspective divide |
| BoundingBox / BoundingSphere | Overlap and containment |
| Quadtree | Insertion, subdivision, queries |

Results write to `GameTest/logs/`. Additional octree, quaternion, and `Matrix3` suites are authored in the tree but not wired into `RunTests()`. There are no dedicated physics, collision-response, event, or gameplay tests yet. [Test aggregator](GameTest/Game/Core/Tests.h)

Press **Up Arrow** (or controller D-pad Up) to toggle the starter kit’s timing overlay, which shows update and render durations in milliseconds.
