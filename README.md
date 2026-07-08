# Aiza

> Another `grep` clone built with Rust

## Prerequisites
- `cargo`

## Installation

```bash
git clone https://github.com/AinaKANTY/aiza.git
cd aiza
cargo build --release
```

The binary will be located at `./target/release/aiza`.

## Usage

You can run the project directly using `cargo run` by passing your search query and the target file path after the `--` flag:

```bash
cargo run -- <query> <path/to/file>

```

### Example

```bash
cargo run -- "fn main" src/main.rs

```

Alternatively, if you built the release version, copy the binary to your path or run it directly:

```bash
./target/release/aiza "your_search_query" /path/to/file.txt

```
