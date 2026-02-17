# Domain Layer

The domain layer is the foundation of the Quoridor system. It defines the **vocabulary** of the game:
every concept that the upper layers (logic, engine, controller, view) reason about is expressed as
a domain type. The domain itself contains **no game rules** — it is pure data with minimal behavior.

## Design Principles

| Principle | How it is applied |
|---|---|
| **Immutability** | Every type is a Java `record` or `enum`. State changes return new instances. |
| **Self-validation** | Constructors reject illegal values immediately (fail-fast). |
| **Type safety over primitives** | Separate `Position` / `WallPosition` types prevent coordinate mix-ups at compile time. |
| **Minimal behavior** | Domain types carry only the behavior needed to maintain their own invariants. |

## Class Diagram

```mermaid
classDiagram
    direction TB

    class Position {
        <<record>>
        +int row [0-8]
        +int col [0-8]
        +move(Direction) Position
        +tryMove(Direction) Optional~Position~
    }

    class WallPosition {
        <<record>>
        +int row [0-7]
        +int col [0-7]
    }

    class Direction {
        <<enum>>
        NORTH(+1, 0)
        SOUTH(-1, 0)
        EAST(0, +1)
        WEST(0, -1)
        +opposite() Direction
        +fromUnitDelta(int, int) Optional~Direction~
    }

    class WallOrientation {
        <<enum>>
        VERTICAL
        HORIZONTAL
    }

    class Wall {
        <<record>>
        +WallPosition position
        +WallOrientation orientation
        +blockedEdges() Set~BlockedEdge~
    }

    class BlockedEdge {
        <<record>>
        +Position position
        +Direction direction
    }

    class PlayerId {
        <<enum>>
        PLAYER_1
        PLAYER_2
        PLAYER_3
        PLAYER_4
    }

    class Player {
        <<record>>
        +PlayerId id
        +String name
        +int wallsRemaining
        +useWall() Player
        +withWallsRemaining(int) Player
    }

    class Board {
        <<record>>
        +Set~Wall~ walls
        +Map~PlayerId‚ Position~ playerPositions
        +addWall(Wall) Board
        +withPlayerAt(PlayerId, Position) Board
        +occupantAt(Position) Optional~PlayerId~
        +allBlockedEdges() Set~BlockedEdge~
        +isEdgeBlocked(Position, Direction) boolean
    }

    class GameStatus {
        <<enum>>
        IN_PROGRESS
        FINISHED
    }

    class GameState {
        <<record>>
        +Board board
        +List~Player~ players
        +int currentPlayerIndex
        +GameStatus status
        +PlayerId winner
        +withNextTurn() GameState
        +withPawnMovedTo(PlayerId, Position) GameState
        +withWallPlaced(PlayerId, Wall) GameState
        +withGameFinished(PlayerId) GameState
    }

    Wall --> WallPosition
    Wall --> WallOrientation
    Wall ..> BlockedEdge : computes
    BlockedEdge --> Position
    BlockedEdge --> Direction
    Position ..> Direction : uses
    Player --> PlayerId
    Board --> Wall
    Board --> Position
    Board --> PlayerId
    GameState --> Board
    GameState --> Player
    GameState --> GameStatus
    GameState --> PlayerId
```

## Types in Detail

### Coordinate Types

#### `Position` — cell on the 9x9 board

Represents a valid cell using **Cartesian coordinates**: origin `(0,0)` at the bottom-left corner,
row increases upward (NORTH), column increases rightward (EAST).

```
         col 0    col 1    col 2   ...   col 8
        ┌────────┬────────┬────────┬───┬────────┐
 row 8  │ (8,0)  │ (8,1)  │ (8,2)  │   │ (8,8)  │  ← P2 goal
        ├────────┼────────┼────────┼───┼────────┤
 row 7  │ (7,0)  │ (7,1)  │        │   │        │
        ├────────┼────────┼────────┼───┼────────┤
   :    │        │        │        │   │        │
        ├────────┼────────┼────────┼───┼────────┤
 row 1  │ (1,0)  │ (1,1)  │        │   │        │
        ├────────┼────────┼────────┼───┼────────┤
 row 0  │ (0,0)  │ (0,1)  │ (0,2)  │   │ (0,8)  │  ← P1 goal
        └────────┴────────┴────────┴───┴────────┘
          ↑ origin
```

