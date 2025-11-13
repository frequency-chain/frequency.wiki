## Intro
This process is for performing a runtime upgrade using the PolkadotJS Dashboard.  The two major components to this are authorizing the upgrade and enacting the authorized upgrade.

* If a motion, proposal or referendum is not appearing or showing the right buttons in the dashboard, try reloading the page.
* Required account types for each extrinsic to be submitted:
   * (_Council_) = must be executed using a Frequency Council account before moving to the next step.
   * (_TC_) = must be executed using a Frequency Technical Committee account before moving to the next step.
   * (_Anyone_) = any account with enough tokens may execute this step.
* Legend:
   * UI menu items/panes are in _Italics_
   * Extrinsic names, file names, and commands are in `code format`
   * UI Actions to click on are in **boldface**


## Process Outline / tl;dr
1. [Authorize the upgrade](#authorize-upgrade-process).
2. [Enact the authorized upgrade](#enact-authorized-upgrade).
3. [Update the metadata](#update-the-metadata) for metadata.frequency.xyz
4. [Communicate the upgrade](#communicate-the-upgrade).

## Authorize upgrade process
- [Frequency Paseo Democracy pane](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2F0.rpc.testnet.amplica.io#/democracy)
- [Frequency Mainnet Democracy pane](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2F1.rpc.frequency.xyz#/democracy)

1. Download the Wasm for the chain.  It will be in the Assets section of the release. The file to use is:
   * Frequency Paseo Testnet: `frequency-paseo_runtime-<version>.compact.compressed.wasm`
   * Frequency Mainnet: `frequency_runtime-<version>.compact.compressed.wasm`
1. Type `subwasm info <wasm name>.compact.compressed.wasm` to double check the Wasm output matches is what is in the Release notes. In particular:
   * Verify that "Core version" reflects the same as the subwasm you are doing the upgrade for.  For example, for Testnet the Core version looks like `frequency-testnet-5`.  For Mainnet it would be `frequency-5`
   * Verify the `Blake2-256 hash` output is the same and also matches what you see when you click "hash a file" when submitting the preimage in step 3 below.
1. (_Anyone_)Generate the correct preimage hash
    1. Go to _Governance → Preimages_ and click "**Add preimage**" for `system.authorizeUpgrade`. 
    1. Click "**hash a file**" toggle button, and navigate in the Finder/Explorer window to select the new wasm.
    1. Verify that "_codeHash: H256 (Hash)_" is the same as `Blake2-256 hash` in your subwasm output from before.
    1. Do _not_ submit the transaction.
    1. Copy the `preimage hash` and the `preimage length` values and store them somewhere.
    <img alt="submit preimage screenshot showing what to put in proposal" src="https://github.com/user-attachments/assets/66ae4dd0-3f47-4b77-97ce-32dfc348d436" />
1. (_Technical Council_): Request Preimage
    1. (_TC_) Go to _Developer → Extrinsics_ and select `technicalCommitte.execute`.  
    1. (_TC_) Within **proposal: Call (Proposal)**, select `preimage.requestPreimage`.  
    1. (_TC_) Paste the preimage hash you copied in step 3 above into the `hash` field.  
    1. (_TC_) Paste the preimage length you copied in step 3 above into the `lengthBound` field.  
    1. (_TC_) Submit the transaction.
    <img width="601" height="305" alt="image" src="https://github.com/user-attachments/assets/4f93b309-3d89-4bd4-b957-124277177c41" />
1. (_Anyone_) Go to _Governance → Preimages_ and you should see a row in the preimages section that has an empty middle section, which is the indicator that a preimage has been requested. **Note:** The length will show as 0, until the preimage is uploaded.
![Screenshot 2023-03-17 at 4 34 00 PM](https://user-images.githubusercontent.com/502640/226069794-4767ec80-94f9-4de9-b1b6-355c1a19feee.png)
    1. Click "Add preimage" on this page. 
    1. follow the steps for adding the preimage, and this time SUBMIT THE TRANSACTION.
    1. Copy the hash for system.authorizeUpgrade preimage that was uploaded by clicking the copy icon next to the hash in the row for the image you uploaded. 
    <img width="1219" height="278" alt="image" src="https://github.com/user-attachments/assets/629c396f-0243-49be-bd50-a30a7fbdc53c" />
1. (_Council_) Go to _Governance → Council → Motions_ and click **"propose external"** and paste the preimage hash. 
    * Once it’s in a block, it will appear in this Motions pane. 
    * For Mainnet, edit the description of this proposal to say that this is a motion to authorize an upgrade, include the new release version number, and a link back to the Release Notes, so it shows up on [Frequency Polkassembly Referenda](https://frequency.polkassembly.io/referenda)
1. (_Council_) Council members must now vote on the motion by clicking **"Vote"**. In the row for the external proposal/motion, the “threshold” column shows the number of members of the Council that must vote Aye for the proposal to pass.  
    * NOTE: if you have an even number of Council members, you will need 1 more Aye vote than the threshold shown because it has to be a “Majority” vote, which means >50% of voters voting Aye.
1. (_Anyone_) Once the threshold is reached, close the motion by clicking **Close** in the motion row.
    *  If successful, the motion becomes an external proposal.  Look at the “__recent events__” in _Network → Explorer_ to check that the motion was executed successfully.
1. The Technical Committee may now Fast Track this external proposal. View the external proposal in the _Governance → Democracy_ pane.
1. (_TC_) Click **"Fast Track"** next to the proposal, and leave the option toggled on to include your “Aye” vote - assuming you support the Fast Track of course (which is the default).  Change the delay and voting period if you need to. Note: voting period can not be set to 0. 
    * If successful, this proposal will appear in _Governance → Technical Committee → Proposals_.  Double-check that the proposal is for `system.authorizeUpgrade`. You can view “__recent events__” in _Network → Explorer_ as before. If the proposal has failed, you should see:
    ```
    technicalCommittee.Executed
    A motion was executed; result will be Ok if it returned without error. 
    proposalHash: H256
    result: Result<Null, SpRuntimeDispatchError>
    Ok
    ```
1. (_TC_) Other Technical Committee members should vote on the Fast Track proposal.  If you did not include your Aye vote in the previous Fast Track call, you will also need to vote now.
1. (_Anyone_) Once the specified threshold is reached (again, this is shown in the threshold column) close the Fast Track proposal.
    * If the proposal was approved, it becomes a referendum and people may vote on it. 
1. (_Anyone_) Vote on the referendum throughout the Launch Period by going to _Governance → Democracy_ and clicking the **"Vote"** button to submit a `democracy.vote` extrinsic, specifying how many tokens you wish to vote with and your conviction level before submitting.  Once the launch period ends, assuming it passes, the scheduler schedules the enactment for a particular block. 
    * You can view it in the “__recent events__”, looking for `scheduler.Scheduled`. You should see something like:
    ```
    scheduler.Scheduled
    Scheduled some task. 
    when: u32
      243  ← block number when the authorizeUpgrade will be executed.
    index: u32
      0 

    democracy.Passed
    A proposal has been approved by referendum. 
    refIndex: u32
      5  ← the index of the proposal.
    ```
1. Make a note of the block that was scheduled and keep an eye out for that block by:  
    * Checking recent events in _Network → Explorer_ for `democracy.executed`. 
    * Expanding this event to make sure it executes properly before proceeding with the "Enact authorized upgrade" process, otherwise you will be wasting tokens by storing a new Wasm on chain that cannot be used.  Here is a screenshot of a successfully executed authorizeUpgrade:
![Screenshot 2023-01-06 at 10 17 11 AM](https://user-images.githubusercontent.com/502640/211074029-4ba6d162-650b-4c24-9cb5-f1e43b0d85e7.png)

## Enact authorized upgrade
(_Anyone_) Any account with enough token can call `system.enactAuthorizedUpgrade`.

**NOTE** The account must have around **200 FRQCY** balance to cover the cost of storing the image, however, it will be refunded afterward because the preimage was requested.

- [Frequency Testnet on Paseo Extrinsics pane](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2F0.rpc.testnet.amplica.io#/extrinsics)
- [Frequency Mainnet Extrinsics pane](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2F1.rpc.frequency.xyz#/extrinsics)

1. Once the authorizeUpgrade execution has completed, you will go to _Developer → Extrinsics_ and call **system.applyAuthorizedUpgrade**. There is no need to go through the referendum process.
1. Click the "**file upload**" toggle and then click the field to navigate to the same Wasm you uploaded as before when submitting `system.authorizeUpgrade`.
1. Click **"Submit Transaction"** button to open the transaction window
    * Before clicking **"Sign and submit"** in the transaction window, ensure the account you're signing with has enough tokens to cover the transaction. This will be larger than usual because you must pay for storing the Wasm file.
    * If this call was successful, you should see events in _Network → Explorer_, "**parachainSystem.ValidationFunctionStored**", followed by "**parachainSystem.ValidationFunctionApplied**". This event could be separated from the first one by anywhere from a few minutes to an hour.
    * Go to the [Polkadot Parachains page](https://polkadot.js.org/apps/?rpc=wss%3A%2F%2Fdot-rpc.stakeworld.io#/parachains), to see "Upgrading" before the upgrade is completed. It may take close to an hour.
    * ![Upgrade in progress Screenshot](https://github.com/user-attachments/assets/c89da853-9aba-40ee-94de-67b57ad5f5c9)
    * You can further validate that the runtime upgrade has succeeded by checking chain state:  _Developer → ChainState → Storage_, then call `system.lastRuntimeUpgrade` and verify that the spec version has changed to the new one you expected.
1. Update the release notes to record the block number within which it was successfully upgraded.
    * ![Release Notes Screenshot](https://user-images.githubusercontent.com/1252199/212344344-62314812-1966-4edf-abb7-16bfbc81d63d.png)
1. Post that the release has been deployed to the specific network in Discord in `#tech-chat`.

## Update the metadata
There is a GitHub action that automates creation of a PR to [frequency metadata portal](https://github.com/frequency-chain/metadata-portal) that reflects the new changes to the metadata.  Review the for correctness (e.g. the new spec_version) and approve if all looks good.

## Communicate the upgrade
Read through the release notes again and ensure they are clear and cleaned up.  Spread the word via:

* Frequency Community call
* Discord
* Slack channels

## NOTES
* Only Root Origin can call cancel_referendum.

### Troubleshooting guide:
* **After closing, Fast Track execution fails with BadOrigin**:
  * If the Voting period was zero.
  * If the Voting period and/or Delay were set too low (but not zero) based on democracy pallet/collective pallet configuration.
  * If there were insufficient Aye votes when the voting period ended.
  * If the Technical Committee member count is an even number and exactly half voted Aye.  (It needs to be Threshold + 1 in this case as over 505 is required.)
  * If fast track as a motion was not submitted via the correct committee - e.g. submitting a “fast trackable” external proposal via the Council.
* **If execution of the Fast Track fails with ProposalMissing** - check if it had already moved into referendum - seen in local testing, where launch periods are a few minutes.  In this case there's nothing to fix, just start voting.
* **If motion to authorize preimage fails with Bad Origin**
  * check if it is executed as the collective that made the motion, rather than as Root.  Any motion approved by a collective will be executed as that collective origin.

## Sudo Version
* For local and Frequency Testnets.

1. Download the Wasm for the chain.  It will be in the Assets section of the release. The file to use is:
   * Frequency Paseo Testnet: `frequency-paseo_runtime-<version>.compact.compressed.wasm`
   * Frequency Rococo Testnet: `frequency-rococo_runtime-<version>.compact.compressed.wasm`
1. Type `subwasm info <wasm name>.compact.compressed.wasm` to check the wasm.
   * Verify that "Core version" reflects the same as the subwasm you are doing the upgrade for.  For example, for Rococo the Core version looks like `frequency-testnet-5`.  For Mainnet it would be `frequency-5`
   * Make a note of the Blake2-256 hash. It should be the same as when you click "hash a file" for submitting the preimage.
1. Go to _Developer → Sudo_ and call **system.authorizeUpgrade**. Click "**hash a file**" button, and navigate in the Finder/Explorer window to select the new Wasm.  Check that:
    * The hash matches the hash from the release notes.
    * If this call was successful, you should see events in _Network → Explorer_, **"system.UpgradeAuthorized"**, followed by **"sudo.Sudid"**.
1. Once the authorizeUpgrade execution has completed, go to _Developer → Extrinsics_ and call **system.applyAuthorizedUpgrade**. There is no need to go through the referendum process.
1. Click the **"file upload"** toggle and then click the field to navigate to the same Wasm you uploaded as before when submitting `system.authorizeUpgrade`.
1. Click the **Submit Transaction** button to open the transaction window
    * Before clicking **"Sign and submit"** in the transaction window, ensure the account you're signing with has enough tokens to cover the transaction. This will be larger than usual because also pay for storing the Wasm file. 
    * If this call succeeded, you should see events in _Network → Explorer_, "**parachainSystem.ValidationFunctionStored**", followed by "**parachainSystem.ValidationFunctionApplied**".
    * On the Relay chain, you may be able to see "Upgrading" under_Network → Parachains_   before the upgrade is completed. 
     ![Upgrade in progress Screenshot](https://user-images.githubusercontent.com/1252199/216983254-9a546e75-d9f7-46ea-b76d-081cd11946e2.png)
    * To further validate that the runtime upgrade has succeeded, check chain state:  _Developer → ChainState → Storage_, then call `system.lastRuntimeUpgrade` and verify that the spec version has changed to the new one you expected.
1. Update the release notes to record the block number within which it was successfully upgraded.
   ![Screenshot 2023-01-13](https://user-images.githubusercontent.com/1252199/212344344-62314812-1966-4edf-abb7-16bfbc81d63d.png)
1. Post that the release has been deployed to the specific network in Discord in `#tech-chat`.
