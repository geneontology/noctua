---
name: Maintenance outage issue
about: Create a new outage issue
title: 'Maintenance outage: 20YY-MM-DD'
labels: ''
assignees: vanaukenk, kltm, pgaudet

---

- [ ] 1. Send reminder email to go-consortium mailing list [no justfile step; a person]
- [ ] 2. Run noctua-models-migration pipeline for (@vanaukenk) (automated to day before) to get report <br /> https://skyhook.berkeleybop.org/noctua-models-migrations/reports/ [justfile: `report`, the day before]
- [ ] 3. Prep ticket for next outage [justfile: `next-ticket`]
- [ ] 4. Declare today's items (`just declare`): pinned NEO build / model fix migrations / go-cam-drop-box models; an item is declared `none` only on kltm's word [justfile: 0a]
- [ ] 5. Confirm run of NEO build (needs to be done early); if the inputs changed (e.g. a GPI format change), check what is in the build, not just that it ran [justfile: 0]
- [ ] 6. Ensure copy of NEO for backup exists; stash if NEO build good (skyhook)<br />`just skyhook-stash` — or `just neo-pin <date>` to serve an earlier stash instead (expires at the next Jenkins build; note on next ticket) [justfile: 0b, or 0c with a pin]
- [ ] 7. Refresh minerva code with latest from minerva `master` [justfile: 5, 6]
- [ ] 8. Add go-cam-drop-box models (always, unless kltm says otherwise): merge the passing submissions, `port-preflight`, then `port-models` before the journal build; removal PR + `PROMOTIONS.md` entry afterwards [justfile: 6b; `port-stage` the day before]
- [ ] 9. Run `replaced_by` term update on blazegraph SOP (@vanaukenk) [justfile: 8]
- [ ] 10. Run model fix migrations using [SOP](https://github.com/geneontology/noctua-models-migrations/blob/main/README.md)—PRs merged to `main` beforehand; snapshot the journal, dump blazegraph and git commit before and after each SPARQL update (so that diffs can be independently checked) [justfile: 8b, 9]
  - [ ] (migration PRs)
- [ ] 11. Update NEO (before minerva comes back up) [justfile: 12b]
- [ ] 12. Cycle minerva to get latest ontology [justfile: 13]
- [ ] 13. restart barista (and noctua) [justfile: 14, 15]
- [ ] 14. Write up the outage: `events/noctua-outages/<date>.md` in operations [no justfile step; the committed run record]
- [ ] 15. Check git push (next day) [justfile: 18]

Each line is numbered; the brackets give the step of `just outage-order` (operations repo, `noctua-outage/justfile`) that covers it. Justfile steps with no line here: 1–4 (save, stop, flush, save), 7 (journal build), 10–12 (ship, preflight, swap), 17 (verify).

The following issues/PRs will be addressed in this outage:

- [ ]