- **Self-validating**: the compact constructor rejects values outside `[0, 8]`.
- `move(Direction)` returns a new Position offset by the direction's delta. Throws if the result
  is out of bounds — callers who need safety use `tryMove` instead.
- `tryMove(Direction)` performs the same offset but returns `Optional.empty()` when the destination
  is off the board. This is used extensively by the logic layer to probe neighbours without
  try / catch overhead.

#### `WallPosition` — intersection on the 8x8 wall grid

Each intersection sits at the meeting point of four cells. A wall placed here spans two cells
in the direction given by its orientation. Valid range is `[0, 7]`.

```
  WallPosition grid overlaid on the cell grid (showing intersections as * )

        col 0    col 1    col 2
       ┌────────┬────────┬────────┐
row 2  │ (2,0)  │ (2,1)  │ (2,2)  │   ← cell grid (Position)
       ├────────*────────*────────┤
row 1  │ (1,0)  │ (1,1)  │ (1,2)  │
       ├────────*────────*────────┤
row 0  │ (0,0)  │ (0,1)  │ (0,2)  │
       └────────┴────────┴────────┘

  * at (row=1, col=1) → WallPosition(1, 1)
  * at (row=0, col=0) → WallPosition(0, 0)
```

Having a dedicated type (rather than reusing `Position`) makes it **impossible to accidentally pass
a cell coordinate where a wall coordinate is expected**, catching bugs at compile time.

#### `Direction` — the four cardinal moves

An enum encoding `(rowDelta, colDelta)` pairs. `opposite()` returns the reverse direction;
`fromUnitDelta(dr, dc)` recovers a Direction from raw deltas (used when the logic layer computes
relative positions between two cells).

### Wall Types

#### `WallOrientation` — VERTICAL or HORIZONTAL

Trivial enum, kept separate from `Direction` because wall orientation and pawn movement are
logically distinct concepts.

#### `Wall` — a placed wall

Combines a `WallPosition` with a `WallOrientation`. The key method is `blockedEdges()`, which
computes the **four `BlockedEdge`s** created by this wall:

```
    * : WallPosition intersection
    ┌─────────────┬─────────────┐
    │  row+1,col  │ row+1,col+1 │
    ├─────────────*─────────────┤
    │   row,col   │  row,col+1  │
    └─────────────┴─────────────┘
```

A **horizontal** wall blocks the NORTH edge of the two cells below the intersection and the SOUTH
edge of the two cells above it. A **vertical** wall blocks the EAST edge of the two cells to its
left and the WEST edge of the two cells to its right.

**Example — horizontal wall at WallPosition(1, 0):**

```
              col 0         col 1
           ┌───────────┬───────────┐
           │           │           │
  row 2    │  (2,0)  ↓ │  (2,1)  ↓ │   ← SOUTH blocked
           │         x │         x │
           ├═══════════╪═══════════┤   ← the wall (horizontal)
           │         x │         x │
  row 1    │  (1,0)  ↑ │  (1,1)  ↑ │   ← NORTH blocked
           │           │           │
           └───────────┴───────────┘
```

#### `BlockedEdge` — a single blocked passage

A pair `(Position, Direction)` meaning "from this cell, you cannot go in this direction". Each
wall produces four of these. The logic layer checks movement legality by simply asking
`board.isEdgeBlocked(pos, dir)` — it never needs to reason about wall geometry.

This is one of the most important abstractions in the domain: it **decouples wall placement
from movement validation**. Walls are a physical concept (placed at intersections); blocked edges
are a graph concept (which edges in the cell adjacency graph are removed). The `Wall.blockedEdges()`
method is the bridge between the two worlds.

