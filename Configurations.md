# Configurations

This library can be configured to your project's needs in the `__MCTS_CONFIGS__` script. Available options are:

## Presampling Options (Games with Randomization Only)

- `MCTS_DEFAULT_PRESAMPLE_N`: When expanding a node whose next move is randomization, by default the tree will attempt to sample random outcomes and expand all outcomes found. This option sets the number of tries per sample.
    - If your game does not involve randomization, you may safely leave this at default as it will have no effect.
    - If the effect of randomization is significant and immediate, you should set this to a value high enough to approximate the probability of each outcome by repeated trials. **Note:** If the probabilities are already known from theory (e.g. dice probabilities), you may want to override `presample()` itself and avoid presampling altogether.
    - If the effect of randomization is relatively insignificant and delayed, you may want to consider using 1 for this option to concentrate the playouts on player-controlled moves.

## MCTS Daemon Congestion Control Options

These options manage the congestion control mechanism that `__obj_gmtactician_mcts_daemon__` uses to minimize FPS lags while trying to maximize the number of evaluations performed. It is inspired by [TCP Tahoe's congestion control algorithm](https://en.wikipedia.org/wiki/TCP_congestion_control#TCP_Tahoe_and_Reno).

- `MCTS_MIN_TICKS_PER_STEP`: The absolute minimum number of evaluation ticks per step. This prevents the tree from going nowhere in case of insufficient resources to maintain the FPS.
- `MCTS_DEFAULT_TICKS_PER_STEP`: The starting number of evaluation ticks per step when the MCTS Daemon is spawned by the `evaluateInBackground` method.
- `MCTS_NATIVE_CONGESTION_FACTOR`: (Native only) If `fps_real` falls below this times `room_speed`, the MCTS Daemon will enter congestion control.
- `MCTS_NATIVE_CONGESTION_CUT`: (Native only) The fraction of the current ticks per step rate to cut while in congestion control. Should be strictly between 0 and 1.
- `MCTS_NATIVE_SLOW_START_INCREMENT`: (Native only) The increase in the current ticks per step rate while out of congestion control.
- `MCTS_HTML5_CONGESTION_FACTOR`: (HTML5 only) If `fps` falls below this times `room_speed`, the MCTS Daemon will enter congestion control.
- `MCTS_HTML5_CONGESTION_CUT`: (HTML5 only) The fraction of the current ticks per step rate to cut while in congestion control. Should be strictly between 0 and 1.
- `MCTS_HTML5_SLOW_START_INCREMENT`: (HTML5 only) The increase in the current ticks per step rate while out of congestion control.
