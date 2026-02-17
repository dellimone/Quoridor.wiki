# Overview

This page documents the implementation of the Quoridor Controller, which can be found in `it.units.quoridor.controller`.

The controller serves as the *bridge* between the User Interface and the Game Engine. The View is _Humble_ (passive) and the Controller determines _what_ should be displayed and _how_ inputs are interpreted.

What it does not do is:
* Drawing pixels or managing Swing components -> View
* Validating moves or storing game state -> Engine
* Deciding rules -> Logic

It just:
> Listens to UI events -> Translates coordinates -> Calls Engine -> Updates View

The `Controller` implements `ViewListener`. This interface is defined in the View package and allows the View to call the Controller without depending on the Controller class directly.

## Coordinate System Transformation

One of the Controller's most critical responsibilities is **Coordinate Translation**.

* **The View (Swing/UI)** uses a matrix-based coordinate system where (0,0) is the **Top-Left** corner.
* **The Domain (Engine)** uses a Cartesian-based coordinate system where (0,0) is the **Bottom-Left** corner.

There were implemented two dinstinct function:
* `private static int flipRow(int row)`: which `return MAX_ROW_INDEX - row` where `MAX_ROW_INDEX = 8`
* `private static int flipWallRow(int row)`: which `return MAX_WALL_INDEX - row` where `MAX_WALL_INDEX = 7`

Why separate methods?

Using `flipRow` (base 8) for a wall (base 7) would result in an Off-By-One Error, causing walls to appear one slot higher than intended or throwing `IndexOutOfBoundsException`.


## Input Workflow

When the user interacts with the application, the View calls methods defined in the `ViewListener` interface, which the Controller implements.

### 1. Pawn Movement

`onCellClicked(int row, int col)`

1. Converts the clicked row from View coordinates to Domain coordinates.
2. Calls `engine.movePawn(currentPlayerId, target)`.
3. Return:
* If `MoveResult.isValid()`: Triggers `updateView()`.
* If `MoveResult.isWin()`: Instructs View to show Game Over dialog: `view.showGameOver(currentPlayerId)`.
* Else: Instructs View to show an error message.

### 2. Wall Placement

`onWallPlacement(int row, int col, WallOrientation orientation)`

1. Converts the intersection row using MAX_WALL_INDEX.
2. Calls `engine.placeWall(currentPlayerId, wall)`.
3. Updates view on success, shows error on failure.

```mermaid
sequenceDiagram
    participant User
    participant View
    participant Controller
    participant Engine

    User->>View: Clicks Cell (0,0) [Top-Left]
    View->>Controller: onCellClicked(0, 0)
    Note over Controller: Flip Row: 8 - 0 = 8
    Controller->>Engine: movePawn(target: 8, 0)
    Engine-->>Controller: MoveResult(Success)
    Controller->>View: updateView()
```


## View Synchronization 

The Controller is responsible for projecting the complex GameState into simple, read-only *ViewModels* that the View can render without knowing domain logic.

### `updateView()`

This is the central synchronization method. It fetches the state from the Engine and performs three distinct updates:

#### 1. Board Update: `updateGameBoard(GameState)`

* Iterates through all Players and Walls in the GameState.
* Convert the coordinates back from Domain Row to View Row.
* Packs them into a `BoardViewModel`.
* Calls `view.renderBoard(viewModel)`.

#### 2. Info Panel: `updateInfoPanel(GameState)`

* Maps domain Player objects to `PlayerViewModel`.
* Extracts generic data: Name, Walls remaining, "Is Current Player?".
* Updates the side panel.

#### 3. Highlights: `updateHighlights(GameState)`

* Asks the engine: `engine.legalPawnDestinationsForPlayer(currentPlayer)`.
* Calls `view.highlightValidMoves()`.


```mermaid
sequenceDiagram
    participant Controller
    participant Engine
    participant View

    Controller->>Engine: gameState()
    Engine-->>Controller: State { P1 at (8,4) }

    Note over Controller: Flip Row: 8 - 8 = 0

    Controller->>Controller: Create BoardViewModel
    Note right of Controller: P1 mapped to (0,4)

    Controller->>View: renderBoard(viewModel)
    View->>View: Draw Pawn at Top-Center
```

### `onNewGame()`

When `onNewGame()` is triggered:
1. Maps the UI request (e.g., "4 Players") to the Domain Rule (`PlayerCount.FOUR_PLAYERS`).
2. Resets the Engine.
3. Clears any UI overlays (Game Over screens).
4. Forces a full `updateView()`.

### Undo

1. Calls `engine.undo()`.
2. Checks the boolean result.
* `true`: The state was rolled back -> `updateView()`.
* `false`: History was empty -> Show "Nothing to undo".

## Design Decisions

### Statelessness

The Controller holds __no game state__. It relies entirely on `engine.gameState()`. This ensures that the UI never goes out of sync with the logical state (single source of truth).

### View Models

We introduced BoardViewModel and PlayerViewModel to decouple the layers.

* **The benefit:** If we change the internal representation of a Wall or Player in the Domain, the View code does not break, provided the Controller maps it correctly to the ViewModel.



***
