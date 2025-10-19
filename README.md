# chess-potato-alphabet-42

A UCI-compatible chess engine written in Rust that implements a highly sophisticated "42nd move selection" strategy.

## What it does

This engine selects the 42nd move (modulo number of legal moves) from the lexicographically sorted list of UCI legal moves.

## Usage

```bash
cargo run

# or

cargo build --release
```

Then communicate via UCI protocol commands (uci, position, go, quit, etc).

## License

WTFPL
