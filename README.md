# ADI Stack OS

ADI Stack OS is a new state transition function implementation that enables multiple execution environments (EVM, EraVM, Wasm, etc.) to operate within a unified ecosystem. It is implemented in Rust and compiled into a RISC-V binary, which can later be proven using the `adi-stack-airbender-system`.

ADI Stack utilizing the [MatterLabs zkOS stack](https://github.com/matter-labs/zksync-os)

## Documentation

The most recent documentation can be found here:

- [In-repo documentation](./docs/README.md)
- [Repository structure](./docs/repository_structure.md)

## How to build

### One-time setup
Run the following commands to prepare your environment (only needed once):

```bash
rustup target add riscv32i-unknown-none-elf
cargo install cargo-binutils && rustup component add llvm-tools-preview
```

ZKsync OS is built for two targets:
- Your host platform, used by the sequencer to execute blocks/batches.
- RISC-V, used to produce a binary that is later proved by a RISC-V prover (Airbender).

### Build for host platform
```bash
cargo build --workspace
```

### Build for RISC-V

#### Reproducible build

To build RISC-V binaries in a reproducible way, use the following command (requires Docker):

```bash
./zksync_os/reproduce/reproduce.sh
```

#### Manual build

Navigate to the `zksync_os` directory and run:
```bash
./dump_bin.sh --type for-tests
```

For other build modes, check `zksync_os/dump_bin.sh`.

## Testing

### Integration and unit tests

Build `zksync_os` first for tests that execute the proof-running path:
```bash
cd zksync_os && ./dump_bin.sh --type for-tests
```

Run workspace tests:
```bash
cargo test --workspace
```

Note: `cargo test --workspace` does **not** include directories excluded in root `Cargo.toml` (for example `zksync_os`, `tests/fuzzer`, `tests/evm_tester`, `tests/instances/eth_runner`).

Integration tests are mainly organized in `tests/instances/` using the rig in `tests/rig/`.

You can set the `CSR_READS_DUMP` env variable to dump CSR reads for proving (witnesses) and then run any test.
It will create a CSR file with the path `CSR_READS_DUMP`.

**Using the Prover CLI**

The Prover CLI is part of the `adi-stack-airbender-system` repository, located in the [tools/cli](https://github.com/ADI-Foundation-Labs/ADI-Stack-Airbender-System/tree/main/tools/cli) directory.

Run the following from the zksync-airbender repository:

```
mkdir zkee_output

cargo run --profile cli --no-default-features -p cli prove --bin ../zksync-os/zksync_os/for_tests.bin --input-file ${CSR_READS_DUMP} --output-dir zkee_output
```

This generates multiple proof files in the `zkee_output` directory. For recursion (compressing proofs into fewer files), refer to the instructions in the `adi-stack-airbender-system` repository.

## Policies

- [Contribution policy](CONTRIBUTING.md)

## License

ZKsync OS is distributed under the terms of either

- Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <https://opensource.org/blog/license/mit/>)

at your option.

## Official Links

- [Website](https://adi.foundation)
- [Docs](https://docs.adi.foundation/)
- [Github](https://github.com/ADI-Foundation-Labs/)
- [X](https://x.com/adi_foundation)
- [X for ADI Chain announcements](https://x.com/ADIChain_)
- [LinkedIn](https://www.linkedin.com/company/adifoundation/)
- [Discord](http://discord.gg/adi-foundation)
