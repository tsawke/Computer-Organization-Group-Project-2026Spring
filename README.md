# Computer Organization, Spring 2026

[The tooling patch](debug-tools.patch) adds a live serial trace to the Difftest command-line client and enables typical debug information in eight Vivado simulation snapshots. The patch requires the original course project.

## Check and apply

Start from a clean checkout of the matching project. From its root, run the following commands with the path to this patch. The patch uses zero lines of surrounding context, so check that the target files match before applying it.

~~~sh
git apply --check --unidiff-zero /path/to/debug-tools.patch
git apply --unidiff-zero /path/to/debug-tools.patch
~~~

## Inspect an interrupted test

Set `DIFFTEST_LIVE_TRACE_PATH` to a new file before starting a board test. The client writes each serial event as it arrives and replaces any existing file at that path on the first event. Completed runs also keep the usual timestamped trace. The simulation script passes `-debug typical` to Vivado's elaboration tool so you can inspect signals in the simulator.
