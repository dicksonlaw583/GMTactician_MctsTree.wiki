# Customizing Tree Evaluation

This library ships with a generic MCTS Tree. To tie it to your game, you must inherit from `MctsTree` and make adjustments to it as is applicable.

```
function YourGameMcts(_state) : MctsTree(_state) constructor {
    ...
}
```

## Customizing Interpretation of `PlayoutResult`

**Note: If you choose to use a number in the 0-1 range to represent `PlayoutResult`, you may skip this step as the default `interpret(playoutResult, player)` is designed for it.**

The `interpret(playoutResult, player)` method should return a numeric reward from the perspective of the specified player, based on the outcome described by `playoutResult`. For standard UCT, this should be in the 0-1 range, with 0 representing defeat and 1 representing victory.

**Example:** Using the [Tic-Tac-Toe example's implementation of `PlayoutResult`](Defining-Your-Game#PlayoutResult), a compatible `interpret` method would look like this:

```
function TicTacToeMcts(_state) : MctsTree(_state) constructor {
    static interpret = function(_pr, _player) {
        return lerp(1-_pr[0], _pr[0], _player);
    };
}
```

This would return a verbatim value in the 0-1 range for the X player (1), and the reverse for the O player (0).

## Customizing Steps of the MCTS Cycle

**Note: The built-in defaults should suffice for most simple games. These customizations are optional, but important if you wish to adapt to a wider range of skill levels or implement distinct AI play styles.**

The evaluation cycle is controlled by 6 **static methods**, each of which can be either left alone, overridden by a custom implementation, or re-pointed to a [prefab](Class-Listings#User-Configurable-Actions-and-Prefabs).

| Method | Return Type | Prefabs | Description |
| --- | --- | --- | --- |
| `select(node)` | `MctsNode` | `selectDefault(node)` | Return the child to select from the given player-controlled node. Default behaviour: Choose the child with the highest weight. |
| `roll(node)` | `MctsNode` | `rollDefault(node)` | Return the child to select from the given randomizer-controlled node. Default behaviour: Choose a random child, biased by their respective weights. |
| `expand()` | `Move[]` | `expandDefault()` | Return an array of moves to explore from the current internal state (`state`). Default behaviour: Expand all moves returned by `state.getMoves()` in order. |
| `presample()` | `[Move, real][]` | `presampleDefault()` | Return an array of move-probability array tuples from the current state (`state`). Default behaviour: Run `state.getRandom()` as many times as `settings.presampleN` (defaults to `MCTS_DEFAULT_PRESAMPLE_N`) and tally them, then normalize the weights according to each outcome's proportion of the tallies. |
| `play()` | `Move` | `playDefault()` | Return a move to make on the current internal state (`state`) for the current playout. Default behaviour: Pick a random move among all given by `state.getMoves()`. |
| `reweight(node, parent, reward)` | `real` | `reweightDefault(node, parent, reward)` | Reweight the given node, given its parent node and the incoming reward. Default behaviour: [Standard UCT](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search#Exploration_and_exploitation) |

**Example 1:** Override `play()` to choose moves using a geometric distribution.
```
function BiasedPlayMcts(_state) : MctsTree(_state) constructor {
    static play = function() {
    	var _moves = state.getMoves();
        var _limit = array_length(_moves)-1;
        for (var i = 0; i < _limit; ++i) {
            if (random(1) < 0.5) return _moves[i];
        }
    	return _moves[_limit];
    };
}
```

**Example 2:** Override `select(node)` with the `selectNoisy(node)` prefab.
```
function WeakenedPlayMcts(_state) : MctsTree(_state) constructor {
    static select = selectNoisy;
    settings.selectNoise = 0.3;
}
```
