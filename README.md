# HAMK Line Robot — Block Programming

Pilot course for school students using the existing HAMK ESP32 line robot and
the Ondroid Blockly editor. Blockly generates MicroPython for the frozen
`lineRobot` firmware module; the existing worker executes it unchanged.

## Publishing

1. Publish this directory as its own Git repository.
2. Verify the raw GitHub lesson URLs in `lessons.json`.
3. Create the Ondroid course with `info.json` and `lessons.json` raw URLs and
   send `"valid": false` to `/add-course`. The response includes the generated
   `course_id` needed for device binding.
4. Keep it inactive and configure:

   - `programming_language`: `python`
   - `editor_mode`: `blocks_with_code`
   - `block_profile`: `hamk-line-beginner-v1`
   - `compilation_required_bo`: `false`
   - `namespace` / `temporal_namespace`: `default`

5. Add the generated course ID to device 13 only after the multi-course backend
   has been deployed and tested.

The course delivery sequence is documented in
[`docs/DEVELOPMENT_PLAN.md`](docs/DEVELOPMENT_PLAN.md). The workspace-level
cross-repository plan is kept in `DEVELOPMENT_PLAN.md` at the workspace root.

## Course design

- Commands use centimetres and degrees.
- Block values enforce conservative frontend limits.
- Lessons introduce only the blocks required by the current concept.
- Generated Python is visible but read-only in the pilot.
- Checker names use the `hamk_blocks_` prefix to avoid collisions with the
  existing course verification modules.

## Validation

The `verifications/` directory contains additive checker source. It must be
merged into the existing immutable verification artifact; it must not replace
the worker's complete `auto_tests` package.
