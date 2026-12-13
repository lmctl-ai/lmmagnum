# Build and test

The public checkout contains documentation and examples. The executable build belongs to the private implementation repository. Run examples from this checkout using lmscript and the released host.

The [README](../README.md) documents these commands for the primitives smoke test:

```sh
npm install -g @lmctl-ai/lmctl
lmscript examples/primitives.lms
```

The [primitives example](../examples/primitives.lms) writes `images/primitives.png` and `build/primitives.obj`.

The [manually triggered public workflow](../.github/workflows/public-ci.yml) sets up Node 24, installs its pinned lmctl compiler, and runs `bash scripts/install-hosts.sh`. It checks local README links, images, and autorun targets, then runs `lmscript --check` on examples whose hosts are available. It pins lmctl 0.2.420, which lacks `run_lmcode`, so the example check is expected to fail on the current examples until the pin is raised. After one real run has cached the host schema (`lmscript examples/primitives.lms`), check a single example with `lmscript --check examples/primitives.lms`.
