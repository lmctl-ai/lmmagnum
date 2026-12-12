# Example execution

Commit `e54fbc5` moved the examples to `run_lmcode` and removed the earlier `savedsl`, `dsl_cli`, and bytecode paths from examples and docs. Follow the [primitives example](../examples/primitives.lms) when editing or adding examples.

Assign the `_lmcode_` block to a variable, pass it to `run_lmcode`, and check the returned result. The primitives example names `lmmagnum` as its CLI, declares the GitHub release source, and reports host output on failure before asserting success.
