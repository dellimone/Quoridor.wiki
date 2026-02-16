# Overview
This page documents the implementation of the _Quoridor Game Engine_, which can be found in `it.units.quoridor.engine`.

The engine is the **orchestrator** of the system: it coordinates rule enforcement, state transitions and turn management, while delegating validation logic to the Logic layer and user interactions to the Controller Layer.

It actually sits between:
- Domain layer
- Logic layer

_What it does not do_ is:
- implement board, walls, players... -> domain
- implement movement rules -> logic/validation
- implement wall legality -> logic/validation
- perform pathfinding -> logic/validation
- embed win logic -> logic/validation

It just:
> Coordinates validation -> applies state transition -> checks win -> advances turn

It is constructed with:
- `GameRules`
- `PawnMoveValidator`
- `WallPlacementValidator`
- `WinChecker`

This in particular allows for:
- easy testing, since we can mock the validators when needed in unit tests;
- layer separation, since the engine is completely unaware of _what the rules are_.

The engine maintains the current game state in `GameState state` and the history in `Deque<GameState> history`, keeping track of last player count and names.
Keeping this data allows the engine to:
- reset
- undo
- reinitialize 
all consistently.

## Game Lifecycle
We start a game with: `newGame(PlayerCount playerCount, List<String> playerNames)`, then:
1. Store the configuration for reset;
2. Build the player specifications;
3. Call the factory to create an initial state;
4. Clear undo history.

The engine does not manually build the board -> the setup logic is delegated to the **factory**. This allows the `GameEngine` not to become a **God-class**.

For turn validation, before any actions, the engine checks that:
1. Game is not over;
2. It is actually that player's turn.
If either fail -> `MoveResult.failure`

### Pawn Movement Flaw
`movePawn(PlayerId playerId, Position target)`

#### 1. Check preconditions
- game is not over
- it is the correct player's turn

#### 2. Destination legality
`pawnMoveGenerator.isLegalDestination(state, playerId, target)`

The engine does not call the validator directly, instead it relies on the **generator**, which computes legal destinations (based on the validator).

#### 3. Snapshot Save
Since we allow undoing the last action, after every successful move we save a snapshot and push the current state to the history.

#### 4. Apply move
If a move was valid, since the domain objects are **immutable**, the state transitions return a new `GameState`.

#### 5. Win Check
We then check whether we entered a winning state, in which case we turn `MoveResult.win()`.

#### 6. Advance Turn
If we do not have a win yet, we move onto the next state.

```mermaid
sequenceDiagram
    participant UI
    participant Engine
    participant Generator
    participant Validator
    participant WinChecker

    UI->>Engine: movePawn(player, target)
    Engine->>Engine: validateTurnPreconditions
    Engine->>Generator: isLegalDestination
    Generator->>Validator: canMovePawn
    Engine->>Engine: saveSnapshot
    Engine->>Engine: withPawnMovedTo
    Engine->>WinChecker: isWin?
    Engine->>Engine: withNextTurn
```

### Wall Placement Flow
The idea is, similarly to what happens for pawn movements:

#### 1. Check preconditions
#### 2. Check resources
If a player does not have walls to place anymore, we block the move without ever calling the validator.

#### 3. Structural validator
We call the `wallValidator.canPlaceWall(state, player, wall)` to ask whether we have:
- no overlap;
- no crossing;
- path to goal preservation.

#### 4. Snapshot Save
#### 5. Apply the wall
After all of this, we apply the wall by: `state = state.withWallPlaced(player, wall).withNextTurn()`.

```mermaid
sequenceDiagram
    participant UI
    participant Engine
    participant WallValidator
    participant PathFinder

    UI->>Engine: placeWall(player, wall)
    Engine->>Engine: validateTurnPreconditions
    Engine->>WallValidator: canPlaceWall
    WallValidator->>PathFinder: pathExists (BFS)
    Engine->>Engine: saveSnapshot
    Engine->>Engine: withWallPlaced + withNextTurn

```

## Design decisions
- The engine **does not implement rules**; all the "is this move legal?" passes through the validator.

- All state changes use
```
withPawnMovedTo
withWallPlaced
withNextTurn
withGameFinished
```
to prevent accidental shared mutations and undo inconsistencies.
This was actually changed while developing, in case of `Player`.

## Legal Pawn Destination Query
The method `legalPawnDestinationsForPlayer(PlayerId player)` delegates to the `pawnMoveGenerator` the task of computing all possible legal moves, for that specific player, given the current game state (empty if game is over). This method, which was actually added later, allows for the UI to hightlight valid moves (which we though was a nice touch).

## A summary of the responsabilities
To recap, the engine:
- manages turn order;
- applies state transitions;
- coordinates validation;
- checs win consitions;
- maintains undo history;
- exposes legal moves when asked
and does not contain rule logic, meaning that if we were to check the rule (however), the engine would continue to work as intended.
