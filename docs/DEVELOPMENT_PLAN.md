# Course development and rollout

## Pilot scope

The first pilot contains three lessons: a 20 cm movement, an L-shaped route and
a square built with a counted loop. The browser generates MicroPython and the
existing HAMK worker executes it on device 13.

## Work remaining before publishing

1. Publish this directory as a dedicated repository and verify its raw lesson
   URLs.
2. Review lesson language with a teacher and add Finnish translations.
3. Calibrate the checker target points and tolerances against the HAMK camera.
4. Merge the additive `hamk_blocks_*` checkers into a candidate verification
   artifact; never replace the existing `auto_tests` package with this folder.
5. Deploy the backward-compatible backend and database migration.
6. Create the new course through `/add-course` with `"valid": false` and note
   the returned `course_id`.
7. Add that ID to device 13 `course_ids` and to the fleet inventory binding,
   while preserving legacy `course_id: 9`.
8. Confirm Redis contains device 13 in both course indexes and only one shared
   `device:13` status/lock.
9. Smoke-test the existing course, then the pilot course, then simultaneous
   submissions from both courses.
10. Activate the pilot only after all three tests pass.

## Content roadmap

- Phase A: sequences, centimetres and 90-degree turns.
- Phase B: counted loops and geometric paths.
- Phase C: speed and arbitrary angles.
- Phase D: Octoliner readings and conditions.
- Phase E: bounded line following and a final mission.

Sensor blocks are intentionally excluded from the first implementation until
line-loss semantics and firmware-level continuous-motion limits are agreed.

## Rollback

- Mark the pilot course inactive.
- Remove only the pilot ID from `course_ids` and its Redis set.
- Preserve `course_id: 9`, the worker task queue and the MQTT identity.
- Restore the previous immutable verification artifact.
- No firmware rollback is required for the initial pilot.
