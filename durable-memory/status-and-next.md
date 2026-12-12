# Status and next steps

The public checkout contains the example scripts, gallery assets, and a manually triggered CI workflow. The local primitives check reached the compiler and failed because no cached schema was available for `lmmagnum`.

- Set up the released host and its schema, then rerun the primitives check and render. Local rendering and the outcome of the hosted workflow are unknown.
- When changing public examples or gallery references, use the checks in the [public workflow](../.github/workflows/public-ci.yml) to verify the affected content.
- Maintain the chapter links in [the index](index.md) by hand. This checkout has no tracked `package.json` with memory scripts.