### Identity & Resources

#### `PlayerId` — enum identifying players

Four constants (`PLAYER_1` … `PLAYER_4`) used as keys in `Board.playerPositions` and throughout
the engine to identify whose turn it is.

#### `Player` — who you are and what you have

Holds the player's `id`, `name`, and `wallsRemaining` count.
`useWall()` returns a new `Player` with one fewer wall (and throws if none remain).

### Composite Types

#### `Board` — the spatial truth

`Board` is the **single source of truth for all spatial state**: both walls and player positions.
`Player`, on the other hand, only carries identity and resources (name, walls remaining).

This separation exists for three reasons:

1. **Immutability stays cheap.** When a pawn moves, only `Board` needs a new instance — `Player`
   is untouched. If `Player` held its own position, moving a pawn would require rebuilding both
   `Player` *and* the collection of players inside `GameState`, for a change that is purely spatial.
2. **The logic layer has a single object to query.** Validators and the path finder need to know
   where *all* pawns are (e.g. to check occupancy or compute jumps). With positions in `Board`,
   they call `board.playerPositions()` or `board.occupantAt(pos)` — one object, one lookup.
   If positions lived inside each `Player`, the logic layer would have to iterate over all players
   every time it needed to answer "who is at this cell?".
3. **Undo is trivial.** Since `GameState` is an immutable snapshot and `Board` owns all spatial
   data, reverting a move is just swapping to the previous `GameState`. No need to coordinate
   position rollback across multiple `Player` objects.

All `with*` / `add*` methods return **new Board instances** — the original is never mutated.
`allBlockedEdges()` aggregates every wall's blocked edges into a single set, and
`isEdgeBlocked(position, direction)` provides a convenient lookup used heavily by validators and
the path finder.

#### `GameStatus` — IN_PROGRESS or FINISHED

Simple flag carried inside `GameState` to signal whether the game is still being played.

#### `GameState` — the complete game snapshot

The top-level composite: it wraps `Board`, the `List<Player>`, the `currentPlayerIndex`,
`GameStatus`, and the `winner`. Every mutation method (`withNextTurn`, `withPawnMovedTo`,
`withWallPlaced`, `withGameFinished`, …) returns a **new GameState**, making it trivial to
implement undo by simply keeping a reference to the previous snapshot.

## State Transition Diagram

```mermaid
stateDiagram-v2
    direction LR

    [*] --> IN_PROGRESS : game starts

    state IN_PROGRESS {
        direction TB
        idle: Waiting for move
        pawnMoved: Pawn moved
        wallPlaced: Wall placed

        idle --> pawnMoved : withPawnMovedTo()
        idle --> wallPlaced : withWallPlaced()
        pawnMoved --> idle : withNextTurn()
        wallPlaced --> idle : withNextTurn()
    }

    IN_PROGRESS --> FINISHED : withGameFinished(winner)
    FINISHED --> [*]
```

## How Layers Build on the Domain

```mermaid
graph TD
    subgraph Domain
        Position
        WallPosition
        Direction
        Wall
        BlockedEdge
        Board
        Player
        GameState
    end

    subgraph Logic
        MoveValidator["MoveValidator<br/><i>reads Board + BlockedEdge</i>"]
        WallValidator["WallValidator<br/><i>reads Board + Wall</i>"]
        PathFinder["PathFinder<br/><i>reads Board + Position</i>"]
    end

    subgraph Engine
        GameEngine["GameEngine<br/><i>owns GameState</i>"]
    end

    GameEngine -->|"queries & mutates"| GameState
    GameEngine -->|"delegates to"| MoveValidator
    GameEngine -->|"delegates to"| WallValidator
    MoveValidator -->|"reads"| Board
    MoveValidator -->|"checks"| BlockedEdge
    WallValidator -->|"reads"| Board
    WallValidator -->|"uses"| PathFinder
    PathFinder -->|"traverses"| Position
    PathFinder -->|"reads"| Board