# 5. Fix log: problems I diagnosed and solved

Short entries: the symptom, the cause, the fix and the lesson. Newest first.

| Date | Symptom | Cause | Fix | Lesson |
| --- | --- | --- | --- | --- |
| Dec 2026 | A public model contained a store-format name traced to a former employer | Labels carried over from field experience | Pre-publish scan; renamed to a generic label | Scan every file for names, keys and private data before it goes public |
| Dec 2026 | A corrected park location jumped to the wrong continent after import | A database trigger re-decoded coordinates from the map link on every insert | Set corrected coordinates in a separate update after the insert | Verify after every write; know what your triggers do |
| Dec 2026 | Of two duplicate rows for one beach, the one kept was about 8 km off | The duplicate was chosen by name, not by pin | Compared both pins; kept the right one | Before deleting a duplicate, compare the data, not the names |
| Nov 2026 | About 15 places plotted in the wrong state | Map links pointed to a same-name place elsewhere | Audit query: flag any place more than 90 km from its district's median | Simple geometry catches what eyeballing misses |
| Nov 2026 | A popular charge controller would have broken the measurements | It switched the negative side (common-positive) | Caught in the manual before buying; required a common-negative model | Read the datasheet, not the listing |
| Nov 2026 | The first solar design failed on 116 nights a year (in simulation) | The battery held one night's energy, with no reserve | 3 W lamp and a sleeping logger: 0 nights | Simulate before you buy |
| Sep 2026 | A renamed serverless function kept answering on its old address | The platform fixes a function's internal name at creation | Deleted and redeployed it fresh | Some names can't be changed in place: redeploy |
