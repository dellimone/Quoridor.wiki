# Overview
The actual implementation can be found in `it.units.quoridor.logic.validation`.

The idea is starting by what we wanted the validator to answer, which for us was:
> Given a `GameState`, a `PlayerId`, and a **target** (clicked cell) is the pawn move legal according to Quoridor rules?

## What is validator responsible for
The PawnMovementValidator in particular is responsible for:
- validating **simple steps** = orthogonal (in one of the cardinal directions w.r.t. current position of the pawn) and by one tile;
- validating **straight jumps** over an adjacent pawn (two tiles, same axis);
- validating **diagonal jumps** _only when_ straight jump is blocked.

## What does the validator _not do_
This validator does not:
- generate all possible moves;
- modify the `GameState`;
- decide which move is best.

It only answers either **legal** is move is actually permitted by the Quoridor rules, **illegal** otherwise.

## API
We have two types of validation:

### Direction-based
`canMovePawn(GameState state, PlayerId player, Direction direction)`
Used when the engine wants to validate a “move one step in a direction”, with **optional jump** behaviour.

Key ideas:
- attempts `from.tryMove(direction)`;
- checks **no wall** on that edge;
- allows:
  - stepping into an empty tile, OR
  - jumping if the adjacent tile is occupied and the jump is legal.

### Target-based (main)
`canMovePawn(GameState state, PlayerId player, Position target)`
Used when the engine has a concrete target position (e.g., after move generation).

This method dispatches based on **Manhattan distance** (!!).

#### How does this actually work?
We have:
- `dr = target.row - from.row`
- `dc = target.col - from.col`
- `MD = |dr| + |dc|` <- Manhattan distance

And the idea is:
- If the Manhattan distance is 1, then we are dealing with a simple step;
- If it is 2, then we are working with either a straight or diagonal jump;
- It is illegal otherwise.

So we do not "guess" movement type.


#### Why the Manhattan distance?
In this case, given how Quoridor is structured, the Manhattan distance fits the possibly pawn movement cases perfectly, since:
- **Step** = 1 tile orthogonally -> `MD=1`
- **Straight jump** = 2 tiles in one axis -> `MD=2` (and `(abs(dr)=2 XOR abs(dc)=2)`);
- **Orthogonal jump** = 1 tile row + 1 tile col -> `MD=2` with `(abs(dr)=1 && abs(dc)=1)`

So we **do not have ambiguity**
<img width="1320" height="420" alt="image" src="https://github.com/user-attachments/assets/09f78e4a-6349-4f84-a3f6-577d8c6a8fdc" />


#### 1. Simple step
Implemented by:
- `canStep(Board board, Position from, Direction dir)`

For a _standard step_, the conditions are:
1. `from.tryMove(dir)` succeeds (we need to be of course inside the board);
2. the there is **no wall** between `from` and `to` (`!board.isEdgeBlocked(from, dir)`);
3. the destination tile is **empty** (`board.occupantAt(to).isEmpty()`).

If all hold then we say the step move is legal.

#### 2. Straight jump
Implemented by:

- `canStraightJump(Board board, Position from, Direction dir)`
- and internally uses `canJump(Board board, Position occupiedAdj, Direction dir)`

For a straight jump, the consitions are:
1. Adjacent tile in `dir` exists and is not blocked by a wall from `from`;
2. Adjacent tile is **occupied** (some pawn is there, jumping over wall not allowed!);
3. Tile “behind” the adjacent pawn exists (not out of board);
4. No wall blocks the movement from the adjacent pawn to the tile behind;
5. Landing tile is **empty**

If all hold, then we have a legal straight jump.

In particular, we need to check whether we do not have a wall possibly blocking our jump:
`canJump(board, occupiedAdj, dir)` checks:
- `occupiedAdj.tryMove(dir)` exists (not a board edge)
- walls are not blocking *either* direction:
  - `board.isEdgeBlocked(occupiedAdj, dir)` or
  - `board.isEdgeBlocked(behind, dir.opposite())`
- landing `behind` is empty

This is done because we do not want the case:
> “jump allowed even when a wall blocks the square behind the opponent”


#### 3. Diagonal Jump

Implemented by:

- `canDiagonalJump(Board board, Position from, Position target, int stepDr, int stepDc)`

This rule applies when:
- target is diagonal (`abs(dr)=1 && abs(dc)=1`);
- a pawn is adjacent in the “front direction” (not a wall);
- a straight jump in that front direction is **not** possible (otherwise, no diagonal jump);
- the diagonal edge from the adjacent pawn to `target` is not blocked;
- `target` is empty and in the board.

We actually have two symmetric cases, since a diagonal can be reached in two symmetric ways:

- **viaVertical**:
  1. move 1 step vertically to `adj`;
  2. `adj` must be occupied;
  3. straight jump vertically must be blocked (`!canStraightJump(...)`);
  4. move 1 step horizontally from `adj` to reach `target`;
  5. that horizontal edge must not be blocked;

- **viaHorizontal**:
  same logic with axes swapped

If either path holds, then the requested diagonal jump is legal.

#### Why check `!canStraightJump`?

In Quoridor, diagonal is **only** allowed when the direct jump is impossible because:
- there is a wall behind the adjacent pawn, or
- the board edge prevents jumping.

So diagonal is explicitly gated by “straight jump is not legal”; simple steps could still be legal.

Both the straight and the diagonal jump are then employed in the "Distance-2 dispatcher", which computes `stepDr = sign(dr)`, `stepDc = sign(dc) then:
- if the move is “two squares straight” → attempt `canStraightJump`
- else if diagonal (1,1) → attempt `canDiagonalJump`
- else → false