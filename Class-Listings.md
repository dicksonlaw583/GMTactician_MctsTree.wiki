# Class Listings

## `MctsTree(state)`

| Field | Type | Description |
| --- | --- | --- |
| `isPlayingOut` | `bool` | Whether the tree is in the playout phase. |
| `pliesLeft` | `real` | Number of plies left in the current evaluation. |
| `pliesMax` | `real` | Total number of plies in the current evaluation. |
| `root` | `Struct.MctsNode` | The current root node. |
| `rootMemo` | `Memo` | A checkpoint for the internal state's original layout. |
| `selectPath` | `Array<Struct.MctsNode>` | Array of selected nodes starting from the root. |
| `settings` | `struct` | A place for storing configuration values for prefabs. |
| `state` | `State` | The internal game state of the tree. |

### Evaluation

- `evaluate(maxPlies, maxPlayouts, [maxTime])`: Evaluate this MCTS tree for up to the given number of playouts, with up to `maxPlies` plies per playout (0 for unlimited plies). Return the number of playouts actually done.
- `evaluateInBackground(maxPlies, maxPlayouts, [maxTime], [callback])`: Evaluate this MCTS tree in the background. Return the instance ID of the daemon.
- `evaluateTick()`: Make one playout ply or one expansion. Return true when a playout is just completed or a leaf node gets selected, false otherwise.
- `evaluateReset()`: Reset the evaluation state back to original, clear the selection path, and stop the playout if any.

### Picking / Making Moves

- `getBestMove()`: Return the move that the MCTS tree thinks is the best (i.e. most visited).
- `getBestMoveSequence([n])`: Return an array of up to n subsequent moves that the MCTS tree believes is optimal for all players. Default: Go as far as the tree could read.
- `getRankedMoves([n])`: Return an array of up to n candidate next moves, ranked top-to-bottom by how good the MCTS tree thinks it is (i.e. number of visits). Default: Return all evaluated candidate next moves.
- `getRankedMovesVerbose([n])`: Return a 2D array of up to n candidate next moves and associated properties; each row is `[move, number of visits, equity, weight]`. Default: Return all evaluated candidate next moves.
- `reroot(moves)`: Re-root the tree to the state that results from making the given sequence of moves from the root state. Return whether at least some part of the original subtree is still valid.

### User-Configurable Actions and Prefabs

- `expand()`: Return an array of moves to explore from the current internal state.
    - `expandDefault()`: (default) Expand all moves returned by `state.getMoves()` in order.
    - `expandFrac()`: Expand only `settings.expandFrac` of all moves returned by `state.getMoves()`. `settings.expandFrac` must be greater than 0 (no move expanded) and less than or equal to 1 (all moves expanded). Lower values help accelerate the evaluation, but increase the risk of missing a good move (which may be useful if you want a weaker AI on purpose).
    - `expandShuffled()`: Same as the standard expand, but the array is shuffled. This helps alleviate move biases when evaluating with few playouts.
- `interpret(playoutResult, player)`: Return a numeric reward from the perspective of the specified player.
    - `interpretDefault(playoutResult, player)`: (default) Return `playoutResult` for player 1 and `1-playoutResult` for player 0, with values in between interpolated.
- `play()`: Make a move on the current internal state for the current playout.
    - `playDefault()`: (default) Pick a random move among all given by `state.getMoves()`.
    - `playNth()`: Always use the `settings.playNth`-th move given by `state.getMoves()` (or the closest to it if there aren't enough moves).
    - `playNthBest()`: Always use the (`settings.playNthBest`)-th move given by `state.getMoves()` (or the closest to it if there aren't enough moves), ranked according to `settings.stateHeuristic(resultState)` descending.
- `presample()`: Return an array of move-probability array tuples from the current state (`state`).
    - `presampleDefault()`: (default) Run `state.getRandom()` as many times as `settings.presampleN` (defaults to `MCTS_DEFAULT_PRESAMPLE_N`) and tally them, then normalize the weights according to each outcome's proportion of the tallies.
- `reweight(node, parent, reward)`: Update the given node's weight, given the incoming reward and the node's parent.
    - `reweightDefault(node, parent, reward)`: (default) Reweight the node using [Standard UCT](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search#Exploration_and_exploitation).
    - `reweightUct(node, parent, reward)`: Update the given node's UCT weight and cumulative reward, given the incoming reward and `settings.uctC`
- `roll(node)`: Return a randomly selected a child node.
    - `rollDefault(node)`: (default) Choose a random child, biased by their respective weights.
    - `rollUniform(node)`: Choose each children at uniform distribution, ignore their weights.
- `select(node)`: Return the selected child of the given node.
    - `selectDefault(node)`: (default) Choose the child with the highest weight.
    - `selectNoisy(node)`: Choose a random child `settings.selectNoise` amount of the time (should be in [0, 1]), and the highest weighted child the rest of the time. More noise tends to result in worse play.

## `MctsNode(move, lastPlayer, player)`

| Field | Type | Description |
| --- | --- | --- |
| `children` | `Array<MctsNode>` or `undefined` | Children of this node. |
| `lastPlayer` | `Player` or `undefined` | The previous player to make a move. |
| `move` | `Move` | The move made to get to this node. |
| `player` | `Player` or `undefined` | The current player to make a move. `undefined` denotes the randomizer, any other value denotes a player. |
| `reward` | `real` | The cumulative reward in this node. |
| `visits` | `real` | The number of times this node has been visited. |
| `weight` | `real` or `undefined` | The selection weight of the current node. |

- `toString()`: Return a rough string summary of this node.

## `__obj_gmtactician_mcts_daemon__` (Object)

| Field | Type | Description |
| --- | --- | --- |
| `bestMove` | `Move` or `undefined` | The move that this daemon thinks is the best, if available. |
| `callback` | `function` or `undefined` | A method taking a single `Move` that should be run when evaluation is complete. If defined, self-destruct on completion unless it returns true. |
| `congestionFactor` | `real` | If `fps_real` (native) or `fps` (HTML5) falls below this times `room_speed`, the MCTS Daemon will enter congestion control. |
| `congestionCut` | `real` | The fraction of the current ticks per step rate to cut while in congestion control. Should be strictly between 0 and 1. |
| `donePlayouts` | `real` | Number of playouts already evaluated. |
| `maxPlayouts` | `real` | Total number of playouts assigned to this daemon. |
| `maxTime` | `real` | Maximum number of milliseconds that this daemon is allowed to run. |
| `progress` | `real` | Evaluation progress in 0-1 range (0=just started, 1=done). |
| `ready` | `bool` | Whether this daemon is done evaluating the tree. |
| `slowStartIncrement` | `real` | The increase in the current ticks per step rate while out of congestion control. |
| `startTime` | `real` | Number of milliseconds elapsed since startup when this daemon was created. |
| `tree` | `Struct.MctsTree` | The tree being evaluated. |
