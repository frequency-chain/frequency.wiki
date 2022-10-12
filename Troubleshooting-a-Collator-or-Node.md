WIP Notes


## Helpful Logging Options
- `-lsync=trace` Sync issues
- `-lcumulus-collator=trace` Collator not collator.

## Important things to remember
- The Parachain overview page is just reporting what it knows from your parachain, it is **not** information from the relay chain.
  - Getting the information from the relay chain? Chain state: `paras.heads(paraId)`
- Relay chain events about `paraInclusion` might not be on the exact block that the parachain submitted on. Looking +/- 5 blocks is good.
  - Usually `CandidateBacked` is the block before `CandidateIncluded`
- Relay Chain Events
  - `paraInclusion.CandidateBacked`: Parachain collator has pushed a candidate to the relay chain
  - `paraInclusion.CandidateIncluded`: Relay chain has finalized a candidate
