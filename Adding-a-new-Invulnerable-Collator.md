## Key Structure

There are five keys that matter for a collator node:

1. The networking key
    - Collator: Can be auto-generated
    - Can be set via CLI with `--node-key` or `--node-key-file`, usually for public bootnodes
    - Used by libp2p for secure node communications and is the public key at the end of the node multiaddr
2. The invulnerable aura key
    - Collator
      - Can be set using `author_insertKey` (in case you want to swap severs without needing to change the chain)
      - Can be auto-generated using `author_rotateKey`
    - Public key must be added to the invulnerables using `collatorSelection.setInvulnerables`
3. The controller account (Sometimes referred to as the `Account ID`)
    - Account used to control the collator
    - When an invulnerable collator, should be the same as the invulnerable aura key
4. The stash account (Sometimes referred to as the `Validator ID`)
    - Not used with collator selection
    - Should be the same as the controller account
5. The session aura key
    - "Owned" by the the controller account
    - Does the actual work of signing blocks
    - Can be rotated by generating a new key on the node with `author_rotateKey`, then calling `session.setKeys` from the controller account

## Collator Setup

1. Create a new full node and match or exceed the [official collator requirements](https://docs.frequency.xyz/)
1. Remember that the node should be able to peer with others, but access to HTTP and WebSocket RPCs should be restricted
1. Wait until the relay chain and parachain are up to date and synced
1. Generate a new Controller Account aura key: `subkey generate`
    - If you want a password, you can add that `subkey generate --password [password here]`
1. Either via "unsafe" RPC or CLI insert the key into the keystore
    - Polkadot Documentation: https://wiki.polkadot.network/docs/maintain-guides-how-to-validate-polkadot#set-session-keys
    - RPC: `author_insertKey` against the collator node with the Controller Account aura key seed phrase
      - If you use a password, you will need to add it to the collator run command with `--password`
    - CLI: `./frequency key insert` *CURRENTLY DOES NOT WORK ON FREQUENCY*
1. Register a session key
    - Suggested: Set your session key as different from your controller account
      - Generate a new aura key on the node with `author_rotateKey` and save the output
      - Submit the Extrinsic: `session.setKeys`
        - keys: The public key response from `author_rotateKey`
        - proof: `0x` (Yes, it is empty)
      - New session keys do not become active until the next session (every ~6h)
    - Minimal: Set your session key as the same as your controller account
      - Using the Controller Account aura key from `author_insertKey`
      - Submit the Extrinsic: `session.setKeys`
        - keys: The hex public key from `author_insertKey` (The Controller Account)
        - proof: `0x` (Yes, it is empty)
      - This sets your session key to match your Controller Account

## Chain Setup

1. Once the Collator is setup, take the Controller Account Aura public key (from `author_insertKey` or the password version of it)
1. Set the new list of invulnerables:
    - Sudo (Rococo, Mainnet for now)
      - `sudo.sudo(call)`
      - `collatorSelection.setInvulnerables`
        - **SUPER IMPORTANT**: List **all** current invulnerables
        - Add the new Aura public key to the end of the list
    - Frequency Council (Mainnet)
      - New Council motion
      - `collatorSelection.setInvulnerables`
        - **SUPER IMPORTANT**: List all current invulnerables
        - Add the new Aura public key to the end of the list
      - Passes with at least 3/5ths of the vote
      - Voting and passing
1. Wait until the next session (sessions are ~6 hours long)