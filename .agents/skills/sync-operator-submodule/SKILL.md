---
name: sync-operator-submodule
description: >
  Update the operator submodule to the latest upstream commit, refresh the
  drift-cache copy of its Containerfile, apply the resulting diff to the
  root-level Containerfile, and align downstream build tool pins and test
  dependencies with upstream. Use whenever the upstream operator repo has new
  commits that should be pulled into this repo.
---

# Sync operator submodule

## Steps

1. **Update the submodule** to the latest commit on its tracked branch:

   ```
   git submodule update --init operator
   git -C operator fetch origin main
   git -C operator checkout <new-sha>   # or: git -C operator pull origin main
   ```

2. **Identify what changed** between the old and new submodule commits:

   ```
   git -C operator diff <old-sha>..<new-sha> -- Containerfile
   ```

3. **Copy the updated Containerfile into drift-cache/**:

   ```
   cp operator/Containerfile drift-cache/Containerfile
   ```

4. **Apply the same diff to the root-level `Containerfile`.** It mirrors the submodule
   one (`operator/Containerfile`) but with `operator/` path prefixes on `COPY`
   instructions, downstream base images, per-component `LABEL` blocks on each
   distribution stage, no `--mount=type=cache` clauses, and a pinned
   `REFERENCE_VALUES_COMMIT` in the `compute-pcrs-data` stage instead of the upstream
   `cargo metadata` lookup. Translate the diff hunks accordingly.

5. **Align the tool install paths in `Containerfile` and `Containerfile.bundle`
   with the checked-out upstream versions.** Check these on every sync, even if
   `operator/Containerfile` has no changes. The upstream Makefile derives
   `CONTROLLER_TOOLS_VERSION` from the
   `sigs.k8s.io/controller-tools` Go module and `KOPIUM_VERSION` from the resolved
   Cargo dependency of `trusted-cluster-operator-lib`. From the repository root,
   inspect those versions with these commands.

   ```sh
   rg '^[[:space:]]*sigs\.k8s\.io/controller-tools[[:space:]]' operator/go.mod
   rg -A 1 '^name = "kopium"$' operator/Cargo.lock
   ```

   If the lockfile lists multiple `kopium` versions, use the `kopium` entry in
   the output of `cargo tree --locked --manifest-path operator/Cargo.toml -p
   trusted-cluster-operator-lib --depth 1`.

   For `controller-gen`, keep copying `/bin/controller-gen` from the existing
   Konflux `operator-sdk` image. If the upstream version changes, update the
   `COPY` destination and its comment in `Containerfile`
   (`/build/bin/controller-gen-v<version>`) and the `cp` destination in
   `Containerfile.bundle` (`operator/bin/controller-gen-v<version>`). The
   Konflux binary may be a different version. Skip checking its version.

   If the `kopium` version differs, check out the matching release in
   `tools/kopium`, record the new submodule commit, and update the existing
   offline build's destination to `/build/bin/kopium-<version>`.

6. **Sync shared Go modules and Rust crates in `tests/`.** Use the versions
   from the checked-out `operator` submodule.

   - In `tests/go.mod`, match the `go` directive and the versions of modules
     shared with `operator/go.mod`, including indirect requirements. Run
     `go mod tidy` from `tests/` to refresh `go.sum`.
   - In `tests/Cargo.toml` and `tests/lib/Cargo.toml`, align the Rust version
     requirement and shared crate requirements with the upstream workspace
     and member manifests. Refresh `tests/Cargo.lock` with Cargo. For shared
     crates, use the versions resolved for the corresponding upstream
     dependencies in `operator/Cargo.lock`. Use targeted
     `cargo update -p <crate> --precise <version>` from `tests/` where needed.

7. **Verify** that `drift-cache/Containerfile` matches `operator/Containerfile` exactly
   and that the root-level `Containerfile` contains all the same logic changes (adapted
   for its path layout and downstream modifications). Verify that the versioned
   filenames in both Containerfiles match what the upstream Makefile expects,
   that the `kopium` source matches the resolved version, and that the test
   dependency versions still match upstream after refreshing `go.sum` and
   `Cargo.lock`.
