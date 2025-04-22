Help for adding a new pallet

## Project Structure

```bash
Frequency
├── Cargo.toml                  <-- Workspace defined here: add imports 
├── runtime
│   ├── common
│   │   ├── Cargo.toml
│   │   └── src
│   │       ├── constants.rs
│   │       ├── extensions
│   │       ├── fee.rs
│   │       ├── lib.rs          <-- Most changes in this file: Initialize Runtime for new pallet
│   │       ├── proxy.rs
│   │       ├── signature.rs
│   │       └── weights
│   ├── frequency
│   │   ├── build.rs
│   │   ├── Cargo.toml
│   │   └── src
│   │       ├── ethereum.rs
│   │       ├── genesis
│   │       └── lib.rs
│   └── system-runtime-api
│       ├── Cargo.toml
│       └── src
│           └── lib.rs
|
├── pallets                     <-- New custom pallet package goes here
├── node
│   ├── build.rs
│   ├── Cargo.toml
│   ├── cli
│   │   ├── build.rs
│   │   ├── Cargo.toml
│   │   └── src
│   │       ├── benchmarking.rs
│   │       ├── cli.rs
│   │       ├── command.rs
│   │       ├── export_metadata_cmd.rs
│   │       ├── lib.rs
│   │       ├── run_as_localchain.rs
│   │       ├── run_as_parachain.rs
│   │       └── runtime_version_cmd.rs
│   ├── cli-opt
│   │   ├── Cargo.toml
│   │   └── src
│   │       └── lib.rs
│   ├── service
│   │   ├── Cargo.toml
│   │   └── src
│   │       ├── block_sealing.rs
│   │       ├── chain_spec
│   │       ├── chain_spec.rs
│   │       ├── common.rs
│   │       ├── lib.rs
│   │       ├── rpc
│   │       └── service.rs
│   └── src
│       └── main.rs
```

## Common Checklist/Reminders
- Setup feature flags if any and map them through the dependency chain
- Weights setup
- Benchmarks: Add it to `scripts/run_all_benchmarks.sh`
- Map `try-runtime` feature through
- Map `std` feature through
- Update spec version
- Additional notes and documentation templates in `pallets/README.md

## Internal Pallet
- Benchmarks: Add a new make benchmark-[pallet name]

## External/Substrate Pallet
- All configuration setup
  - Mainnet
  - Paseo