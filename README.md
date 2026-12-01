# Tiny checkers engine (4 KB)

8x8 English draughts engine in one Python file (standard library only):
negamax alpha-beta + iterative deepening on a fixed node budget (never a
clock), transposition table, killer moves, history heuristic, PVS,
capture quiescence, piece-square evaluation with tempo and mobility.
Deterministic: the same position always gets the same move.

Plays through the env at MAKEFUN_ENV_URL (POST /game, /move, /resign).
`main.py` is a zlib-compressed payload with a tiny unpacker; it unpacks to
the readable source (see the build session transcripts). MIT licensed.
