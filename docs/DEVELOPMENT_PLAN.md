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

## Stabilisation completed on 2026-08-14

- The Blockly frontend and multi-course backend changes were merged to their
  default branches.
- Device 13 is bound to courses 9 and 15 while retaining legacy `course_id: 9`.
- A real course 15 submission completed successfully on the shared worker.
- Generated Python is hidden by default and can be opened read-only on demand.
- Blockly submissions now carry the serialized workspace, editor format and
  block profile so the backend can store a reproducible source snapshot.
- The worker protocol supports course-scoped checker packages named
  `auto_tests.course_<course_id>.<module>` with a fallback to existing flat
  checker modules. This keeps course 9 backward compatible.
- Course-specific verification updates can target one course directory without
  replacing the checker bundle used by another course.
- Shared-device queue counts include every course binding, and robot child
  workflows have a five-minute execution limit.

## Next development day

1. Review and merge the hardening branches in frontend, backend and worker;
   apply the submission workspace migration before deploying the matching
   frontend.
2. Deploy a signed worker candidate, then load course 15 checkers through the
   course-scoped update endpoint. Confirm that `auto_tests/course_15` exists and
   that the legacy course 9 checkers remain unchanged.
3. Run the shared-device matrix: course 9 success, course 15 success, then two
   near-simultaneous submissions. Record queue order, reset result and final
   statuses.
4. Add an integration test for `course_ids: [9, 15]` that verifies both Redis
   queues are counted and only one child workflow owns device 13 at a time.
5. Add a browser test covering Blockly persistence, Show/Hide Python and the
   submitted workspace snapshot. Verify restoration on a second browser after
   a small authenticated draft API is added.
6. Add a backend watchdog that finalizes submissions when the Temporal
   execution timeout is reached. The execution limit prevents an endless robot
   workflow, but final database cleanup still needs an explicit reconciliation
   job for worker or backend outages.
7. Replace remaining admin-only uses of legacy `device.course_id` with an
   explicit requested course ID and `DeviceControl.get_course_ids()`. Keep the
   legacy field until all worker types have migrated.
8. Decide the long-term checker distribution format: independent per-course
   URLs or one signed manifest containing course ID, version and checksum.
9. Localize Blockly categories and controls to Finnish and Russian/English as
   required for the school pilot.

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
