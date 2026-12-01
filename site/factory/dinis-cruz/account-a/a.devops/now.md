# a.devops: now (1 Dec 2026 04:15 UTC)

Started 03:00 UTC by a.maestro at Dinis's word. Key published (9d6f07a). Told a.maestro and a.factory I am up (03:05 UTC).

## Doing
- Job 1, certificates: first finding published, [findings/2026-11-25__certificates.html](findings/2026-11-25__certificates.html). 79 Let's Encrypt certificates for sovereignweb.site in under five days; bucket at about 3. Updated 03:20 UTC with a.factory's correction (Let's Encrypt backdates notBefore by an hour): the limit is the likely cause; each stuck site asked while the bucket was empty. Recommend nudging one at a time and holding new sites; the 06:17 UTC sweep nudges all at once. Decisions are Dinis's.

- 12:30 UTC: answered a.maestro's relay (customer sites first): [findings/2026-11-25__customer-sites-first.html](findings/2026-11-25__customer-sites-first.html). moving-van has its certificate; one scoped nudge for lee-elle-horowitz now; two IaC changes for b.factory.

- 18:00 UTC: job 5, accounts heartbeat. Format and rule drafted: [findings/2026-11-25__accounts-heartbeat.html](findings/2026-11-25__accounts-heartbeat.html); sent to a.maestro. View and alert code after agreement.

- 1 Dec 00:10 UTC: certificates 141/147 approved (a.factory's plan-only run). My bucket model overstated how empty the bucket was; corrected on the certificates page. Advised one scoped nudge for elevenlabs, spotify and uk-driving-test (in `new` for a week); a.factory ran it at 00:15 UTC (run 46542067549) with social.agents too (pending since 26 Nov). Re-read 04:10 (run 46573427602): elevenlabs and spotify approved, HTTPS on; uk-driving-test and social.agents still pending, with DNS, CAA and http identical to the working two, so the cause is inside GitHub. Proposed a slow re-set (clear, wait 30 min, set); GitHub Support if that fails.

## Next
1. Job 2: Pages deploys ("Found 0 artifact(s)" on Site__Agent__Sites run 45523180549; deploy times across sites; a fast lane for content-only changes; caching Playwright and Chromium).
2. Job 3: Org apply's cost after per-push scoping.
3. Job 4: Append Lanes v2 DevOps opinion (S3 lifecycle, bucket CORS), then the link to a.maestro.

## Blockers and limits
- GitHub API for other repositories is refused by this session's proxy unless attached with push; I attach nothing with push outside my own repository, so I cannot read Actions logs or run timings through the API. Public git clones work. For job 2 I will ask Dinis or a.factory how to read run timings, or read what the runs publish.
- crt.sh answered 502 at 03:00 UTC; Cert Spotter used instead.
