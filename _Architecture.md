## General architecture

The system is structured into three main layers:

### Domain Layer
Pure data structures describing the game state:
- `GameState`
- `Board`
- `Player`
- `Position`
- `Wall`

No business logic is contained here.

---

### Engine - Generator Layer
Responsible for coordinating game flow: state changes when validators check legality of moves given the current GameState, handles undo and reset requests. 

The engine orchestrates move generation and delegates legality checks **completely** to validators.

---

### Validation Layer
Encapsulates rule enforcement:
- `PawnValidator`
- `WallValidator`

All rule logic is isolated here and its only role is answer "_given the current GameState, is this move valid?_"

---

## Work 
***
Flow Overview

```mermaid
graph TD
UI --> Controller
Controller --> Engine 
Engine --> Generator
Generator --> Validator 
Validator --> Rules
```