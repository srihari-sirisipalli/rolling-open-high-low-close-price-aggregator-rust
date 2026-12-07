# Rolling OHLC Price Aggregator (Rust)

A Rust library crate and command-line program that compute a rolling open, high, low and close (OHLC) price per symbol from a stream of order book ticker updates.

## How the calculation works

- The price of each tick is the mean of the best bid `b` and best ask `a`, rounded to 6 decimal places.
- OHLC is kept separately for each symbol `s`.
- On the first tick of a symbol, open, high, low and close all equal the tick price.
- On each later tick, high and low are updated, close becomes the tick price and open is kept.
- A symbol's window restarts only when more than 300000 ms (5 minutes) pass between two consecutive ticks of that symbol, measured on the tick timestamp `T`. The window is not a fixed 5-minute lookback: a symbol that ticks at least every 5 minutes keeps its first open.

## Repository layout

| Path | Contents |
|---|---|
| `rolling_ohlc/` | Library crate. `src/lib.rs` provides `update_ohlc` (applies one tick to the per-symbol state) and `compare_files` (compares an output file with an expected file). `src/main.rs` is a one-tick example and holds the unit tests. |
| `rolling_ohlc/data/` | Sample input, expected output and an earlier output and report. |
| `rolling_ohlc_program/` | Command-line program that depends on `rolling_ohlc`, processes a full input file and writes one OHLC line per tick. |
| `rolling_ohlc_program/data/input/` | Input ticker files `dataset-a.txt` and `dataset-b.txt`. |
| `rolling_ohlc_program/data/expected/` | Expected output for `dataset-a.txt`. |
| `rolling_ohlc_program/data/output/` | Output written by the program. |
| `rolling_ohlc_program/data/report/` | Mismatch report written by the comparison step. |
| `data/` | Copies of the input and expected files. |
| `SOLUTION.MD`, `FLOW_OF_SOLUTION.MD` | Design notes and program flow. |

## Input format

One JSON object per line. The fields used are `s` (symbol), `b` (best bid, string), `a` (best ask, string) and `T` (timestamp in ms). Other fields are ignored.

```json
{"e":"bookTicker","u":1875301568520,"s":"TURBOUSDT","b":"0.3261","B":"226654.3","a":"0.3262","A":"75762.5","T":1662022800005,"E":1662022800010}
```

## Output format

One JSON object per input line, for the symbol that just ticked. `timestamp` is the timestamp of that tick. Prices are strings, written without trailing zeros.

```json
{"symbol":"TURBOUSDT","timestamp":1662022800005,"open":"0.32615","high":"0.32615","low":"0.32615","close":"0.32615"}
```

The expected file pads prices to 6 decimal places (`"0.326150"`). The comparison step parses prices as numbers, so this difference does not count as a mismatch.

## Build, run and test

Requires a Rust toolchain with Cargo.

```sh
cd rolling_ohlc_program
cargo build --release
cargo run --release
```

The program reads `data/input/dataset-a.txt`, writes `data/output/ohlc-5m-a_output.txt`, compares it with `data/expected/ohlc-5m-a.txt`, prints the number of matching and mismatched lines and writes mismatches to `data/report/a_report.txt`. These paths are relative to `rolling_ohlc_program/` and are set in `src/main.rs`; edit them there to process `dataset-b.txt`.

Run the unit tests of the library crate:

```sh
cd rolling_ohlc
cargo test
```
