# Defining Your Game

To implement this library, first you must define the rules of your game in terms of 5 elementary developer-specified types.

## `Move`

A move represents an action performed by a player or the randomizer. This can be any garbage-collectible type that support being turned to a string using `string()` (e.g. number, string, array, struct).

## `Player`

A player represents a non-random agent in the game. This can be any garbage-collectible type that support being turned to a string using `string()`, except for `undefined` (reserved for randomizer).

## `Memo`

A memo is a portable, lightweight summary that a state can revert to on-demand. This can be any garbage-collectible type (e.g. array, struct, string).

## `PlayoutResult`

A playout result is a portable, lightweight summary that describes the current outcome of the game. Can be any garbage-collectible type (e.g. number, string, array, struct).

## `State`

A state is a typed struct representing the current layout of the game, as well as the rules and available actions of the game. It must implement the following methods:

| Method | Return Type | Description |
| --- | --- | --- |
| `readMemo(memo)` | - | Restore the state to the given memo. |
| `getMemo()` | `Memo` | Return a memo from the current state. |
| `clone()` | `State` | Return an exact copy of the current state. |
| `isFinal()` | `bool` | Return whether the current state represents a finished game. |
| `getMoves()` | `Array<Move>` | Return an array of moves possible from the current state. You may assume that the game is not already over. |
| `getRandom()` | `Move` | Return a random outcome from the current state. You may assume that the game is not already over and will be controlled next by the randomizer. **Only mandatory for games involving randomization.** |
| `getCurrentPlayer()` | `Player` or `undefined` | Return who is the current player. If a randomization is pending, return `undefined` instead. |
| `isLegal(move)` | `bool` | Return whether the given move is legal given the current state. You may assume that the game is not already over. |
| `applyMove(move)` | - | Make the specified move on the current state, and update the layout and/or the current player accordingly. |
| `getPlayoutResult()` | `PlayoutResult` | Return a playout result describing the current state. |

# Example using Tic-Tac-Toe

For convenience, the board will be represented by a single 9-entry array under this scheme:

```
0 | 1 | 2
--+---+---
3 | 4 | 5
--+---+---
6 | 7 | 8
```

## `Move`

Use numbers 0-8 to represent each square of the board.

## `Player`

Use 0 to represent O and 1 to represent X. The opponent of player `p` is then `1-p`. Also use -1 to denote an unoccupied square.

## `Memo`

Use a 10-entry array. Entries 0-8 represent squares of the board, entry 9 represents who is to play.

## `PlayoutResult`

Use a 4 entry array. The first entry is the current score (0 for O win, 1 for X win, 0.5 for tie, `undefined` for unfinished), the other three entries contain the winning square numbers if applicable.

## `State`

```
function TicTacToeState(_board) constructor {
	board = _board;

	static readMemo = function(memo) {
		array_copy(board, 0, memo, 0, 10);
	};

	static getMemo = function() {
		var memo = array_create(10);
		array_copy(memo, 0, board, 0, 10);
		return memo;
	};

	static clone = function() {
		return new TicTacToeState(getMemo());
	};

	static isFinal = function() {
		return !is_undefined(getPlayoutResult()[0]);
	};

	static getMoves = function() {
		var moves = [];
		var ii = 0;
		for (var i = 0; i < 9; ++i) {
			if (board[i] < 0) {
				moves[ii++] = i;
			}
		}
		return moves;
	};

	static getRandom = function() {
		show_error("Tic Tac Toe is not a game of chance.", true);
	};

	static getCurrentPlayer = function() {
		return board[9];
	};

	static isLegal = function(move) {
		return (move >= 0) && (move < 9) && (board[move] < 0);
	};

	static applyMove = function(move) {
		board[@move] = board[9];
		board[@9] = 1-board[9];
	};

	static getPlayoutResult = function() {
		// Diagonals
		if (board[4] >= 0) {
			if (board[0] == board[4] && board[4] == board[8]) return [board[0], 0, 4, 8];
			if (board[2] == board[4] && board[4] == board[6]) return [board[2], 2, 4, 6];
		}

		// Rows
		for (var i = 0; i <= 6; i += 3) {
			if (board[i] >= 0 && board[i] == board[i+1] && board[i] == board[i+2]) return [board[i], i, i+1, i+2];
		}

		// Columns
		for (var i = 0; i <= 2; ++i) {
			if (board[i] >= 0 && board[i] == board[i+3] && board[i] == board[i+6]) return [board[i], i, i+3, i+6];
		}

		// Any empty square is not done
		for (var i = 0; i < 9; ++i) {
			if (board[i] < 0) return [undefined, undefined, undefined, undefined];
		}

		// Filled board is done
		return [0.5, undefined, undefined, undefined];
	};
}
```
