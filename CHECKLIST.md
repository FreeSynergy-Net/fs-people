# Open work – fs-people

These are the open items for this repo, moved here from the central checklist on 10.12.2026.

- [ ] 25.11. Render regression in fs-people-app test `the_program_draws_through_picture_and_through_the_live_build_alike`: cause is Blinc 3.2 (commit 286236c6): the FIRST draw per app instance differs from the second (~13 px antialiasing, placeholder text). A warm-up draw in draw_to_png does not help (the difference belongs to the app instance, not to the process). Decision: the fs-people test discards the first `app.picture` (call twice, compare the second), with a comment naming the condition for removal; find the cause in Blinc (first draw of an instance: placeholder text / input field state) and write a Blinc upstream issue draft (the user sends it; AI participation is stated openly) - still to write
- [ ] 07.12. Cargo.lock pins fs-blinc 3.2 instead of 3.4; take it through the components release instead of an own Blinc pin
- [ ] 08.12. release 0.0.15 prepared: unreviewed/people-release-r2 9e10924 (person floor 0.5.0, starter_min 0.0.17, manager recommended, "New person"). Waits: CI, review, starter 0.0.17 released and in the channel, person 0.5.0 in the channel, docs step, picture with the real module (create, select, change, delete). Pictures are a cargo-free look only, not a release proof. 09.12. K1-K3 of the Opus YES met (real module); open: docs step, land, tag
- [ ] 08.12. `people-cards` is only a VIEW of the same records, not a frontend: fold it into `people-manager` once views can be switched (view choice plus host view menu); not removed before
- [ ] 08.12. delete the leftover branch unreviewed/people-release 85a3d4e (wrong commit identity, replaced by -r2; the force push was refused)
- [ ] 08.12. (Opus review 9e10924) CHANGELOG 0.0.15 "An AI account is marked in the list where the module marks it": add that module person 0.5.0 marks none yet (accounts unknown to it; PLATZHALTER.md says so) - honest text, not blocking
- [ ] 09.12. 0.0.15: the docs step of the release flow was not run
