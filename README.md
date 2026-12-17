# XFChess protocol models

TLA+ models of how [XFChess](https://github.com/trilltino/XFChess) moves travel
between players and settle on Solana. The TLC model checker explores every
ordering of events in a small, bounded world and reports any that break a rule.

| Model | Checks that |
|---|---|
| `braid/BraidAuth.tla` | only a game's two players can append to its move log |
| `braid/Delivery.tla` | a move arriving by gossip and by the server log is applied once, and a reconnecting player resumes without losing or repeating moves |
| `causal/CausalChain.tla` | each move names its parent, so a game's history cannot fork, even with a dishonest player |
| `settlement/SolanaFinality.tla` | only authorised signers commit results, in one order, without replays |

Each `.cfg` file starts with `\* EXPECT:`. `PASS` cases model the real design and
must hold. Mutant cases switch off one safeguard and must fail with the named
invariant, which shows the checker catches the bug that safeguard prevents.

## Running

Needs Java 11+ and Python 3.

```sh
python check.py --setup   # downloads TLC 1.7.4 and verifies its checksum
python check.py           # runs every case; or one suite: --suite causal
```

Working files go to `.runs/`; `.tools/` holds the checker. Both are ignored.
