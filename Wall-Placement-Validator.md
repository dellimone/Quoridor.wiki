# Overview
This page documents the wall validation logic implemented in:

- `it.units.quoridor.logic.validation.QuoridorWallPlacementValidator`

The validator enforces the official Quoridor constraints through a **three-step validation pipeline**.

## What is validator responsible for
Similarly to the PawnMovementValidator, the validator for the walls ensures that:
- Walls do not overlap existing blocked edges;
- Walls do not cross perpendicular wall at the same intersection;
- After placng a wall, every player must have **at least one path to their goal**.

## What does the validator _not do_
The wall validator does not:
- modify the actual board;
- update wall counters for each player;
- decide which wall to place.

Its only answer is: _is this placement legal?_

The wall validator depends on:

- `GameRules` -> provides goal positions per player;
- `PathFinder` -> checks reachability (BFS-based);
- `Board` -> provides structural information.

This keeps rule logic separate from board data and path logic, as discussed in the [[Architecture]] page.

## How does this work
The method `canPlaceWall(GameState state, PlayerId player, Wall wall)` performs three checks:

### 1. Overlap Check
```
Set<BlockedEdge> existingBlocked = board.allBlockedEdges();

for (BlockedEdge edge : wall.blockedEdges()) {
    if (existingBlocked.contains(edge)) {
        return false;
    }
}
```
Since each wall blocks exactly two edges, once we place a new wall we need to ensure that no blocked edge of the same time already exists. This is done to prevent:
- identical wall duplication;
- partial overlap with existing walls.

### 2. Crossing Check
```java
boolean crosses = board.walls().stream()
        .anyMatch(wall1 -> wall1.position().equals(wall.position()) &&
                wall1.orientation() != wall.orientation());
```
Two walls cannot:
- share the same grid intersection AND
- have perpendicular orientation


### 3. Path Preservation
This is a **defining constraint** for Quoridor: 
> No wall may completely block a player from reaching their goal

We absolutely do not allow the game to _stall_, since walls cannot be destructed after they have been placed.

To achieve this we:
1. Create a temporary board `Board withWall = board.addWall(wall)`;
2. For every player, check that at least one path exists to any goal tile.

And this is done by leveraging the `PathFinder`, based on BFS.

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/de9a687a-7661-4b0a-a2dd-a2ffb950680d" />


## PathFinder
It abstracts the graph search:
- the nodes are the board positions;
- the edges are allowed orthogonal moves;
- if an edge is blocked in the board by a wall, we remove it in the graph.

Thorugh BFS we have:
- completeness (we are sure to find a path, if there is one);
- correctness (the path that it is returns is a path from the player to the goal);

## Why this design?
- We have clear rule separation: some structural checks (overlap and crossing) and a global check (path finder);
- The board is **never** mutated permanently through validation;
- Goal positions are not hardcoded, but they come from GameRules

Assuming we changed the path algorithm (i.e. A*), the core validation logic would not change (which is what we wanted).

## Some considerations
- If we consider the _worst case_: for each wall placement attempt, we would need to perform BFS for every player over max 81 nodes -> computationally not too expensive overall

- A wall is legal **if and only if**:
  - it does not duplicate blocked edges;
  - it does not cross existing perpendicular wall at the same position;
  - after placement, every player still has a path to their goal
  - if any of the above fail, we return false. 
