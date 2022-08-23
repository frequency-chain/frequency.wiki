```sh
.cspell/ # custom dictionary of Frequency terms based on CSpell checker
.maintain/ # templates necessary to maintain the project (ex. generating weights)?
ci/ # CI related scripts
common/ # common things shared between pallets (ex. types, primitives, etc.)
designdocs/ # temporary docs mostly for alignment for the team and will be deleted as features being built and released
docs/images/ # images used in documentation 
js/api-augmeneted # TypeScript types to be used by clients that want to use Frequency platform
node/ # ?
  |_cli/ #
  |_service/ #
  |_src/ # 
pallets/ # custom pallets developed by Frequency team
res/ # short for "results", a collection of chain specs
  |_genesis/ # specific to first block
  |   |_local/ # Frequency + Rococo local chain spec, compiled WASM and state
  |   |_mainnet/ # Frequency + Polkadot mainnet chain spec, compiled WASM and state
  |   |_testnet/ # Frequency + Rococo testnet chain spec, compiled WASM and state
  |_rococo-local.json # chain spec for Rococo local relay chain, aka Rococo local testnet
runtime/ # supported runtime specs
  |_frequency # - polkadot relay chain (prod)
  |_frequency-local # ? for local development
  |_frequency-rococo # for Rococo testnet
scripts/ # collection of general scripts for building and maintaining the project
target/ # output directory for compiled code 
Dockerfile # image with Frequency binary built from main branch
Makefile # 
```

