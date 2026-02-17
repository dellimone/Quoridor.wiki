# Overview

This page documents the implementation of the Quoridor User Interface, which can be found in `it.units.quoridor.view`.

The View layer is the **visual presentation** of the system. It is implemented using **Java Swing** and follows the **Humble Object** (or Passive View) pattern. This means the view is intentionally "dumb": it contains absolutely no game logic.

It sits at the boundary of the system, interacting with:
* **The User** (capturing physical inputs like clicks and mouse movements)
* **The Controller** (receiving commands on what to draw)

# Design Choice

The view is build upon three core pillars:

Principle | Description
-- | --
**Passive Interface** | The View never "pulls" data from the engine. It waits passively for the Controller to call `renderBoard()` or `showError()`
**Statelessness** | The View does not keep a history of moves or the current state of the board. It only retains the actual UI state
**Strict Data Binding** | Communications use specialized Records like `BoardViewModel`, never domain entities. This ensures the _View_ cannot accidentally modify the Game Engine's state

# Main Components

```mermaid
classDiagram
    direction TB

    %% Interfaces (The Contract)
    class GameView {
        <<interface>>
        +renderBoard(BoardViewModel)
        +showError(String)
        +setListener(ViewListener)
    }

    class ViewListener {
        <<interface>>
        +onCellClicked(int row, int col)
        +onWallPlacement(int row, int col, Orientation orientation)
        +onUndo()
    }

    %% Data Transfer Objects (The Records)
    class BoardViewModel {
        <<record>>
        +Map playerPositions
        +Set walls
    }

    class PlayerViewModel {
        <<record>>
        +String name
        +int wallsRemaining
        +boolean isCurrentPlayer
    }

    %% Swing Implementation (Concrete Classes)
    class SwingGameView {
        -BoardPanel boardPanel
        -PlayerInfoPanel infoPanel
        -JLayeredPane layeredPane
    }

    class BoardPanel {
        -paintComponent(Graphics)
        -handleMouseMove(MouseEvent)
    }

    class PlayerInfoPanel {
        -updatePlayers(List~PlayerViewModel~)
    }

    %% Controller
    class Controller {
        +onCellClicked(int row, int col)
        +updateView()
    }

    %% Relationships
    Controller ..|> ViewListener : implements
    SwingGameView ..|> GameView : implements
    
    Controller --> GameView : uses
    SwingGameView --> ViewListener : forwards events

    SwingGameView *-- BoardPanel : contains
    SwingGameView *-- PlayerInfoPanel : contains

    %% Data Dependencies
    GameView ..> BoardViewModel : consumes
    GameView ..> PlayerViewModel : consumes
    PlayerInfoPanel ..> PlayerViewModel : renders
    BoardPanel ..> BoardViewModel : renders
```


## 1. The Records
To ensure that the View cannot accidentally modify the state of the game, we utilize Records as **Data Transfer Objects**. 

### `BoardViewModel`
This record represents the visual state of the board. It flattens the complex Domain structure into two simple collections optimized for the painting cycle.

It contains: 
* `playerPosition`: a map linking every player to their current position on the grid
* `walls`: a set of the all the walls that has been placed
***
### `PlayerViewModel`
This record represent the player state for the user interface.

It contains:
* `playerId`: which is the player id
* `name`: which is the name of the player
* `wallsRemaining`: the number of walls remining to the corresponding player 
* `isCurrentPlayer`: a boolean which indicates if it is the player's turn
***
## 2. The Interfaces
The View and Controller are strictly decoupled. They interact exclusively through these two interfaces.

### `GameView`

This interface defines what the UI can do. It is implemented by `SwingGameView`. The Controller holds a reference to GameView, not the concrete Swing class.

Capabilities:
* **Rendering**: Commands to update the board visualization or highlight specific cells
* **Feedback**: Commands to display messages, error alerts, or the "Game Over" screen
* **State Management**: Commands to update the side panel info or enable/disable buttons (like Undo)

It translates abstract commands, like `showError`, into concrete UI actions. It also allows us to potentially swap the Swing UI for a JavaFX or Console UI without changing a single line of code in the Controller
***
### `ViewListener`
This interface defines **what events the user can trigger**. It is implemented by the Controller. The View calls these methods to report raw physical interactions.

Capabilities:
* **Game Lifecycle**: Notifications that a "New Game", "Undo", or "Quit" was requested
* **Spatial Interaction**: Notifications that a specific Cell was clicked (potential move) or a Wall was placed at a specific intersection
***

## 3. Swing Implementation
These classes provide the concrete implementation of the interfaces using the Java Swing library.

### `SwingGameView`

This is the main application window (`JFrame`). It acts as the Composition Root for the UI elements.

What it does:
* It implements a **Layered Architecture** within the window. Instead of using separate pop-up windows, it stacks panels on top of each other. This allows "Welcome Screens" and "Victory Messages" to appear as semi-transparent overlays on top of the game board
* It initializes all sub-components and connects the `ViewListener` to them
***
### `BoardPanel`

This is the most complex component, responsible for the actual drawing of the 9x9 grid.

It draws elements in a strict sequence to ensure visual correctness:
1. Grid Lines
2. Move Highlights
3. Hover Ghosts (The transparent piece following the mouse)
4. Placed Walls
5. Pawns

It contains a algorithm to interpret mouse movements: `void handleMouseMove(MouseEvent e)`. Since the user can click both Cells (to move) and Intersections (to place walls) on the same panel, this class analyzes the mouse position within a cell.
* If the mouse is near an edge, it interprets the intent as a Wall Placement
* If the mouse is in the center, it interprets the intent as a Pawn Move
***
### `PlayerInfoPanel`

This panel manages the display of player cards on the right side of the screen.

What it does:

* It renders a "Card" for each player containing their name, color, and wall count
` Based on the `isCurrentPlayer` flag from the `PlayerViewModel`, it dynamically updates borders and background colors to visually indicate whose turn it is
