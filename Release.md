💡 Please make sure to get to know the [Frequency Git Workflow Process](Frequency-Git-Workflow) first.

## Create New Release

### 1. Release Checklist

- [ ] Review diffs with the previous release
- [ ] Ensure PRs with major changes have change/major label assigned to them
- [ ] Verify that `spec_version` has been updated (CI can do this soon)

### 2. Cut New Release

1. When code in `main` is ready to be released, a new release branch must be created if the changes contain a runtime upgrade. This release branch needs to have a version in its name tied to the [official Polkadot release](https://github.com/paritytech/polkadot/releases/tag/v0.9.30).
   ```sh
   git checkout main && git pull
   git checkout -b <release-branch-name> # e.g. `release-v0.9.29`
   ```
   
   Examples of the release branches:
   - `release-v0.9.29` - release branch that was upgraded to Polkadot `v0.9.29` runtime.
   - `release-v0.9.30` - release branch that was upgraded to Polkadot `v0.9.30` runtime.

   ❗ Pushing commits to a release branch will not automatically publish a new release. To trigger a release, a deployer needs to tag a given commit with the `vx.x.x*` release tag and push it to the remote (see step 4).
1. Update the `toml` versions to match the release.
   - Replace `X.X.X-X` with the correct version: `make version v=X.X.X-X`
1. Trigger running benchmarks in Jenkins to ensure we always have a final benchmark run and no local benchmarks slipped through. [See Benchmarking Wiki](https://github.com/LibertyDSNP/frequency/wiki/Benchmarking) for more info.
1. Create a `v*.*.*` release tag and push it to remote. The deployer is responsible for creating a proper versioned release tag, no duplicate tags are allowed. Pushing release tag to remote will trigger a new release workflow run in GitHub CI.
   ```sh
   # A) Brand new release tag
   export tag=v0.9.30; git tag -a $tag -m "New $tag release" && git push origin $tag
   
   # B) Use -f option if you need to override an existing tag locally and on remote
   export tag=v0.9.30; git tag -a $tag -m "New $tag release" -f && git push origin $tag -f
   ```
   
   To delete some stale tag locally and on remote you may find this command helpful:
   ```sh
   export tag=v0.0.0-4; git tag -d $tag; git push origin :$tag
   ```
   
   Examples of release tags:
   
   - `v0.9.29-rc1` - release candidate corresponding to Polkadot `v0.9.29` runtime
   - `v0.9.29` - full release corresponding to Polkadot `v0.9.29` runtime
   - `v0.9.29-1` - additional change 1 to the existing `v0.9.29` Frequency full release
   - `v0.9.29-2` - additional change 2 to the existing `v0.9.29` Frequency full release
   - `v0.9.30` - corresponds to Polkadot full release `v0.9.30`
1. Wait for the “Release” CI workflow run to finish. It will create a new GitHub release with all artifacts. The change log in release notes is automatically generated against the full release tagged with the `latest` tag. The `latest` tag is moved between full releases only, thus the changelog in a release candidate will always be generated against the latest full release.
1. Upon successful CI run completion, edit the GitHub release page, if needed.
1. Once the release assets have been published in GitHub release, the frequency CI should dispatch ["Auto Sign" workflow](https://github.com/LibertyDSNP/metadata-portal/actions) in metadata portal repo.
1. Upon completion of ["Auto Sign" workflow run](https://github.com/LibertyDSNP/metadata-portal/actions), check [metadata-portal](https://github.com/LibertyDSNP/metadata-portal/pulls) repo for a new PR with updated metadata QR image file(s). This PR should contain one or more QR code images with a `.apng|.png` extension. Merge this PR and it will deploy these updated QR image(s) to https://metadata.frequency.xyz website.

❗  When a release is triggered on a given release branch, all artifacts for all networks will be built and published. This gives the node owner a flexible choice to use any artifact from any published release version. The PR titles are sanitized to remove special chars as backticks, square brackets, etc. 

## Roll Out New Release

This section will cover what happens after release has been published, i.e. what's needed to get the new updates to all network nodes. This process is currently TBD. 

## Rollback Release

**1. [GitHub Release Page](https://github.com/LibertyDSNP/frequency/releases)**:
- [ ] Delete release from [GitHub Releases page](https://github.com/LibertyDSNP/frequency/releases)
- [ ] Mark the previous GitHub release as `latest`

**2. [Frequency DockerHub Repositories](https://hub.docker.com/repositories/frequencychain)**:
- [ ] Delete release and `latest` tags from [DockerHub](https://hub.docker.com/repositories/frequencychain)
- [ ] Tag previous release images with `latest` tag in DockerHub. Assuming we want to tag `v0.9.29` release as latest:
   ```sh
   docker login -u frequencychain
   ---
   Password: <password>
   ```
   ```sh
   export tag=v0.9.29;
   export docker_repo=frequencychain/instant-seal-node && \
	docker pull $docker_repo:$tag && \
	docker tag $docker_repo:$tag $docker_repo:latest && \
	docker push $docker_repo:latest;
   export docker_repo=frequencychain/collator-node-local && \
	docker pull $docker_repo:$tag && \
	docker tag $docker_repo:$tag $docker_repo:latest && \
	docker push $docker_repo:latest;
   export docker_repo=frequencychain/parachain-node-rococo && \
	docker pull $docker_repo:$tag && \
	docker tag $docker_repo:$tag $docker_repo:latest && \
	docker push $docker_repo:latest;
   export docker_repo=frequencychain/parachain-node-mainnet && \
	docker pull $docker_repo:$tag && \
	docker tag $docker_repo:$tag $docker_repo:latest && \
	docker push $docker_repo:latest;
   ```

**3. NPM**:

❗ Unfortunately a version published on NPM cannot be completely rolled back.
- [ ] Deprecate the old version (Requires write permission to `@frequency-chain/api-augment` and `npm login`)

    ```sh
    npm deprecate @frequency-chain/api-augment@0.9.29-2 "Rolling back to 0.9.29-1"
    ```


## Hot Fixes

Hot fixes are used to quickly patch production releases. These fixes can be made directly to a release branch via a PR. The developer is responsible for porting hot fixes back to `main` and whatever other release branch those changes may be applicable to.
