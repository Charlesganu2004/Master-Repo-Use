# Security trail

<!-- NO-COMPRESS:BEGIN -->
An audit record that can be summarised is not an audit record. This file carries
the no-compress markers so the guard refuses any pass over it: the rows are the
evidence, and a shortened row is a changed fact.
<!-- NO-COMPRESS:END -->

Append-only. Every automated scan and every action taken on its findings lands
here, whether or not it changed anything. Written by `scripts/security_trail.py`
from the workflow that did the work.

Read this rather than the issue comments when you want to know what actually
happened: issues get closed and comments get edited, and this is in git history.

Three rules the automation follows, and this file is how you check it kept them:

1. A bot may scan, report, comment and open a pull request. It may not merge, and
   it may not delete a catalog entry.
2. Every scan writes a row here, including the ones that found nothing. A quiet
   period should be visible as quiet rows, not as an absence of rows.
3. Removals require an owner approval phrase, and the row records which one.

| UTC | Run | Action | Scope | Outcome | Authorised by | Budget |
|---|---|---|---|---|---|---|
| 2026-09-01 13:08 | local | metadata-audit | 304 catalogued repositories | healthy 298, stale 2, review 3, remove 1 (removals held, see issue 16) | scheduled weekly run, no approval required for a read-onl... | 292 of 3000 min |
| 2026-09-01 13:08 | local | fixture-exemption-fix | gitleaks severity mapping in catalog_guardian_legacy and catalog_se... | 56 fixture CRITICALs recategorised to HIGH; no repository removed | owner instruction, this session | 292 of 3000 min |
| 2026-09-01 13:15 | local | verdict-substantiation-fix | both REMOVE paths in catalog_guardian_legacy | a verdict with no quotable finding now becomes REVIEW, not REMOVE; llama.cpp case repro... | owner instruction, this session | 292 of 3000 min |
| 2026-09-01 13:40 | local | branch-deletion | feature/cpp-lane-and-designs (0 unique files); feature/graphite-ful... | both deleted on owner instruction; constellation recoverable from d1b5ff7b46cd784b44b92... | owner said go, this session | 292 of 3000 min |
| 2026-09-01 13:43 | local | branch-deletion | feature/cpp-lane-and-designs; feature/graphite-full-map | deleted on owner instruction; cpp-lane had 0 unique files, graphite held the last copy ... | owner instruction: go | 292 of 3000 min |
| 2026-09-07 14:20 | [34128162448](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/34128162448) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status cancelled | scheduled rotation; read-only, so no owner phrase required | 0 of 3000 minutes |
| 2026-09-17 01:36 | [35168113235](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/35168113235) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status cancelled; findings are in the linked run | manual dispatch; read-only, so no owner phrase required | 369 of 3000 minutes |
| 2026-09-17 23:00 | [35282052633](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/35282052633) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | manual dispatch; read-only, so no owner phrase required | 434 of 3000 minutes |
| 2026-09-21 14:55 | [35611717053](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/35611717053) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 470 of 3000 minutes |
| 2026-09-28 16:19 | [36445328675](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/36445328675) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 534 of 3000 minutes |
| 2026-10-05 16:31 | [37339147985](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/37339147985) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 22 of 3000 minutes |
| 2026-10-12 17:12 | [38280274203](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/38280274203) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 69 of 3000 minutes |
| 2026-10-19 15:23 | [39272169707](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/39272169707) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 132 of 3000 minutes |
| 2026-10-26 14:56 | [40339542336](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/40339542336) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 171 of 3000 minutes |
| 2026-11-02 17:38 | [41489466563](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/41489466563) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 26 of 3000 minutes |
| 2026-11-16 17:34 | [43915781021](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/43915781021) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 127 of 3000 minutes |
| 2026-11-23 19:59 | [45248233329](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/45248233329) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 176 of 3000 minutes |
| 2026-11-30 20:52 | [46505664496](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/46505664496) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 216 of 3000 minutes |
| 2026-12-07 21:27 | [47916717377](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/47916717377) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 43 of 3000 minutes |
| 2026-12-15 04:29 | [49458599045](https://github.com/Charlesganu2004/Master-Repo-Use/actions/runs/49458599045) | deep-scan-rotation | rotating slice of the catalog, read-only | scan job finished with status success; findings are in the linked run | scheduled rotation; read-only, so no owner phrase required | 91 of 3000 minutes |
