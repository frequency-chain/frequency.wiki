```sh
.cspell/ # custom dictionary of Frequency terms based on CSpell checker
.maintain/ # templates necessary to maintain the project (ex. generating weights)?
ci/ # CI related scripts
common/ # common things shared between pallets (ex. types, primitives, etc.)
designdocs/ # temporary docs mostly for alignment for the team and will be deleted as features being built and released
docs/images/ # images used in documentation 
js/ # types get generated to be used for any UI that wants to use the Frequency platform
  |_api-augment/ # auto-generate RPC related types 
node/ #
  |_cli/ #
  |_service/ #
  |_src/ #
pallets/ # internal pallets?
res/ #
  |_genesis/ #
  |   |_local/ #
  |   |_mainnet/ #
  |   |_testnet/ #
  |_rococo-local.json #
runtime/ #
  |_frequency #
  |_frequency-local #
  |_frequency-rococo #
scripts/ #
target/ # output directory for compiled code 
Dockerfile # image with Frequency binary built from main branch
Makefile # 
```