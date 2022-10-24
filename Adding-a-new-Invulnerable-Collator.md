## Collator Setup

1. Create a new full node and match or exceed the [official collator requirements](https://docs.frequency.xyz/)
1. Remember that the node should be able to peer with others, but access to HTTP and WebSocket RPCs should be restricted
1. Wait until the relay chain and parachain are up to date and synced
1. Generate a new Aura key: `subkey generate`
    - If you want a password, you can add that `subkey generate --password [password here]`
1. Either via "unsafe" RPC or CLI insert the key into the keystore
    - Polkadot Documentation: https://wiki.polkadot.network/docs/maintain-guides-how-to-validate-polkadot#set-session-keys
    - RPC: `author_insertKey` against the collator node with the Aura key seed phrase
      - If you use a password, you will need to add it to the collator run command with `--password`
    - CLI: `./frequency key insert` *CURRENTLY DOES NOT WORK ON FREQUENCY*
1. Rotate your session key (Is this actually required? I would think insert key would be enough and then use itself...)
    - `author_rotateKey` against the collator node
    - Save the public key that it produces
1. Register your session key
    - Using the Aura key from `author_insertKey`
    - Submit the Extrinsic: `session.setKeys`
      - keys: The public key from `author_rotateKey`
      - proof: `0x` (Yes, it is empty)

## Chain Setup

1. Once the Collator is setup, take the Aura public key (from `author_insertKey` or the password version of it)
1. Set the new list of invulnerables:
    - Sudo (Rococo, Mainnet for now)
      - `sudo.sudo(call)`
      - `collatorSelection.setInvulnerables`
        - **SUPER IMPORTANT**: List all current invulnerables
        - Add the new Aura public key to the end of the list
    - Frequency Council (Mainnet)
      - New Council motion
      - `collatorSelection.setInvulnerables`
        - **SUPER IMPORTANT**: List all current invulnerables
        - Add the new Aura public key to the end of the list
      - Passes with at least 3/5ths of the vote
      - Voting and passing
1. Wait until the next session (sessions are ~6 hours long)