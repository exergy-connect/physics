# Repository workflow

## Consolidating physics data

Use the **April 7 xFrame consolidator** at xFrame revision `2bb4de3`. The newer published bundles use a different CLI and reject this repository's `parent_array` model metadata. Do not substitute the current `.cursor/skills/xframe-consolidate` bundle unless it is confirmed to support this repository's model format.

Run the pinned bundle directly against the repository's source data and model:

```bash
bundle="$(mktemp /tmp/physics-xframe-consolidate.XXXXXX.js)"
cleanup() {
  python3 -c 'from pathlib import Path; import sys; Path(sys.argv[1]).unlink(missing_ok=True)' "$bundle"
}
trap cleanup EXIT
git -C /opt/Projects/xFrame show 2bb4de3:skills/xframe-consolidate/scripts/consolidate.min.js > "$bundle"
node "$bundle" data --model-dir data/model \
  --note "Describe the data or model changes" \
  --author "${USER:-unknown}" --js
```

The positional `data` directory and `--model-dir` option are part of this older bundle's CLI. The consolidator handles nested theory records and feedback data itself; do not stage, flatten, or omit input records before running it. If the xFrame checkout is elsewhere, replace `/opt/Projects/xFrame` with its path. Keep the note specific to the actual changes.

After the run, check `data/output/consolidation_log.txt` for a successful exit and zero validation errors. Confirm the expected new entities in `data/output/consolidated_data.json`, the model changes in `data/output/consolidated.schema.json`, and the matching JavaScript artifacts when the browser uses them. Keep the source model and data files as the inputs; do not edit generated outputs by hand.
