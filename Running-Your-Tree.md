# Running Your Tree

Once your tree is set up, you can run it for some number of playouts and then ask it to return a move that it believes is the best.

## Deciding the number of playouts

The number of playouts determines the play strength of the MCTS Tree. Generally:

- The more playouts the tree runs, the better the calculated best move becomes.
- More complex games need more playouts to play reasonably.
- A custom-made `play()` method that incorporates game-specific strategy reduces the number of playouts needed for reasonable play.

As a reference, it takes 500 playouts for a stock MCTS to learn to play Tic-Tac-Toe perfectly.

## Synchronous Mode

Synchronous mode blocks the game while it runs the assigned number of playouts using `evaluate`.

```
var tree = new YourGameMcts(state);
tree.evaluate(0, 1000);
show_message("The best moves is: " + string(tree.getBestMove()));
```

This mode is best suited for when you're studying the game programmatically.

## Asynchronous Mode

Asynchronous mode uses idle time between steps to incrementally run the assigned number of playouts using `evaluateInBackground`. This method creates and returns the instance ID of the [MCTS Daemon](Class-Listings#__obj_gmtactician_mcts_daemon__-Object), which you can optionally use to track evaluation progress and retrieve the move when it is done.

```
tree = new YourGameMcts(state);
daemon = tree.evaluateInBackground(0, 1000);
```
```
if (instance_exists(daemon)) {
    draw_healthbar(x, y, x+100, y+16, daemon.progress*100, c_black, c_red, c_green, 0, true, true);
    if (daemon.ready) {
        draw_text(x, y+32, "The best move is: " + string(daemon.bestMove));
    }
}
```

You can also optionally set a time limit in milliseconds and/or specify a callback method that should run when the MCTS Daemon is done.
```
tree = new YourGameMcts(state);
tree.evaluateInBackground(0, 1000, 10000, function(move) {
    /* Use the calculated move here */
});
```

This mode is best suited for user-facing applications.

## Retrieving the Calculated Move

After evaluation is done, you can use any of these functions to get the MCTS tree's opinion on what move is best.

- `getBestMove()`: Return the move that the MCTS tree thinks is the best (i.e. most visited).
- `getBestMoveSequence([n])`: Return an array of up to n subsequent moves that the MCTS tree believes is optimal for all players. Default: Go as far as the tree could read.
- `getRankedMoves([n])`: Return an array of up to n candidate next moves, ranked top-to-bottom by how good the MCTS tree thinks it is (i.e. number of visits). Default: Return all evaluated candidate next moves.
- `getRankedMovesVerbose([n])`: Return a 2D array of up to n candidate next moves and associated properties; each row is `[move, number of visits, equity, weight]`. Default: Return all evaluated candidate next moves.

Asynchronous mode also allows you to use a callback to automatically get the result of `getBestMove()`.
