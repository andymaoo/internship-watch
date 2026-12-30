# Maintenance reviews

The daily Codex follow-up is active in the original task at 09:00 local time.
It should investigate stored incidents and apply tested reversible repairs under
the policy in `MAINTENANCE.md`. Azure monitoring is independent of that follow-up.

## Daily follow-up — 2026-09-23, 22:23–22:25 UTC observation

Read-only production review used the existing authenticated Azure Run Command
interface because normal SSH remained unavailable. The pending single-IP
allowlist change was not performed. Runtime is still `1d36c8261773`; prepared
repair `2430be8` has not been deployed. No filters, records, notification history,
source configuration, access rules or production code were changed.

- Worker was active with zero automatic restarts and about 527 MiB current
  service memory. Runs 1274–1276 completed in 334.276, 308.893 and 319.341 seconds,
  all degraded, with 211, 212 and 210 of 213 sources succeeding respectively.
  Fidelity had 760 consecutive failures with the already-reproduced
  posting/site alias defect. The prepared repair remains the appropriate next
  step after approved maintenance access, fresh verified off-host snapshots and
  actual-host staging. State Street had one missing/repeated identity failure
  after a successful collection at 22:14:48; this single observation does not
  establish a new code defect or authorize weakening identity validation.
- The worker outbox contained 190 delivered messages and zero pending, with a
  receipt at 22:22:17. The supervisor outbox contained 42 delivered and zero
  pending, with its latest receipt at 21:15:30. The weekly worker canary was
  acknowledged on September 21 at 00:02:29, on its first attempt. These are
  provider acknowledgements, not a new inbox-receipt test with the owner.
- The live Simplify source already uses `SimplifyJobs/Summer2027-Internships`,
  branch `dev`, path `.github/scripts/listings.json`. Its successful 22:22:40
  poll returned 4,513 source records with zero source failures. The daily metadata
  audit at 05:31:05 confirmed the canonical repository and feed commit
  `e4819a76003d9abeb8cb5782ae9fed09de669ab6`, dated 05:01:33 UTC. No duplicate source
  was added. This is public-repository coverage, not Simplify website coverage
  or a guarantee of five-minute upstream publication.
- Due validation candidates rose from 1,080 to 1,087 to 1,102 over the observed
  three cycles. The oldest candidate was about four days overdue, including
  lower-priority records; this must not be presented as the age of a newly
  qualifying job. The history contained 175 notification decisions with a
  296-second median and 48,508-second maximum from discovery. These historical
  values do not establish current worst-case latency or include upstream delays.
  A separate 22:25:05 query found 262 qualifying rechecks due, oldest at 20:31:10
  (about 114 minutes overdue), and zero newly included, unverified jobs without
  any prior link check. Production still uses one validation worker; the prepared
  two-worker capacity change is not live.
- The supervisor report was fresh at 22:15:40. Its active warnings were Fidelity,
  the known missing off-host backup connection, and a stale agent review.
  Local backup restore proof was current at 04:52:15 on September 23, including
  the 426,864,640-byte jobs database and `maintenance.sqlite3`; saved row counts
  included 3,184 jobs, 164 worker outbox rows and 213 source states. Automatic
  off-host restore evidence remained absent; no repeated credential request was
  issued.
- GitHub's latest Tests workflow on `2430be8`, run `35645525695` from September 21
  at 19:33:12 UTC, completed successfully. The two Actions major-upgrade proposals
  remain open and unmerged. No code changed, so the existing full regression
  result was not needlessly repeated.

After these checks, the actual daily review marker was recorded at 22:26:14 UTC
as the `internship-watch` service account. The saved reason explicitly retains
the undeployed repair, access requirement, backlog and off-host setup limitations.
The next regular supervisor execution can evaluate that refreshed marker; this
review did not force or claim a delivered recovery alert.

The weekly cursor remains the 24 coverage gaps and permitted official routes,
season continuity beyond the configured feed, and the two dependency proposals.
This was a daily production review, not a fresh audit of every employer. The
deferred deployment and off-host backup connection remain separate outstanding
items; none of these read-only observations proves the pending repair is live.

## Incident repair preparation — 2026-09-21 UTC

The owner requested repair of the reproduced Fidelity and State Street failures
and validation issues. See `REPAIR_2026-09-21.md` for the precise changes, live
source/link evidence and 335 passing local application regressions plus seven
backup tests. Oracle passed unchanged. Repairs also address repeated structural
validation retries, bounded validation concurrency and queue-alert flapping.
The user's citizenship, sponsorship, geography and role filters are preserved.

At preparation time SSH was again blocked by a changed client IP. The existing
Azure browser session provided read-only production inspection; the single-IP
allowlist replacement was requested and remains pending confirmation. No server
access rule or production release was changed. Deployment, fresh verified
off-host snapshots and consecutive actual-host acceptance runs remain required.
The previous weekly coverage/dependency review cursor below remains unchanged.

## Daily follow-up — 2026-09-20, 19:36 UTC observation

Runtime remains `1d36c8261773`; no reproducible application defect was found and
no runtime code, filters, source restrictions, job statuses or delivery records
were changed.

- Normal SSH failed twice before authentication. Azure showed the same public
  VM address and a running VM. Its `default-allow-ssh` rule still permits TCP 22
  from one `/32` address; the current client address no longer matches it.
  Fresh scraper and supervisor heartbeats were visible in the signed-in
  Healthchecks account. Read-only health queries therefore used the existing
  authenticated Azure Run Command interface. Initial diagnostics left the
  firewall unchanged.
- Grouped a new `management:ssh-client-ip` maintenance ticket separately from
  worker incidents. The user approved replacing the single-IP entry with the
  current client IP. The existing rule was updated, retaining one `/32`, TCP 22,
  priority 800 and key authentication. Existing-key SSH with strict host-key
  verification succeeded at 19:45:44 UTC. The access ticket was resolved at
  19:46:33 UTC; no new credential or broader network range was introduced.
  Future client-IP changes may require a separately approved replacement. The
  Azure management fallback remains available while its account session is valid.
- Since run 247, the observed window contained 161 successful, eight degraded,
  two interrupted and one running cycle. Latest completed runs 416 and 417
  passed all 213 sources in 301.967 and 307.430 seconds. No source was currently
  failing, and the worker outbox held ten delivered messages and zero pending.
  The weekly canary receipt remained intact; no additional test was sent.
- Recovered source issues included changing pagination totals at AMD (twice)
  and Nvidia, one unverifiable Barclays robots-policy response, one S&P Global
  response missing title/path, and earlier Wellington/Unity failures. Later
  normal scheduled collections succeeded. These observations do not reproduce
  a code defect; strict completeness/access checks remain enabled.
- The due-validation count rose from 277 at run 246 to 687 at run 417, with
  696 at run 416. It is a real accumulated recheck queue, not proof of a new-job
  notification delay. The separate due-row inspection was largely ambiguous
  or excluded records. The oldest due included record was scheduled for
  18:38:55 UTC, within the configured two-hour alert window when inspected.
  Continue tracking lower-priority queue age and qualifying lag; this review
  does not establish long-term capacity or claim all checks are resolved.
- Runs 263 and 264 were interrupted around 06:37 UTC. The journal records
  explicit systemd stop/start events; the same host boot continued, automatic
  crash restart count was zero, and no kernel OOM events were found. The stop
  initiator was not determined. Collection recovered and remained current.
  Observed service memory was about 502 MiB, peak 627 MiB; compare subsequent
  observations before diagnosing a leak or proposing a larger paid host.
- The local backup still had verified restores of both databases at 05:09:58
  UTC, within its 36-hour freshness threshold. Off-host credentials remain the
  known outstanding setup item. The deployed-code and latest committed-docs CI
  passed; the later pip dependency scan also succeeded. The two Actions major
  upgrade proposals remain unmerged pending their separate review.

The initial review marker and management-access ticket were saved on Azure at
19:42:22 UTC. After the approved access repair, the review marker and supervisor
were refreshed at 19:46:33 UTC with no failed or duplicate deliveries. Runs 418
and 419 completed at 19:40:18 and 19:45:28 UTC, both with 213/213 sources passing
and no pending notifications. Runtime stayed `1d36c8261773` throughout; there
was no worker restart or application deployment for this network-rule repair.

This daily review did not perform a new careers-site/season audit or rerun a
full regression suite: there was no code change. The next weekly
cursor remains the 24 coverage gaps, official permitted routes, Simplify season
continuity and the two Actions upgrade proposals. On the next daily review,
check management connectivity, lower-priority recheck age, memory trend
and any recurrence of the recovered source errors.

## Initial deployment review — 2026-09-20, 04:45–05:13 UTC

Reviewed during deployment:

- All 213 enabled sources through actual Azure collection and the new normalized
  contracts. First pass: 212 successes and one Group One robots-policy/access
  failure; its unchanged permitted retry returned six records and passed.
- 326 application regressions and seven backup tests locally and on Azure.
- Failure persistence, restart retry and duplicate suppression with real Discord
  failure/recovery receipts; a weekly canary traversed the production outbox.
- A separate maintenance Healthchecks check: missing heartbeat caused DOWN and
  an email send; successful pings restored UP. Normal schedule is 15 minutes with
  20 minutes of grace. The user confirmed receiving both the Discord messages
  and the Healthchecks email for this test.
- Simplify's canonical public repository, configured `dev` branch and listings
  path through the daily metadata audit. At 04:52 UTC its latest feed-path commit
  was `37b15024d22f281110e57a85fde9541c67222263`, dated 04:31:34 UTC. This does not
  establish when the jobs first appeared on Simplify's full website.
- Existing source configuration, eligibility filters, private reporting and
  notification records remain preserved. See `MAINTENANCE_ACCEPTANCE.md` for
  completed scheduled-run evidence and deployed revision.
- Final runtime `1d36c8261773` passed runs 245 and 246, each with 213/213 sources.
  All 2,967 prior job identities/first-seen/baseline values and ten notification
  status/receipt values matched after restart. The populated jobs and maintenance
  databases passed the second actual-host restore test at 05:09:58 UTC.

Outstanding owner setup: off-host restic bucket/scoped credentials. This is a
known single maintenance warning, not a reason to repeatedly request credentials
in chat. Daily verified local snapshots are active; independently verified
manual off-host predeployment snapshots exist on the Windows computer.

Review queue / next weekly coverage review:

1. Inspect persisted intermittent source evidence, including any recurrence of
   Atlassian's pre-upgrade conflicting duplicate requisition response. Runs 240
   and 241 failed that existing safeguard; run 242 recovered. Do not weaken
   identity validation or call the intermittent failure a verified code defect
   without reproducing it.
2. Revisit the 24 known public-feed-only company gaps in the coverage report,
   prioritizing newly available permitted structured routes. Google's direct
   gap and Meta's explicit public-feed-only policy remain unchanged. This session
   did not manually re-audit every company's official careers landing page.
3. Confirm season/repository continuity as recruiting seasons change. Current
   automated metadata monitoring checks the configured feed; it does not prove
   that a newly created sibling season repository is also being collected.
4. Review dependency proposals against official release information and run the
   tests/live checks before merging or deploying. Dependency automation is not
   an auto-merge mechanism.
5. Verify off-host restore evidence after credentials are configured. Confirm
   maintenance/worker state is retained by any restoration, and record an actual
   completed agent review on the host so a missed-review alert is meaningful.

Known limitations: plausible partial data can evade anomaly thresholds; a
legitimate seasonal decline can require a reviewed new baseline; blocked sources
remain incomplete; external delivery acknowledgement failures can cause a rare
duplicate if the provider accepted a message but its response was lost. Neither
CI nor a heartbeat proves complete market coverage.

## Repair and weekly review — 2026-09-28

The owner-reported incidents were compared with current production state and
permitted live endpoints. Société Générale requisition `26000K4P` reproducibly
returned HTTP 410 and previously aborted its entire source. AMD's changing iCIMS
pagination totals and Atlassian's conflicting duplicate snapshots were retained
as intermittent evidence. Broadcom's malformed Workday row did not reproduce.
The new bounded snapshot retry discards an inconsistent attempt and repeats the
whole request set once; persistent inconsistencies and every existing identity,
count, schema, destination, robots and access check still fail visibly. See
`REPAIR_2026-09-28.md` for regression and source evidence.

Azure remained on `1d36c8261773` until a fresh host review showed Fidelity's
known alias defect at 2,110 consecutive failures. The worker, supervisor and
local backup timer were active, outboxes had no pending deliveries, and the
September 28 local restore proof covered both databases. The owner approved the
narrow SSH allowlist update, enabling a verified two-database off-host snapshot,
Azure staging and cutover to `ce0d1ccc882b`. All 213 staged source contracts,
339 application tests, seven backup tests and GitHub CI passed. Consecutive
production evidence and preservation results are recorded in
`MAINTENANCE_ACCEPTANCE.md`.

The configured Simplify source still points to the canonical, unarchived
`SimplifyJobs/Summer2027-Internships` repository, `dev` branch and
`.github/scripts/listings.json`; its latest reviewed feed-path commit was
`0b529f6c00e169a96016b8e856fa6b2b58bc309a` at 20:31:27 UTC. This confirms the
public repository feed, not Simplify's full website or its upstream publication
latency. Three dependency proposals remain unmerged pending review: Protego
0.6.2→0.7.0, actions/checkout 4→7 and actions/setup-python 5→7.

This weekly coverage review was partial. The 24 known permitted-route gaps,
including Google's direct gap and Meta's public-feed-only limitation, remain the
next company-review cursor. Automatic off-host storage is still unconfigured.
The S&P Global count-drop contract is open for evidence-based review, and the
validation backlog must be observed until sustained recovery clears its warning.

## Source repair review — 2026-09-29

Production and permitted live evidence confirmed three current adapter issues.
Atlassian introduced one additional public iCIMS portal; Capital Group retained
an expired Workday search row whose exact detail returned 404; and Fidelity
returned eight stable search-only shells alongside 331 usable records. The
prepared repair preserves strict identity, redirect and access checks and reports
Fidelity's incomplete upstream rows through a dedicated maintenance ticket. See
`REPAIR_2026-09-29.md` for evidence and acceptance gates.

The local suite passes with 346 tests and 126 subtests. Live checks passed for
Atlassian, Capital Group and Fidelity. Deployment remains pending because the
maintenance computer's public address changed after the approved single-IP SSH
rule update. The existing off-host-backup setup gap and weekly coverage-review
cursor are unchanged.

The later complete-source staging pass reproduced an additional Atlassian
mirror: requisition 25264 appeared on two reviewed regional iCIMS portals with
identical core content. A focused regression now permits only this structurally
identical portal mirror and preserves failures for any core-content conflict or
unreviewed host. The expanded local suite passes with 347 tests and 126 subtests.

## Weekly source and dependency review — 2026-10-07

The review began from deployed revision
`b3d88cd7674eb84853be889db6c8ff24bda317d6`. A complete permitted local live
collection checked 213 enabled sources and collected 36,367 records. Moody's
had one reproducible structured-location omission and HubSpot's former
Greenhouse board had been retired. Three access failures passed immediate
isolated retries. The prepared strict Moody's fallback and explicit HubSpot
public-feed-only downgrade are documented in `REPAIR_2026-10-07.md`; production
remains unchanged pending the actual-host acceptance gates.

The configured Simplify source remains the canonical, unarchived
`SimplifyJobs/Summer2027-Internships` repository, `dev` branch and
`.github/scripts/listings.json` path. Its latest reviewed path commit was
`1c7e4c0c59a24d57949cb006f8ae7eb160ba9b58` at 20:31:56 UTC. This confirms
only the public repository feed. It cannot prove full-site coverage or upstream
employer-to-feed delay.

The official careers routes for Balyasny, BNP Paribas, Campbell & Company and
Citadel were manually revisited as the next four items in the gap cursor. The
landing pages or internship/opening directories remain current, but this review
did not establish a complete permitted structured collector for any of them.
Citadel's current openings remain inaccessible from the Azure collector and no
documented stable API was found. They therefore remain explicit public-feed-only
gaps; no page restrictions were bypassed.

GitHub CI for the deployed commit passed again on October 5. Dependabot PR #4
updates Protego from 0.6.2 to 0.7.0 and changes robots matching behavior; it is
not eligible for automatic merge and needs source replay plus Azure staging.
The actions/checkout and actions/setup-python major-version proposals also
remain unmerged pending review. Dependabot security-alert details were
unavailable because the repository setting/API denied that read; this is not
evidence of zero vulnerabilities.

The next weekly cursor begins after Citadel and continues through the remaining
official-route gaps, then dependency replay and actual off-host restore evidence.
The known missing automatic off-host bucket connection remains unchanged and is
not being re-requested. Live Azure maintenance state, production source health,
recent runs, notification receipts and current backup restore proof remain
pending until the authenticated single-IP maintenance path is restored.

## Deployment preparation — 2026-10-22

SSH access was restored by rotating the existing owner management rule from the
stale network range to the current single-client /32, retaining TCP 22 and the
existing SSH key. Read-only Azure checks confirmed runtime `b3d88cd` and current
Discord delivery. HubSpot's original Greenhouse board had recovered: production
source state showed 62 rows, zero failures and success at 21:08:26 UTC. Its
October 7 retirement proposal was therefore reversed before deployment. All
other source settings and the owner's filters are retained. Old Mission's 404
is left as a known exception per the owner's instruction. Pending cutover still
requires the off-host snapshot, staged live check and production acceptance.

The maintenance timer was active but its service repeatedly reached the old
four-minute timeout. Its last completed report was 12:30 UTC, and the due daily
integrity marker remained at October 21, 12:34 UTC. The jobs database is now
approximately 3 GB; a fresh full integrity check and compressed backup took about
six minutes on this host. The prepared unit extends the bound to ten minutes
within the existing fifteen-minute schedule. Actual post-update supervisor
completion must still be verified; checks are retained rather than disabled.

Acceptance also reproduced an independent supervisor defect at
`maintenance.py:339`: observing an already queued/delivered weekly canary still
issued `INSERT OR IGNORE`, unnecessarily requesting the worker database's write
lock. Production had retained 27 storage-error occurrences at this line. A real
SQLite regression held an independent write transaction while reading the
existing receipt; the old code failed with `database is locked`. The repair reads
and returns that receipt before attempting an insert. New weekly canaries still
use the durable, deduplicated insertion path. This preserves real storage alerts
and avoids the unnecessary recurring write conflict.

The final repair `c145618` was deployed and accepted at 21:36 UTC. Runs 9211 and
9212 collected all 213 configured sources, with only the owner-ignored Old Mission
404 failing; the other 212 passed. The Discord deployment check was delivered
once and no worker messages remained pending. All prior job, identity,
source-record and delivered-receipt assertions passed after restart. Both
off-VM restored database copies were verified before cutover. The integrity
marker advanced to 21:19:18 UTC and supervisor executions at 21:30 and 21:36
completed in 1.272 and 1.919 seconds, resolving storage/stale-review incidents.
See `DEPLOYMENT_2026-10-22.md` for measured evidence. Existing contract warnings,
backlog/coverage gaps and the automatic off-host bucket setup remain open. No
baseline or job status was changed to silence them. This deployment did not
complete a new review of every official careers route or dependency proposal;
the prior weekly review cursor remains outstanding.

## Daily and partial weekly review — 2026-10-23, 23:15–23:20 UTC

Azure Run Command provided actual-host inspection after SSH timed out. The
existing Azure session refreshed successfully; no network rule, credential,
runtime code, source configuration, filter, job status or delivery history was
changed. The running release remains `c1456189b7bc`.

- Worker and both maintenance/local-backup timers were active and enabled, with
  zero worker automatic restarts. Completed runs 9499–9501 each passed 212 of
  213 configured sources, taking 322.918, 322.219 and 322.893 seconds. Only the
  owner-ignored Old Mission Greenhouse 404 was failing. These observations do
  not demonstrate permanent freedom from intermittent upstream failures.
- Nvidia returned 215 records at 23:12:01, Palo Alto returned 29 at 23:12:19,
  and Simplify returned 5,040 at 23:16:14, all with zero current failures.
  Palo Alto's two-shell partial-source ticket had resolved on October 22 at
  06:45:31, before the latest deployment; it was not repaired by that update.
  Its retained October 23 robots/access-verification failure is informational
  history, followed by successful normal collections. No access bypass or
  reproducible new pagination/parser defect was established.
- At 23:15 the worker outbox contained 1,901 delivered messages and no pending
  records; its latest acknowledgement was at 23:10:20, receipt
  `1563328753780658198`. Maintenance had 1,086 delivered, 14 cancelled and none
  pending. Its latest acknowledgement was at 22:00:06. No extra test message
  was sent; these are provider receipts, not a new owner inbox confirmation.
- The latest sampled maintenance report was 23:00:31, completed in 1.680
  seconds without failed delivery. Storage remained resolved; the daily
  integrity marker advanced to 21:34:26. Local backup restore evidence at
  05:09:12 verified the 3,049,222,144-byte jobs database and the additional
  maintenance database, including saved table counts. Free storage was
  35.68 GiB. Automatic off-host restore proof remains absent; the already-known
  bucket setup requirement is unchanged and was not requested again.
- Healthchecks independently showed both scraper and maintenance indicators
  UP, with recent pings and the email integration attached. Their schedules
  remain five minutes plus fifteen-minute grace, and fifteen minutes plus
  twenty-minute grace, respectively. The off-host backup check still has never
  received a ping, consistent with the known setup gap. No missed-ping outage
  test was repeated during this review.
- Overall validation candidates rose 1,395 → 1,408 → 1,415 in the three sampled
  cycles. This short rising window does not establish stability. There were
  114 qualifying rechecks due, oldest at 22:11:08 (about one hour overdue), and
  zero included jobs awaiting their first link check. The five latest saved
  notification decisions each occurred 283 seconds after discovery; this is a
  small recent sample, not a worst-case guarantee or upstream publication delay.
  The existing backlog-growth ticket had recovered at 18:15:26 after the
  sustained recovery window; it may reopen on renewed sustained growth.
  Validation-lag also remained resolved. No thresholds or statuses were relaxed.
- GitHub Tests for deployed backend `c145618` and default-branch `4291ae7`
  were successful, including runs `39856029512` and `39859062092`. Three
  dependency proposals remain unmerged: Protego 0.7.0 plus charset-normalizer
  3.5.2 in PR #4, checkout 7 in #2, and setup-python 7 in #1. Protego changes
  robots matching, so passing PR CI alone does not replace source replay and
  staged acceptance. The Dependabot alerts endpoint returned 403 and reported
  alerts disabled; vulnerability-alert state therefore remains unavailable,
  rather than being reported as zero vulnerabilities.

The supervisor's daily feed audit at 21:15:24 confirmed the canonical,
unarchived `SimplifyJobs/Summer2027-Internships`, branch `dev`, path
`.github/scripts/listings.json`, commit
`1ca4a34cfb953007fb0888892de37c8bb5723417`, dated 21:01:49 UTC. This is public
repository coverage; neither additional seasons nor Simplify's complete website
or upstream latency were established.

The weekly official-route cursor advanced through four more known gaps:

- [Citadel Securities internships](https://www.citadelsecurities.com/careers/internships/)
  still links to an internship-filtered open-opportunities directory. The
  observed directory contained filter controls without enumerated requisitions;
  this manual review did not establish a complete permitted collector.
- [Deutsche Bank's application calendar](https://careers.db.com/students-graduates/your-application/?language_id=1)
  distinguishes US summer internships, graduate programs and their eligibility.
  Its [Search Programmes page](https://careers.db.com/students-graduates/Search-Programmes/)
  did not expose a complete requisition collection in the observed text.
- [Goldman Sachs's student directory](https://www.goldmansachs.com/careers/students/programs-and-internships)
  still points to [higher.gs.com](https://higher.gs.com/results). The observed
  directory had filter headings, while the role destination exposed no usable
  text to this review. No complete permitted API was verified.
- The previously published [HAP Capital domain](https://www.hap-capital.com/)
  again returned 404 to this review. This does not prove that the firm is closed;
  similarly named unrelated employers were not substituted.

All four remain explicitly incomplete public-feed coverage. Google/Meta and
other previously recorded gaps remain unchanged. The next weekly cursor starts
with Intercontinental Exchange, JPMorgan Chase, Millennium and Nomura, then the
remaining gaps, dependency replay, additional season continuity and automatic
off-host restore evidence. This was a partial review, not a re-audit of every
employer. No verified new code defect justified a repair or deployment, so full
runtime tests and disruptive restart/failure tests were not repeated.

The completed review marker was saved as the service account at 23:18:47 UTC.
A final host query confirmed consecutive completed runs 9501 and 9502, both
with 212 sources passing and only the known Old Mission exception. This marker
records the review performed; it does not resolve coverage or backup warnings.

## Daily review — 2026-10-26, 06:08 UTC (October 25 Pacific)

Read `MAINTENANCE.md`, acceptance notes and the preceding review before checking
production. SSH timed out again; the authenticated Azure Run Command fallback
worked without changing the single-IP firewall rule. The release remained
`c1456189b7bc`; the worker, supervisor timer and local-backup timer were active
and enabled, with zero worker automatic restarts.

Completed runs 10123–10125 passed **211/213** sources in 298.698, 311.264 and
300.117 seconds. Old Mission's owner-ignored 404 remains unchanged. The other
current failure was Bank of America's campus source: seven consecutive
`US facet missing; scope cannot be verified` failures at inspection. Its existing
ticket is `source:bankofamerica-campus`, first seen at 00:00:27 UTC; the source
last succeeded at 05:28:44, so the observed problem has been intermittent as well
as currently persistent. This is distinct from its older count-drop contract.

A permitted local diagnostic using the existing `HttpClient`, robots checks and
request pacing returned HTTP 200 with **"Quick Check Needed"** and a request to
confirm a real person, instead of the country filters/job board. The missing
facet is therefore reproducible on an access-challenge response; this is not
proof of a changed facet schema or permission to bypass the challenge. Prior
records remain intact, and no unverified job was declared open/closed or merged.
Public Simplify discovery remains available as incomplete fallback coverage.

The new `contract:ashby-replit` observation, first seen October 24, showed three
consistent 37-record responses against its 76-record baseline. All observed
description/location/URL fractions were 1.0, the host was unchanged and partial
records were zero. This is a count-drop hypothesis, not a reproduced parser
defect; its baseline and warning were retained pending independent completeness
evidence. Other existing source-contract/coverage incidents were not reset.

- The supervisor report at 06:00:24 completed in 2.730 seconds with no failed
  notification delivery. Worker outbox: 2,007 delivered, none pending; latest
  acknowledgement 05:47:07, receipt `1564153383055532144`. Maintenance outbox:
  1,124 delivered, 14 cancelled, none pending. The newly scheduled weekly worker
  canary was delivered on its first attempt at 00:03:06, receipt
  `1564066810775601183`. These are provider acknowledgements; no extra test
  notification or inbox confirmation was requested.
- Independent Healthchecks scraper and maintenance indicators were both UP,
  with recent pings and email destinations still attached. The unconfigured
  off-host backup check still showed Never; its known setup requirement was
  not requested again.
- The 05:02:01 local restore proof verified the 3,303,460,864-byte job database,
  saved table counts (4,903 jobs and 11,640 identities), and the maintenance
  database. The daily integrity marker was October 25 at 22:05:00, and disk
  space was 35.26 GiB free. This local proof does not establish automatic
  off-host recovery; the earlier verified manual deployment copies are separate.
- Due validation candidates decreased 1,608 → 1,585 → 1,546 over the sampled
  completed cycles. There were 173 qualifying rechecks due, oldest 04:42:43
  (about 85 minutes overdue), and zero included jobs without a first link check.
  The existing backlog-growth ticket remained open under its sustained recovery
  rule. A short decrease does not establish long-term capacity or justify
  changing the alert threshold.
- The daily Simplify audit at October 25, 21:30:35 confirmed the canonical,
  unarchived `SimplifyJobs/Summer2027-Internships`, branch `dev`, path
  `.github/scripts/listings.json`, commit
  `b4fd6c2cc8ba61c3925012262240a6b5255df363` (16:02:40 UTC). Upstream website
  publication latency and additional seasons remain unknown.
- Default-branch CI for `b8dcacb` passed (run `40226522522`). Dependabot replaced
  PR #4 with unmerged PR #5, adding certifi 2026.10.19 to the existing proposed
  Protego 0.7.0/charset-normalizer 3.5.2 changes. PR #5 CI passed, but no
  dependency was merged or deployed without the required behavioral/source
  review. Actions proposals #1 and #2 remain open.

No new code defect was established, so no runtime deployment, restart, data
rollback or redundant full test run was performed. The October 23 partial
weekly review remains the latest official-route review; its cursor starts with
Intercontinental Exchange, JPMorgan Chase, Millennium and Nomura. This daily
check did not re-audit those companies or claim to close the 24 coverage gaps.

An Azure diagnostic at 06:12:49 independently reproduced the same HTTP 200
human-verification page, with `human_verification: true`. Its bounded evidence
was saved as the service account in
`/var/lib/internship-watch/agent-evidence/2026-10-26-bofa.json` and appended as an
`agent_review` event under the existing Bank of America source ticket. No ticket
status, source baseline, job or outbox row was changed. The completed review
marker was recorded at 06:13:00 UTC. Direct coverage remains blocked pending
permitted access or an independently verified permitted alternative; the human
check was not solved or bypassed.

## Daily review — 2026-10-28, 20:49 UTC actual observation

The queued heartbeat's trigger time was earlier; the observations below use the
actual Azure query timestamps. Read the maintenance policy, acceptance notes
and preceding reviews first. SSH still timed out, but the existing Azure session
refreshed and Run Command worked. No firewall or credential change was needed.

- Backend remained `c1456189b7bc`, with the worker and both supervisor/local
  backup timers active and enabled, and zero worker automatic restarts.
  Runs 10815 and 10816 passed 212/213 sources in 342.908 and 322.411 seconds.
  Run 10817 passed 211/213 in 335.041 seconds: the known owner-ignored Old Mission
  404 and a PIMCO Workday response with more rows than its declared total.
  PIMCO had already returned to zero failures in current source state. One
  inconsistent upstream snapshot followed by recovery does not reproduce a
  parser defect; the strict completeness check remains enabled.
- **Bank of America direct discovery recovered through normal scheduled polls.**
  Its existing source incident resolved at 16:15:38. Six consecutive samples
  from runs 10813–10818 (20:18:27–20:46:10) each successfully returned nine
  source records, with zero current failures. No human check was solved,
  cookie/session imported, restriction bypassed or adapter modified. This is
  observed recovery, not a permanent access fix. The older 27-to-9 count-drop
  contract remains a separate unresolved coverage/completeness question.
- Fidelity and State Street each still reported one upstream partial search
  shell in run 10817, grouped under their existing `partial-source` tickets.
  Usable records continue collecting, while incomplete rows stay unresolved.
  No new identity, description or job status was invented to clear the warning.
- Worker outbox: 2,220 delivered, none pending; latest receipt
  `1565081574796566668` at 19:15:25. Supervisor: 1,245 delivered, 14 cancelled,
  none pending; latest receipt `1565100477253685459` at 20:30:32. The October 26
  weekly canary receipt remained delivered on its first attempt. These are
  provider receipts, not new owner inbox confirmations; no extra test was sent.
- The 20:45:25 supervisor report completed in 1.874 seconds without delivery
  failures. Independent Healthchecks scraper and supervisor indicators were
  both UP with recent pings and email integrations. The off-host check still
  showed Never, consistent with its known unconfigured bucket connection.
- Local restore proof at 05:14:08 verified the 3,495,862,272-byte jobs database
  and maintenance database, with saved counts including 5,078 jobs and 12,002
  identities. Daily integrity evidence was current at October 27, 22:35:21;
  34.72 GiB remained free. No automatic off-host proof was claimed, and the
  existing missing-credentials/setup request was not repeated.
- Overall validation candidates were 1,735 → 1,728 → 1,727 across the sampled
  completed runs. There were 253 qualifying rechecks due, oldest 19:20:20,
  about 89 minutes before the query, and zero included jobs without a first
  link check. Backlog-growth had recovered at 19:00:43. Validation-lag remained
  open under its lower-lag/sustained-recovery rule; the ticket's older evidence
  is not the current oldest due time. The five latest saved decisions took
  222, 91, 191, 224 and 292 seconds from discovery. This small recent sample
  does not establish worst-case delay, upstream freshness or stable capacity.
- The daily Simplify audit at October 27, 22:00:35 still verified the canonical,
  unarchived Summer2027 repository, `dev` branch and listings JSON path, commit
  `e8fb6e97fb71c8d8c77b28ed08b3931c23f6abbe` (21:02:24 UTC). Default-branch
  `a3f4490` CI passed, including run `40391613904`. Dependency PRs #1, #2 and #5
  remained unmerged. No runtime dependency or source configuration changed.

No new reproducible code defect required a repair, restart or deployment, so
full runtime tests and disruptive failure tests were not repeated. The October
23 partial weekly review remains current; the next official-route cursor is
Intercontinental Exchange, JPMorgan Chase, Millennium and Nomura, followed by
the other documented gaps, dependency replay, season continuity and off-host
restore evidence. This daily review did not re-audit every employer.

The completed review marker was saved as the service account at 20:51:41 UTC.
Run 10818 subsequently confirmed 212/213 successful sources, with only the
known Old Mission 404. PIMCO's successful 20:48:04 collection independently
confirmed its recovery. No worker restart or new notification test was needed.

## Daily repair preparation and partial weekly review — 2026-10-30

The 22:31:16 Azure query confirmed deployed `c145618`, active/enabled worker and
supervisor/local-backup timers, zero automatic restarts, a fresh successful
22:30:25 supervisor report and UP independent scraper/supervisor monitors.
Runs 11361–11363 passed 208, 209 and 210 of 213 sources in 325.475, 319.461 and
313.546 seconds. Current source state had the owner-ignored Old Mission 404 and
72 Macquarie failures; transient other failures require source-specific evidence
rather than weakening collection checks. Worker outbox had 2,353 delivered and
one pending record during an active poll; this alone does not establish failed
delivery. The latest receipt was at 22:29:17, and the supervisor had no pending
messages or delivery failures. The existing weekly canary remained acknowledged.

Macquarie's count-format defect and a generic-title classification false
exclusion were reproduced and repaired locally with failing-before/passing-after
regressions. See `REPAIR_2026-10-30.md`. All 351 application and seven backup
tests passed. Actual-host staging, off-VM backup verification, deployment and
consecutive production acceptance remain pending at this preparation point.

There were 232 qualifying rechecks due, oldest 21:08:14, and zero included jobs
without their first check. Total due counts were 1,750 → 1,750 → 1,741. Existing
validation-lag/coverage/contracts remain open. Local restore proof at 05:08:46
was valid/recent, integrity evidence was October 29 at 23:05:23, and 34.63 GiB
remained free. Automatic off-host storage remains unconfigured; no repeated
credential request was issued. Default-branch CI for `af4f9e8` passed. Dependency
PRs #1, #2 and #5 remain unmerged; no automatic dependency deployment occurred.

The daily feed audit at 22:30:26 confirmed the canonical, unarchived
`SimplifyJobs/Summer2027-Internships`, `dev`, `.github/scripts/listings.json`,
commit `f6ef829ffeb246f72e0b0506b2d71b2974540ee1` at 22:02:20. This verifies
the configured public feed, not whole-site coverage or employer-to-feed latency.

The weekly official-route review advanced through these four known gaps:

- [ICE's current careers host](https://careers.ice.com/jobs/14113?lang=en-us)
  exposed a current internship in search indexing, but direct opening returned
  HTTP 403. No access bypass or complete permitted collector was established.
- [JPMorganChase students](https://www.jpmorganchase.com/careers/explore-opportunities/students-and-graduates)
  still links to the official Oracle CX_1001 candidate site. The observed
  destination rendered no usable requisition text. No complete permitted API
  was verified by this review; its earlier access restriction was not bypassed.
- [Millennium students](https://www.mlp.com/careers/students/) currently links
  2027 applications to `campusjobs.mlp.com`, domain `mlp.com`, campus microsite.
  The observed destination exposed navigation/configuration rather than a
  complete job enumeration. This is a useful route-review candidate, not an
  enabled integration or proof of complete coverage.
- [Nomura's program overview](https://www.nomura.com/careers/early-careers/program-overviews/)
  still links to its official Tal.net campus board. The manual web view now
  exposed student opportunities rather than the earlier challenge. Actual-host
  robots/access policy, complete pagination and identity/detail validation must
  be established before claiming a working direct collector.

All four remain incomplete public-feed coverage. The next gap-review cursor is
Quantlab, Seven Eight Capital, SIG and TGS, followed by Wells Fargo/Wolverine and
the remaining earlier gaps. Dependency behavioral replay, extra season
continuity and automatic off-host restore evidence remain outstanding. This
partial review did not re-audit all companies or infer that old access failures
are permanent.

## Deployment continuation — 2026-11-01

The local connection was interrupted before deployment, and its public address
changed. The same authorized owner-only SSH rule was rotated to the current
single /32, retaining TCP 22, priority 800 and the existing key. Actual-key SSH
confirmed recovery. Production remained `c145618`; no stale snapshot or prepared
release was mistaken for a completed deployment. Current state retained the
Macquarie count failure, an Apple duplicate-pagination incident and the known
Old Mission exception. The worker remained active with zero automatic restarts
and 2,561 delivered outbox messages with none pending.

Fresh permitted Apple evidence established an exact duplicate, rather than
conflicting job identities, on a populated final page. A narrow repair retains
conflict/no-progress checks and verifies Apple's declared raw totals, including
its observed beyond-end zero-total response. See `REPAIR_2026-10-30.md` for
failing-before regressions, the 64-unique-record live result and 353 passing
local application tests. Final host tests, staged affected-source checks,
verified restored off-VM snapshot and production acceptance are still pending
at this preparation point. The earlier weekly coverage cursor remains valid;
this continuation did not repeat or broaden that review.

## Completed actual-host acceptance — 2026-11-01, 23:03 UTC

The October 30 preparation and November 1 continuation above are now deployed
as backend `31d418e`. The actual deployed 22 package modules plus root Apple
module match Git fingerprints. Local and Azure staging passed all 353 application
and seven backup tests; CI run 41358943582 passed. Full-source staging and the
changed Apple recheck retained complete pagination/contracts, with one bounded
successful PIMCO retry and only the owner-ignored Old Mission 404 outstanding.
Both fresh SQLite snapshots were restored and fully hash/integrity/table-count
verified off the VM before activation. No production DB was overwritten.

Production polls 11920/11921 completed at 22:57:52/23:02:55 in 356.475/302.403
seconds. Both passed 212/213 sources, with only Old Mission failing. Apple and
Macquarie have zero failures; the real Macquarie Houston program now qualifies
on explicit software responsibilities. Its posting is open and application
access unverified. Its normal job notification decision took 262 seconds from
discovery, with Discord acknowledgement at 267 seconds. The separate labeled
deployment check and ordinary source recovery messages also delivered once.
The worker had 2,565 delivered/zero pending messages, zero automatic restarts,
and preserved every existing job/identity/source mapping and delivered receipt
plus the unchanged user filters and source settings.

Supervisor completion at 23:03:35 took 1.712 seconds, without storage/delivery
failure. Its completed review marker is 23:03:33. Both independent worker and
supervisor monitors were observed UP after the second poll. Daily local restore
proof remains current; automatic encrypted off-host backup is still unconfigured.
The manual off-VM deployment copy is explicitly separate, and no repeated
credential request was sent. There are 26 retained warning/info tickets.
Due checks fell 1,950 to 1,947 across the two polls; qualifying rechecks were 379,
oldest 21:31:50, with zero included jobs missing their first check. This short
sample does not establish stable queue capacity. Lag/backlog, count/schema,
intermittent history and incomplete-coverage findings remain visible.

New decision ticket `repository-visibility`: authenticated GitHub API reports
`andymaoo/internship-watch` public, contrary to earlier private descriptions.
Leave visibility unchanged pending owner intent. Current-tree heuristic scans
found no tracked private credential files or actual webhook/ping/private-key
patterns; this is not a full-history audit. Reports and database/backup files
remain outside Git. Current documentation now describes the observed visibility.

The partial weekly official-route review above remains the work actually done;
next cursor is Quantlab, Seven Eight Capital, SIG and TGS, then Wells Fargo,
Wolverine and other gaps. Dependency PRs #1/#2/#5 remain unmerged. No blanket
market/season/dependency re-audit is claimed. See DEPLOYMENT_2026-11-01.md for
full recovery/receipt/operation evidence. The Windows report snapshot is under
`outputs/maintenance-2026-11-01/report` in the task workspace and is not live.

## Daily actual-host review — 2026-11-02, 19:13–19:17 UTC

Backend `31d418e` remains deployed: all 23 runtime source fingerprints match
Git, with unchanged user filters, 300-second target and 213 enabled sources.
Worker and maintenance/local-backup timers are active/enabled; the worker has
zero automatic restarts. The owner-only SSH rule was rotated to the current
single-client /32 after a network change, retaining TCP 22 and the existing
key. Actual-key SSH confirmed recovery; this was not a worker outage.

Runs 12148/12149 passed 212/213 sources in 321.664/326.997 seconds. Run 12150
passed 211/213 in 337.292 seconds because BlackRock's robots access could not
be verified, alongside the owner-ignored Old Mission 404. BlackRock subsequently
recovered in source state during normal polling. Recent Bank of America facet
and NVIDIA changing-total failures also recovered. No access restriction,
validator, filter or job status was bypassed to clear a transient source error.
Apple returned 61 rows and Macquarie eight, both with zero failures.

Group the Macquarie warning under existing `contract:macquarie-campus`:
its reviewed live count is eight versus the older accepted baseline of 31.
Three recent samples agree on eight identities, 7/8 descriptions/locations,
complete posting URLs, the unchanged employer host and no partial records.
The previous repair established complete reconciliation against the employer's
new single-page count. This daily check did not independently establish why
all older positions disappeared, so the baseline remains unchanged; a later
upstream count review is required before explicitly accepting it. This is a
coverage anomaly, not evidence that the repaired adapter is failing again.
The T. Rowe Price/Vanguard partial-shell warnings already have September 30
history; they remain unverified. Other count/schema/intermittent, validation,
coverage and automatic off-host backup findings remain grouped in existing tickets.

The worker outbox contains 2,589 delivered messages and none pending. A normal
Microsoft internship alert was acknowledged at 17:46:41 (receipt
`1566871184451043368`). The Monday canary was acknowledged at 00:00:32 on its
first attempt (receipt `1566602877424635986`). Latest five saved discovery-to-
notification decisions took 225, 284, 264, 264 and 264 seconds; this small sample
does not establish worst-case delay or upstream publication freshness.
Due checks across runs 12148–12150 were 1,977, 1,957 and 1,956; 377 qualifying
rechecks were due at the later query, oldest 17:20:00, with zero included jobs
missing their first check. Long-term queue stability is not established.

The supervisor completed a fresh report at 19:15:40, after the earlier successful
19:00 report. The latter had no failed deliveries and its outbox had 1,452
delivered/14 cancelled messages with none pending. Current local restore proof
is 05:16:50, verifying the 3,927,867,392-byte job DB, all table counts and the
additional maintenance DB. The integrity marker from November 1 at 23:50:34
is within its daily interval. This is local restore proof, not automatic off-host
recovery. November 1's verified manual off-VM deployment snapshots remain
separate; the bucket connection is unchanged and was not requested again.
The real worker/supervisor heartbeat states were checked independently; a
brief in-progress/grace state during each scheduled execution is not an outage.

Default-branch and production-tag CI passed, including runs 41360352898 and
41360356256. Dependency PRs #1/#2/#5 remain unmerged. GitHub still reports the
repository public; the existing owner-visibility decision remains pending and
was not repeated. No reproducible new code defect, new test requirement or
runtime deployment was established; the previous full tests were not rerun
for a read-only health review. The completed agent-review marker was saved
as the service account at 19:17:21.

The cached daily Simplify audit remains within 24 hours: canonical Summer2027,
dev, .github/scripts/listings.json, feed-path commit
`319a6b5750ad3e73c1593034b7091759a69bc166` at November 1, 21:32:29 UTC.
No new complete employer/season/dependency audit is claimed. The partial weekly
review remains current; prioritize Macquarie's count anomaly before the next
Quantlab, Seven Eight Capital, SIG/TGS, Wells Fargo/Wolverine gap-review cursor.

## Daily actual-host review — 2026-11-03, 22:24–22:30 UTC

Authorized Azure Run Command supplied actual-host evidence after SSH remained
unverified on the current network. Successive local public-IP checks differed;
the existing SSH entry was refreshed to one observed owner address, retaining
one /32, TCP 22 and the key, but TCP connection attempts still timed out. The
saved portal rule is not proof of restored SSH. No subnet, second rule, new key
or broader access was introduced. The existing Run Command channel avoided a
new owner-access request and allowed the review to complete.

Runtime remains `31d418e`: all 23 source fingerprints match the deployed Git
commit. User filters, 300-second target and 213 enabled sources are unchanged.
Worker and maintenance/local-backup timers remain active/enabled, with zero
worker restarts. Consecutive completed polls 12451–12453 each passed 212/213
sources, with only the owner-ignored Old Mission 404, in 328.110, 327.325 and
325.412 seconds. Apple returned 63 records and Macquarie eight, with zero
failures. No new adapter defect was reproducible. Existing count/schema,
intermittent, queue and incomplete-coverage tickets remain; Macquarie's prior
31-row baseline was not reset to silence its eight-row count anomaly.

Worker outbox: 2,637 delivered, none pending. Supervisor outbox: 1,497 delivered,
14 cancelled, none pending. The latest real job receipt was acknowledged at
19:26:12 UTC, ID `1567258617013346444`; the unchanged Monday canary remains
acknowledged. The 22:15:30 supervisor report completed in 3.364 seconds with no
failed/unconfigured delivery and 36 retained warning/info tickets. Both
independent worker/supervisor Healthchecks were observed UP again after the
later 22:30 executions. The off-host backup check still has never received a
ping, matching the known unconfigured bucket rather than a completed backup.

November 3 local restore proof at 05:15:55 verifies the 4,016,672,768-byte job
DB and additional maintenance DB. Daily integrity evidence is 00:05:53; free
space is 29.66 GiB. November 1 manual off-VM recovery copies remain separate
from daily local proof and the outstanding automatic off-host connection. No
credentials were requested again. Due checks were 1,980, 1,977 and 1,979 across
the three polls, with 384 qualifying rechecks due and no included jobs missing
their first check. This short window does not establish sustained queue stability.

The cached daily Simplify audit at November 2, 22:45:31 remains within 24 hours:
canonical unarchived Summer2027-Internships, dev, .github/scripts/listings.json,
commit `10ec3d0a4a6ec3b2a4f15b1bb1f87190d715c34f`, feed-path time 22:31:48 UTC.
Default-branch CI run 41540330482 passed. Dependency PRs #1/#2/#5 remain unmerged;
no new full dependency/season/employer audit is claimed. The partial weekly
review cursor remains Macquarie's count review, then Quantlab, Seven Eight,
SIG/TGS and Wells Fargo/Wolverine. The public-repository visibility decision
also remains unchanged and was not repeated.

The service-account review marker was successfully saved at 22:30:24, with
completed run 12454 independently visible at 22:30:19. No backend/configuration
change, restart or new deployment was required. Full runtime and disruptive
outage tests were not repeated for a health review; previous acceptance and
current CI remain the applicable test evidence. The redacted private query
results are retained outside tracked Git files.

## Partial review; Azure access action required — 2026-11-04, 20:13–20:20 UTC

Group this under the existing management-access issue. Strict-host-key SSH
again timed out. The existing Azure tab was on an internal browser error page;
the browser security policy rejected acquiring authority to observe it because
of the internal URL protocol, and explicitly prohibited indirect workarounds.
No alternate surface, session extraction, firewall widening or retry of that
blocked observation was attempted. The owner was asked to manually reopen the
normal HTTPS Azure portal in the Codex browser and sign in if required.

Independent Healthchecks remained accessible through their own HTTPS page.
Worker and supervisor were initially observed UP with recent real pings; a
later worker in-progress/grace state was within its configured grace window,
not a confirmed outage. The automatic off-host check still shows Never,
consistent with its known outstanding connection. Default-branch CI run
41731636034 passed and dependency PRs #1/#2/#5 remain unmerged. These independent
checks do not establish current per-source, SQLite, outbox or backup health.

Useful public-feed verification continued without Azure access. GitHub API
metadata confirmed canonical, unarchived SimplifyJobs/Summer2027-Internships,
default/configured branch dev, and .github/scripts/listings.json. The feed-path
commit observed was `138511cb7c1a3d383adde432c9f9e4cf6bd35404`, dated
19:31:44 UTC. A separate live dev-branch schema sample contained 17,641 rows
(13,253,049 bytes), including 5,148 active/visible rows. None lacked the adapter's
required identity/company/title/URL fields or boolean active/is_visible flags.
This is schema/availability evidence, not proof of live job destinations,
qualifying count, VM ingestion, Discord delivery or whole-site Simplify coverage.
The independent schema sample is not claimed to be pinned to the metadata
commit if upstream changed between requests. Historical/multiple-season terms
remain present; no season configuration or automatic migration was applied.

The last completed actual-host review remains November 3 at 22:30:24. This
partial review did not overwrite that service-account marker or claim fresh
runtime fingerprints, completed source runs, notification receipts, integrity
or local restore evidence. No runtime/configuration/data/baseline change or
deployment was made. Automatic off-host and repository-visibility decisions
remain unchanged; no repeated credential request was issued. The weekly
coverage cursor remains Macquarie's count anomaly, then Quantlab, Seven Eight,
SIG/TGS and Wells Fargo/Wolverine. Resume the full host review once the owner
restores a normal authorized Azure page or actual-key SSH connectivity.

## Partial weekly route review — 2026-11-05, 22:58–23:01 UTC

The existing management-access incident is unchanged: strict SSH timed out,
and tab metadata still showed the same internal Azure error page. Its blocked
observation was not retried or bypassed. The prior manual-portal reopening
request was not repeated. Independent worker/supervisor Healthchecks were UP
with recent real pings; the off-host check remains Never. CI run 41905788426
passed. These observations do not substitute for fresh source/outbox/database/
restore evidence on the VM. The last completed host-review marker remains
November 3; no unperformed review was recorded on the service.

Useful independent route review advanced through the next four known gaps:

- [Quantlab's employer careers route](https://www.quantlab.com/careers?nl=1&p=jobs)
  returned 403 to this web review. The separately observed
  [Quantlab-branded Jobvite board](https://jobs.jobvite.com/quantlab/search?nl=1)
  rendered No results found. The current employer-to-ATS relationship, permitted
  complete collection and job identity/detail checks remain to be established.
  An empty rendered board is not proof of no Quantlab opportunities.
- [Seven Eight Capital's published home](https://www.seveneightcapital.com/)
  returned 502 in this observation. This is an unverified access failure, not
  proof of permanent removal or job closure; no guessed ATS board was added.
- [SIG's technology page](https://sig.com/careers/technology/)
  separately describes student/graduate, intern/co-op and earlier discovery
  tracks. The [global campus directory](https://careers.sig.com/global-campus/jobs)
  remains a useful public reference, but direct live opening returned 403.
  Search-index text mixed internship, co-op, full-time graduate and early
  discovery entries; it is not current collection or eligibility evidence.
  The earlier access restriction was not bypassed and no collector was enabled.
- [TGS Management's official join page](https://www.tgsmc.com/join-our-team/)
  now establishes an exact Lever referral:
  [Join Our Team](https://jobs.lever.co/tgsmc/eeb03bfa-4314-440b-ac4c-77ca12215752).
  The observed page is a general opportunity pool labeled Full-Time, not
  internship evidence. A local bounded check through the existing Lever adapter
  against the published `tgsmc` slug returned a valid empty jobs array in 0.500
  seconds. It did not enumerate that linked role. The discrepancy could reflect
  an unlisted/removed evergreen page or search-cache freshness; its cause was
  not established. This is a candidate permitted ATS route, not proof of complete
  company discovery, a verified internship, or a deployed source. No job status,
  production source configuration or baseline was changed.

All four companies retain incomplete public-feed-only production coverage.
No exact current-job or future-discovery guarantee follows from a public career
link or a successful empty API response. TGS is distinct from the unrelated
geoscience company at careers.tgs.com. The route-review cursor advances to
Wells Fargo/Wolverine and remaining earlier gaps, with Macquarie's count anomaly
still a separate priority. Actual-host policy/pagination/identity tests and
recovery-copy/deployment gates remain necessary before enabling an alternative.

Independent GitHub metadata still confirms the unarchived canonical
SimplifyJobs/Summer2027-Internships, dev branch and listings JSON path; the latest
feed-path commit observed is `c5561a07d5ba06c4367b658ce468656b02a2d0c8`, dated
22:31:46 UTC. The November 4 full schema sample remains separately recorded;
it was not repeated or attributed to today's commit. Dependency PRs #1/#2/#5,
repository-visibility intent and automatic off-host setup remain unchanged.
No new reproducible backend defect or runtime repair was established, and the
existing full regression suite was not rerun for documentation/route research.
The current deployed backend is not re-verified merely by this partial review.

## Partial weekly route review — 2026-11-06, 22:06–22:12 UTC

Management access remains blocked by the existing incident: the strict-key SSH
connection timed out, and browser tab metadata still showed the previously
blocked Azure session-error page. That observation was not retried or bypassed,
and the pending manual portal-restoration request was not repeated. Independent
Healthchecks showed both scraper and maintenance UP at 22:11:17 UTC; the refreshed
page showed scraper completion about two minutes earlier (5 min 22 sec duration)
and maintenance about ten minutes earlier (3 sec duration), with email enabled.
The off-host check remains Never, matching the known unconfigured bucket.
Redacted evidence is retained in ignored local maintenance artifacts.

CI run 42126481327 passed for the preceding documentation commit f743245.
Dependency PRs #1/#2/#5 remain unmerged. Public GitHub metadata confirms the
unarchived canonical SimplifyJobs/Summer2027-Internships, dev branch and
`.github/scripts/listings.json`; the latest observed feed-path commit is
`df6c2820cf378b7ae68ef329e20ece9a63c4f070`, dated 22:01:50 UTC. The earlier full
schema sample was not repeated or attributed to this commit.

The next two known direct-coverage gaps received an independent public-route
review, rather than an actual-host collector probe:

- [Wells Fargo early careers](https://www.wellsfargojobs.com/en/early-careers/)
  links to a [search directory](https://www.wellsfargojobs.com/en/jobs/?pagesize=20&search=%22early+careers%22)
  with unrelated permanent/global roles. Page one displayed 1–20 of 1628;
  [page two](https://www.wellsfargojobs.com/en/jobs/?page=2&pagesize=20&search=%22early+careers%22)
  still displayed 1–20, now of 1690, with overlapping entries. Dynamic/cache
  effects remain possible; reliable filtering and complete pagination are not
  established. An [exact Data Engineering internship posting](https://www.wellsfargojobs.com/en/jobs/r-583066/2027-technology-summer-internship-early-careers-data-engineering/)
  has explicit summer-2027 duties, bachelor graduation Dec 2027–June 2028,
  US locations, no current/future sponsorship, displayed posting date October 26
  and November 9 closing date (possibly earlier). Its Full time metadata describes
  hours and does not override explicit internship evidence. The employer's
  [Workday application destination](https://wd1.myworkdaysite.com/recruiting/wf/WellsFargoJobs/job/CHARLOTTE-NC/XMLNAME-2027-Technology-Summer-Internship---Early-Careers--Data-Engineering-_R-583066)
  yielded no readable content in this check: application access remains unverified,
  not closed. No production record, receipt or notification was inferred from
  this example; it may already be present through the public feed.
- [Wolverine Trading's official open-positions page](https://www.wolve.com/open-positions)
  links through its Pinpoint domain to
  [careers.wolve.com](https://careers.wolve.com/en?scroll_to=js-careers-jobs-block).
  The rendered board exposed Current Opportunities and an interest-registration
  form, but no enumerated individual jobs. This establishes the employer's ATS
  relationship, not zero vacancies, internship evidence or complete collection.
  No interest form was submitted. A permitted API/schema, complete pagination
  and job-identity validation still require testing before enabling a collector.

Both companies retain incomplete public-feed-only production discovery. No new
source was enabled; access restrictions, validators, source baselines, user
filters, job identities and notification history remain unchanged. No new
reproducible backend defect was established, so there was no runtime change,
deployment or regression-suite rerun for this documentation-only review.

The last completed actual-host review remains November 3 at 22:30:24 UTC. This
partial review does not renew its service marker or re-verify runtime hashes,
completed source runs, receipts, storage integrity or restore evidence. The next
weekly cursor is Macquarie's unresolved count anomaly and another pass through
earlier gaps, starting with Balyasny, BNP Paribas, Campbell & Company and
Citadel/Citadel Securities. Dependency replay and actual-host backup verification
also remain pending access. No repeated off-host credentials or repository
visibility question was issued; no full coverage or current deployment-health
claim follows from independent heartbeats.

## Partial maintenance review — 2026-11-10, 23:58 UTC

Strict-key SSH timed out after the earlier verified restoration; the open
Azure tab reported Portal offline. This is a management access observation,
not evidence of worker outage. No SSH rule, host review marker, source state,
or runtime was changed. The November 10 notification split and member pilot
acceptance records remain the last confirmed deployment evidence; no fresh
runs, receipts or restore proof were obtained in this review.

GitHub CI 42808429243 passed for the current remote documentation update.
Dependency PRs #1, #2 and #5 remain open; no dependency changes were merged.
The Simplify Summer 2027 dev listings path was active at
6d9990bc84420ecc01e51c299a8a4dfd270baed4 (23:32:07 UTC); schema and
source coverage were not revalidated.

[Balyasny's official careers page](https://www.bamfunds.com/careers)
still points to [its Salesforce jobs board](https://bambusdev.my.site.com/s/).
The observed board returned a loading/CSS error shell with no enumerable
jobs. The [internship page](https://www.bamfunds.com/careers/internships)
describes programs but does not establish complete direct listing coverage.
No collector was enabled. Resume with Macquarie count evidence and
BNP Paribas, Campbell & Company, Citadel and Citadel Securities.

## Partial maintenance review — November 13 UTC

Strict-key SSH timed out and both open Azure portal tabs were expired. The
independent scraper and maintenance checks were UP, showing recent successful
pings (about four and twelve minutes old respectively). The off-host monitor
still showed Never. These pings do not establish fresh source, delivery, pilot
or backup integrity evidence. No VM state or agent-review marker was changed.
The November 10 category cutover remains the latest verified host evidence.

GitHub CI run 42808429243 passed for the remote README revision. This does not
cover unpushed local changes. Dependency PRs #1, #2 and #5 remain open and were
not merged. The configured Summer 2027 dev feed path returned commit
0d8e1b16ab3b5335e0c49c1744eba87f451599ae (November 13 23:02:28 UTC, GitHub
committer metadata); no full feed schema replay was done.

The official [BNP Paribas US directory](https://group.bnpparibas/en/careers/all-job-offers/united-states)
displayed 42 roles and included distinct 2027 and 2028 internship cohorts.
The robots response could not be verified by the web review; the known
automated-access restriction was not bypassed and no collector was enabled.
[Campbell & Company](https://www.campbell.com/careers/) still links to its
[ADP recruitment board](https://workforcenow.adp.com/mascsr/default/mdf/recruitment/recruitment.html?ccId=19000101_000001&cid=27d05e4e-8c09-4ef6-b344-6d123d187916&lang=en_US),
which returned a browser-support message rather than enumerable listings.
Neither result establishes complete direct coverage or a verified defect.
Next review: Macquarie count evidence, Citadel, and Citadel Securities.

### November 13, 23:30 UTC follow-up

Strict-key SSH still timed out and both Azure sessions were expired. The
independent scraper and maintenance checks were UP, with pings about two
minutes and 31 seconds old; the off-host check remained Never. CI, open
dependency PRs, and the Simplify feed-path commit were unchanged from the
prior review. No host review marker was renewed.

The official [Citadel directory](https://www.citadel.com/careers/open-opportunities/?experience-filter=internships)
displayed US internship and university graduate examples alongside unrelated
experienced and non-US jobs despite the internship parameter. The official
[Citadel Securities directory](https://www.citadelsecurities.com/careers/open-opportunities/?experience-filter=Internships)
showed experience and geography controls, but the rendered sample mixed
senior and intern rows and displayed only 10 of 79 results. These browser-index
observations do not establish reliable query filtering, complete pagination
or permission for automated collection. Previous direct-access restrictions
remain in effect; neither collector was enabled. Next: compare Macquarie
declared counts with scheduled evidence once host access returns. No new
verified defect or deployment change.

### November 15, 04:16 UTC follow-up

Strict-key SSH still timed out and the open Azure sessions remained expired.
The scraper had last pinged approximately nine minutes earlier and was within
its configured grace period; the maintenance check was UP with a ping about
two minutes old. The off-host backup check remained Never. Live runs, tickets,
receipts, and restore evidence were unavailable; no host marker was renewed.
GitHub CI 42808429243 still passed for the remote README revision, not the
local expansion. The Summer 2027 dev listings path returned commit
2282e32ae621ebe6a1a9fd03b8175363c66ee2e2 (03:02:09 UTC); schema not replayed.

A bounded local Macquarie campus collection used the existing adapter and
HTTP access policy. It returned nine records with nine distinct source IDs
without a pagination or count error. This is a current local sample, not a
reconstruction of the older count of 31 or proof of sustained VM recovery.
The approved baseline was not changed. Next step remains comparison against
the supervisor's persisted baseline and actual scheduled history when access
returns. No new repair, deployment, or dependency change.

### November 18, 20:47 UTC follow-up

Management access remains the same unresolved incident: strict-key SSH timed
out and Azure tabs still reported expired sessions. Independent checks showed
scraper and maintenance UP, with pings approximately one and fourteen minutes
old. Off-host remained Never. This is evidence of recent heartbeat activity,
not fresh pilot, outbox, source-health or backup-restore inspection. No service
review marker was renewed and no network permissions were changed.

Scheduled GitHub CI 43979156337 passed on November 16 for remote code, which
does not prove unpushed local expansion code is deployed or CI-tested.
Dependency PRs #1, #2 and #5 remained open. The configured Simplify Summer 2027
dev listings path returned f064dfe3413000877fbe95dcc7cf384ccdd4c553, dated
November 18 20:01:58 UTC. No schema or season switch was performed.

No new reproducible defect was established. The local expansion edits remain
untouched and undeployed. Next coverage cursor remains actual-host Macquarie
count/baseline comparison; no repeated off-host credential request was issued.

### November 19, 21:57 UTC follow-up

The same management-access incident persists: strict-key SSH timed out, and
both Azure tabs remained expired. Independent scraper and maintenance checks
were UP, with pings about 54 seconds and fourteen minutes old respectively.
Off-host monitoring remained Never. Live maintenance tickets, source runs,
delivery receipts and restore proof could not be read; no completed-host
review marker was recorded or firewall rule changed.

GitHub scheduled CI 43979156337 remained successful; dependency PRs #1, #2
and #5 were still open and unmerged. Simplify Summer 2027 dev listings
metadata advanced to 89b0752a18d5221ebbf83e68eddaaecb14efa5fa at 21:31:55
UTC. This metadata check is not a schema or season-coverage replay.
No new failure was established from the available observations. Local
expansion work was preserved without deployment, and the weekly cursor
remains actual-host Macquarie baseline comparison.

### November 23, 20:17 UTC follow-up

Strict-key SSH again timed out; this remains the existing management-access
incident. The Codex in-app browser was unavailable in this session; the connected
Chrome browser could read the independent Healthchecks dashboard. Both scraper
and maintenance showed UP, with last pings approximately one and four minutes
old and durations of 3 minutes 26 seconds and four seconds. The off-host backup
check still showed Never. Heartbeats establish recent activity, not current
source completeness, notification receipts, member-pilot health or restored
backup integrity. Those host records remain unread; no host agent-review marker
was renewed, access rule changed or runtime deployment attempted.

GitHub CI runs 45061322646 and 45061321061 completed successfully on November 22
for remote commit 6b7992af5307dd2e41de0e6c44031e69dd642c3e. They do not validate
unpushed local expansion changes or prove the Azure release matches GitHub.
Dependency PRs #1, #2 and #5 remain open and were not merged. The configured
Simplify Summer 2027 dev listings-path metadata advanced to
247c18f58547a3c34db0cabf5e44d407c3895d90, dated November 23 19:32:00 UTC;
no feed schema replay, full company audit or season change was performed.

No new reproducible code defect was established. Existing expansion edits and
production identities remain untouched. The review cursor remains actual-host
Macquarie baseline comparison and inspection of persisted repair/source,
delivery and recovery evidence when management access is restored. The known
off-host bucket setup was not requested again.

### November 24, 21:24 UTC follow-up

The existing strict-key SSH management connection again timed out. Independent
Healthchecks showed both scraper and maintenance UP, with pings approximately
two and six minutes old and durations of 3 minutes 35 seconds and two seconds.
The off-host check remained Never. This is recent heartbeat activity only;
source health, completed collection details, notification receipts, pilot status
and backup restore proof remain inaccessible. No host review marker, firewall,
production configuration, database or release was changed.

Remote CI run 45307118652 completed successfully for commit
6b7992af5307dd2e41de0e6c44031e69dd642c3e. Dependency PRs #1, #2 and #5 remain
open and unmerged. Simplify dev listings-path metadata returned
e884c573d973ce1946f4f2a7426c9495a536d4c0 with committer timestamp November 24
22:02:22 UTC. That upstream timestamp is later than this heartbeat's supplied
trigger time; it is recorded as upstream metadata, not a measured discovery
latency. No full feed schema replay or source coverage audit was performed.

No new reproducible defect was established. Existing local expansion work is
preserved and undeployed. Continue with the same management-access ticket and
actual-host Macquarie baseline/source/delivery/restore evidence cursor; do not
repeat the unchanged off-host credential request.

### November 25, 20:22 UTC follow-up

Strict-key SSH again timed out under the existing management-access incident.
Healthchecks showed scraper and maintenance UP, with last pings approximately
two and seven minutes old and durations of 3 minutes 49 seconds and three
seconds. Off-host backup monitoring still showed Never. Current source health,
completed polls, delivery receipts, member-pilot status and restored backup
proof could not be read; recent heartbeats alone do not establish those facts.
No host review marker, configuration, network rule, data or release was changed.

Remote CI 45307118652 remained successful for commit
6b7992af5307dd2e41de0e6c44031e69dd642c3e; dependency PRs #1, #2 and #5 remain
open and unmerged. Simplify Summer 2027 dev listings-path metadata returned
be6d4257485e692fe51979f13e672b77ff6bd7b5, dated November 25 19:31:43 UTC.
This is feed-path freshness evidence only, not a full schema or coverage audit.
Existing local expansion edits were preserved without deployment. No new
reproducible defect was established. Continue the existing actual-host
Macquarie baseline and source/delivery/restore evidence cursor once management
access returns; do not repeat unchanged off-host credential requests.

### November 25 Pacific: SSH restored and focused new-grad repair

Owner-approved /32 replacement restored actual strict-key SSH. Read live
maintenance/source/run/receipt and local restore evidence; the general off-host
bucket remains unconfigured. Reproduced a member-classifier cache invalidation
defect, added a failing regression, fixed it, and passed 416 tests plus 136
subtests both locally and staged on Azure. Activated the previously prepared
six-source member expansion after a verified off-VM member SQLite snapshot.
Runs 762/763 passed all six additions (11/14 total; three existing Workday
restrictions remain). Seven new-grad postings verified; baseline imports remain
silent, with one grouped catch-up digest acknowledged separately. Real category
canary retry and duplicate suppression were checked. Personal code/config/data
were not modified. Full evidence: NEW_GRAD_REPAIR_2026-11-25.md. Broader source
baseline/coverage review remains outstanding; this is a focused repair.

### November 26 UTC: expanded undergraduate member funnel

Reviewed all five curated 50-employer lists (161 unique targets), bounded official
career/ATS destinations, permitted public feed job destinations, and actual local
and Azure source results. Added the missing Simplify New-Grad-Positions dev
listings feed alongside Summer2027-Internships. Reused 139 exact raw source
collections rather than applying the personal internship filter to member input.
Member sources expanded to 152, with 149 successful live collections across the
rollout and three persistent restricted Workday routes. Matrix distinguishes
39 configured direct targets, 37 responding targets and public-feed-only gaps.
None of those counts proves complete employer coverage. Unsupported/restricted
source candidates remain disabled with reasons; native alerts and licensed feeds
remain alternatives requiring actual setup/rights. No authenticated scraping,
dependency merge, paid service or new cloud resource was introduced.

Added graduate-required exclusions, bachelor alternatives, business categories,
curated new-grad/cohort evidence and persistent member policy reclassification.
Verified and fixed producer lock-collision delay and stale stored policy decisions
without changing personal filters, identities, baseline flags or delivery history.
451 tests plus 136 subtests and seven backup tests passed; actual Azure staging
passed the full suite and GitHub CI 45782593249 succeeded. Verified all three
SQLite snapshots off the VM before reversible code/configuration deployment.
All 27 runtime modules match code commit ddb86b7 on both active releases.

Final scheduled member runs 770/771 succeeded, with 146 checked sources and six
cadence deferrals each, no overlap, no pending delivery failures and validation
due decreasing 2799 to 2767. Personal runs 18283/18284 continued, retaining their
48 existing source failures. Real IMC new-grad delivery, labeled Notion live
validation/retry/dedup, grouped private backlog receipt, stored degree exclusions,
restart persistence and supervisor member inspection were verified. Full dated
evidence and limitations: BUSINESS_FUNNEL.md. Eight additional category webhook
destinations still require private configuration; existing twelve are retained.

Review cursor: individual permitted custom adapters/feeds for the remaining
business targets, the broader existing source-contract/Macquarie baseline review,
member feed metadata freshness in the weekly audit, and actual long-term backlog
throughput. General off-host bucket credentials remain the same known setup gap;
do not request them repeatedly or label manual deployment snapshots as recurring
cloud backups. Preserve old repair tickets and distinguish source restrictions
from code defects. Handshake/LinkedIn native alerts remain separate, not five-minute
authenticated collection or a verified substitute for all employer vacancies.

### November 26 Pacific: combined business Discord routes

Owner requested two combined business topics for each opportunity type:
consulting, and strategy-and-business-analysis. Technology/strategy consulting
share the first; product strategy/business analysis share the second. Categories
remain distinct in storage. Existing twelve destinations are unchanged; four
additional webhook fields replace the proposed eight. Updated private template
has four empty fields; real new-channel delivery awaits owner configuration.

456 tests and 136 subtests passed locally and on Azure; main CI 45786467284 passed.
Verified fresh off-VM member/maintenance recovery copies and retained the previous
full personal recovery copy. Code-only reversible deployment activated combined
releases 1ec851a28f9b; all 27 modules match code commit 436d1f0. Live configuration
and credentials were unchanged. Scheduled member runs 775/776 completed OK.
Exact snapshot comparison preserved 6536/3046 personal/member job identities,
first-seen times and baseline flags, and 3774/60 delivered receipts. Independent
supervisor inspected run 776 with zero pending notifications or delivery failures.
Source collection/filter code was unchanged; existing coverage/access and recurring
off-host-bucket gaps remain outstanding. Evidence: BUSINESS_FUNNEL.md and private
work/maintenance/combined-business-routes. Canonical publication is personal/main;
the local main branch now tracks that remote, not the original upstream repository.

### November 26 Pacific: Discord activation completed

Owner signed in and approved four persistent posting webhooks and four labeled
routing tests. Created all four combined-feed channels; verified every channel's
category sync, member View/History allowances and Send/Thread denials. Staff
operations/digest channels stayed private. Verified webhook guild/channel metadata
before atomically adding four mappings to the root-only member environment file;
the previous twelve mappings were preserved. Both actual worker process
environments loaded sixteen mappings after an idle-boundary personal restart.

Discord accepted exactly one labeled test per new channel. Verified each receipt
against the expected channel ID and observed all four messages in the UI. A
controlled pre-transport failure retried successfully; repeated drains and a
fresh-process ledger reopen delivered no duplicate. Production outbox history
was not reset. Member run 783 completed OK after installation, with zero pending
notifications or failed deliveries. The formerly missing four destinations are
now configured and tested; this does not resolve unrelated source/coverage or
off-host-backup tickets. Private transfer values and browser clipboard were cleared.
Full evidence: DISCORD_BUSINESS_SETUP.md, BUSINESS_FUNNEL.md, and private
work/maintenance/discord-combined-setup. Runtime code and filters were unchanged.

### November 26 Pacific: source, classification and member backup repairs

Read current Azure maintenance/source health, both workers' completed runs,
delivery receipts, real restore evidence and GitHub CI using existing SSH access.
Reproduced Atlassian's entire-feed rejection caused by ten entries on its new
official Australia application portal; verified the exact employer Apply link
before adding one exact hostname. Repaired the missing member ledger in both
backup modes and required its restored evidence in the supervisor. Actual daily
backup completed in 27m54s with all three databases verified. Also reproduced
an AI marketing listing incorrectly routed as ML/AI and added a shared technical
evidence check for personal and member classifiers, retaining genuine model
engineering and existing delivery history.

Local and Azure staging: 461 tests plus 138 subtests, and 10 backup tests passed;
CI for final code 55404e2 passed. Verified three-database off-VM predeployment
snapshots, reversible idle-boundary switches, final personal runs 18471–18472,
member runs 966–968, runtime hashes, 16 preserved Discord routes and supervisor
completion with no critical tickets or pending deliveries. Existing restricted
sources, the Atlassian destination-baseline review and the automatic off-host
bucket gap remain. The personal validation-due queue grew during observation;
its existing throughput ticket remains open rather than being hidden.

Weekly scope: checked both Simplify dev feed paths, canonical repository/branch
metadata and fresh commits, and Atlassian's official employer/ATS destination.
Dependency PRs #1/#2/#5 were inventoried with their checks; they were not fully
reviewed or merged. Remaining cursor: dependency review, Trexquant 404, MSCI
schema evidence, Atlassian baseline, validation throughput and incomplete direct
business/consulting coverage. This was not a new audit of every employer.
Evidence and rollback instructions: MAINTENANCE_REPAIR_2026-11-26.md and private
work/maintenance/nov26-followup. No accounts, firewall rules, filters or Discord
permissions were changed in this follow-up.

Later same-evening acceptance (06:15 UTC November 27): personal runs
18531–18532 and member runs 1030–1031 completed with no pending delivery or
critical maintenance ticket. The subsequent scheduled backup at 05:25 UTC also
verified personal, maintenance and member data. Atlassian remained successful
with 223 records. Runtime hashes match the code published on personal/main;
9145c0a passed CI 45950605681. Existing coverage/throughput and off-host setup
items remain; no additional permissions or resources were used.

### November 27 Pacific: daily review, no deployment needed

At 23:28 UTC, read private maintenance/source health, completed personal runs
18734–18735 and member runs 1237–1238, notification receipts, backup proof and
GitHub CI. No open critical tickets, new open non-informational tickets since
the prior acceptance, pending deliveries or fresh reproducible code defects.
Both runtimes' application/backup hashes still match published code; main
3044363 passed CI 45950813378. Atlassian remained successful with 218 records.
The 05:25 UTC daily restore proof includes both maintenance and member databases.

Existing failures remain: 47 personal sources; member robots restrictions and
Truist's HTTP 429 on its slower collection cadence. Successful intervening polls
do not establish restored coverage. No extra probes or restriction bypasses were
performed. Validation-due totals were 2,564 personal and 790 member, below the
previous acceptance totals; legacy lag remains. The off-host bucket gap is
unchanged and no credentials were requested. Recorded the actual review as the
service account. Private evidence: work/maintenance/nov27-followup.

The November 26 weekly review is still current; dependency proposals, Trexquant,
MSCI, Atlassian baseline, throughput and incomplete business-source coverage
remain its review cursor. No new whole-market or employer-by-employer audit is
claimed. No runtime/configuration/data changes or redeployment were required.

### December 6 Pacific: partial weekly review; management access still unavailable

Read maintenance instructions and the latest acceptance/review evidence first.
The existing strict-host-key/key-authenticated SSH connection again timed out.
Group this with `management:ssh-client-ip`; a timeout does not establish a
worker outage. Live maintenance JSON, source health, completed runs, delivery
receipts and current restore proof could not be read. No completed production
review marker was written, no access rule was changed, and no repair was
deployed. The six business-channel investigation remains pending live access.
Do not substitute the November 27 acceptance or a downloaded HTML report for
current production evidence. The previously reported access action is unchanged.

Checked GitHub: main 76f83ce passed CI run 46578089430. Simplify's public
Summer2027-Internships and New-Grad-Positions repositories remain unarchived,
canonical names unchanged, default branch `dev`. Their configured
`.github/scripts/listings.json` paths have fresh commits: internship
`a0f2f252c5388682af2bf576cf56e12fd5fc6154` at December 6 08:01:53 UTC;
new-grad `54331c3a65a90605aeaa9a11409a1af187590121` at 06:31:45 UTC.
This verifies repository/feed metadata, not current ingestion, schema correctness,
complete Simplify website coverage or notification delivery.

Inspected dependency PR #6's actual diff and passing checks. It proposes Protego
0.6.2→0.7.0, certifi 2026.7.22→2026.11.20, charset-normalizer 3.5.1→3.5.3 and
test-only pytest 9.0.2→9.2.0. It supersedes the earlier runtime proposal; no
dependencies were merged, installed or deployed. Protego changes still need
explicit robots-policy regression review before acceptance. Actions PRs #1/#2
remain pending. A connected monitoring-mail search found only a December 1
monthly report after November 27; absence of matched incident mail does not
establish current heartbeat health. No email was sent or modified.

Remaining weekly cursor: current host health/restore evidence and source
cooldowns, official employer/ATS destination changes, feed schema/ingestion,
dependency compatibility, Trexquant/MSCI and Atlassian baseline tickets, validation
throughput and incomplete business-company coverage. No all-employer audit was
performed. Automatic off-host bucket setup remains outstanding; no repeated
credential request was made. Local evidence is in work/maintenance/dec06-followup.

### December 7 Pacific: independent supervisor failure/recovery; cause unverified

Read the maintenance policy and latest acceptance/review notes. At the 10:22 UTC
follow-up, existing strict-key SSH again timed out. Keep this under the same
`management:ssh-client-ip` access ticket; do not infer a worker outage from the
connection timeout. Current host maintenance/source health, runs, notification
receipts and restore evidence remain unavailable. No host review marker,
configuration change, database modification or deployment was performed.

The connected monitoring mailbox provides new independent incident evidence:
Healthchecks sent a maintenance DOWN email at 05:15:27 UTC December 7, explicitly
reporting a received failure signal, followed by UP at 05:30:26 UTC with reported
downtime of fifteen minutes. Those times are December 6, 9:15–9:30 PM Pacific.
This establishes a reported supervisor failure and recovery, not its underlying
cause or current health of every worker, source or backup. Retain this as one
external maintenance-monitor incident pending the host report/logs; do not
invent a root cause, reset tickets or silence validators. No mail was sent or
modified. Message identifiers are retained only in private local evidence.

Main 5748c63 passed CI run 47691971901. No new reproducible code defect was
established without live diagnostics, so no repair was claimed or deployed.
The December 6 partial weekly review and its remaining cursor still apply.
The off-host bucket gap is unchanged; no repeat credential request was made.
Evidence: work/maintenance/dec07-followup. Notify once about this newly observed
failure/recovery; the already reported management-access action is unchanged.

### December 9 Pacific: recurring independent maintenance failure signals

Read the maintenance policy and latest notes. Existing strict-key SSH again
timed out; retain `management:ssh-client-ip` and leave live worker/source,
notification and restore status unverified. Main b0ef284 passed CI 47980328833.
No runtime/configuration/data changes, host review marker or deployment occurred.

Monitoring-mail evidence adds two recurrences to the existing external
maintenance-monitor incident group: DOWN at December 8 05:15:23 UTC followed by
UP at 05:45:32, and DOWN at December 9 05:00:31 UTC followed by UP at 05:30:40.
Both DOWN emails explicitly report received failure signals; both UP emails
report thirty minutes nine seconds of downtime. These correspond to December 7
9:15–9:45 PM and December 8 9:00–9:30 PM Pacific. Together with the previously
reported December 6 Pacific episode, this is now a three-night recurrence
pattern. Notify once about that changed pattern, grouped rather than separate
alerts for each email. The last observed email transition is recovery, not
proof of current full-system health.

Root cause remains unknown until the private host maintenance report/logs can
be read. Do not attribute these signals to backup load, a source, Discord,
SQLite or a worker outage without that evidence. No mail was sent or modified;
message identifiers are private in work/maintenance/dec09-followup. The
December 6 partial weekly review cursor and off-host bucket gap remain unchanged;
no repeated credential or access-change request was issued.

### December 13 Pacific: partial weekly review and late supervisor completion

Read maintenance policy and latest acceptance/review notes. Existing strict-key
SSH again timed out; retain `management:ssh-client-ip`. Live source health,
completed worker runs, delivery receipts and backup restore evidence remain
unverified. No host review marker, access change, data change or deployment was
performed. The six business-channel investigation still needs live records.

Main ee9e1f4 passed CI 49153739729. Dependency PR #7 supersedes #6 and adds
idna 3.20 to 3.21 to the previously reviewed proposal; its checks pass, but it
was not merged, installed or deployed. Actions PRs #1/#2 remain pending.
Simplify internship repository remains canonical/unarchived with default dev;
configured listings path commits are ca29a62779e775919e819097b685b72559cb5680
(December 13 21:01:53 UTC) and new-grad
91e9f837a9e2f90f2c1c896ad22fcdde8c4bb0d4 (14:31:37 UTC). These are metadata
checks, not proof of current ingestion or complete website coverage.

Independent mail confirms the existing nightly failure-signal/recovery pattern
on December 11 and 12 UTC. A different monitoring symptom occurred December 13:
Healthchecks reported a missing success signal after grace at 10:20:35 UTC,
then UP at 10:30:14, reporting 9 minutes 37 seconds downtime. This establishes
late supervisor completion/signaling, not a proven worker outage or root cause.
Group under the existing external maintenance-monitor incident. Mail thread
results sometimes returned newer messages than requested; only actually returned
message dates/content are evidence, not the requested IDs. No mail was modified.

Remaining weekly cursor: live host diagnostics and restore proof, official
employer/ATS destination review, feed schema/ingestion, dependency compatibility,
Trexquant/MSCI/Atlassian baseline, validation throughput and business coverage.
No all-employer review is claimed. The known off-host bucket gap is unchanged;
no repeated credential request. Private evidence: work/maintenance/dec13-followup.

### December 14 Pacific: missing maintenance success without observed recovery

Read maintenance policy and latest acceptance/review notes. Strict-key SSH again
timed out under `management:ssh-client-ip`. Current worker/source state, Discord
receipts and backup restore proof could not be read; no host review marker or
production change was made. Main 1a497e0 passed CI 49168829981.

Monitoring mail shows further failure/recovery transitions at 05:30:19 and
05:45:22 UTC December 14. A later DOWN at 10:50:17 UTC explicitly reports a
missing success signal after grace. At this approximately 23:19 UTC review,
no subsequent recovery message was found in the matching monitoring-mail search.
This differs from the previously short recovered episodes and warrants an
owner notification, grouped under the existing external maintenance-monitor
incident. It does not prove that job collection or Discord delivery stopped;
those remain unverified without host evidence. Message/thread results were
deduplicated using actually returned message IDs/dates. No mail was modified.

No reproducible code defect or safe deployment was established. The December 13
partial weekly cursor and known off-host bucket gap remain unchanged. Private
evidence: work/maintenance/dec14-followup. Do not mark the incident recovered
without subsequent independent or host evidence.

### December 15 Pacific: independent monitor recovery after prolonged gap

Read maintenance policy and latest review/acceptance notes. Strict-key SSH still
times out under `management:ssh-client-ip`; live worker/source health, delivery
receipts and restore proof remain unavailable. Main 6b27e7b passed CI 49530136333.
No host marker, access/configuration/data changes or deployment occurred.

Healthchecks UP mail at December 15 02:55:34 UTC reports recovery from the
previously reported missing-success incident after 16 hours 5 minutes. This is
December 14 6:55 PM Pacific. A subsequent failure signal at 05:00:34 UTC recovered
at 05:30:32, with reported downtime 29 minutes 59 seconds, matching the existing
nightly recurrence pattern. Group both in the external maintenance-monitor
incident history. Notify once about recovery of the prolonged gap; this does
not establish current worker, source, backup or Discord health or explain the
cause. Message dates/content refer to actually returned messages, deduplicated;
no mail was modified. Private evidence: work/maintenance/dec15-followup.

No reproducible code defect was established without host evidence. The partial
December 13 weekly review cursor and known off-host bucket setup gap remain
unchanged; no repeat credential request was made.

### December 16 Pacific: renewed missing maintenance success

Read policy and latest acceptance/review notes. Strict-key SSH still times out
under the existing management ticket. Main 5e51516 passed CI 49667835528.
Healthchecks DOWN mail at December 16 03:20:40 UTC reports missing success after
grace; no later matching recovery was found at the December 17 05:47 UTC check.
This is a renewed prolonged gap after the previously reported recovery. Keep
its history in the existing external maintenance-monitor incident group.

Also attempted the existing authorized Azure portal fallback: the signed-in
portal shell appeared, but VM detail did not load and the resource read timed
out after a fresh-tab retry. No VM power state or live worker/source, delivery,
backup or maintenance report evidence was obtained. Do not infer the cause from
SSH timeout, portal loading or mail alone. No firewall, host, data, deployment
or completed-review marker change occurred. Private evidence is in
work/maintenance/dec16-followup. The partial weekly cursor and off-host bucket
gap remain unchanged; no repeat credential request was made.

### December 19 Pacific host observation: access restored; supervisor and backup failures confirmed

Existing strict-key SSH worked again without an access-rule change. Host UTC
was December 20 06:52, later than the scheduler record; evidence uses the host
observation time. Captured current production runs, source state, receipts and
resource/service logs in work/maintenance/dec18-followup. Management access is
recovered; do not confuse that with maintenance recovery.

Personal runs 24258-24260 and member 7661-7663 completed, degraded due to source
failures. Personal had 161/213 successful sources; the latest member run had
143/152 successful with five deferred. Recent member receipts include new-grad
SWE at December 20 05:49 UTC. Member outbox was empty; personal had one unattempted
incident pending. Validation due was 4,289 personal and 1,963 member, so no claim
of stable throughput or complete coverage. Personal runs exceeded five minutes;
shared locking adds scheduling delay. Existing code release symlinks remain the
November 26 releases; no runtime update was deployed.

The supervisor report is stale at December 16 02:45 UTC. Journal confirms repeated
ten-minute systemd timeouts, including every observed recent attempt. A due
synchronous SQLite quick_check in maintenance.py is a candidate bottleneck,
not a proven stack-level cause. Keep the integrity check and independent alert
active; do not just lengthen the timeout without measurement and acceptance.
Local backup logs confirm ENOSPC during restored member-copy creation on
December 18-20. Last successful full primary/member/maintenance restore proof
is December 17 05:36:53 UTC. Root filesystem is 61 GB, 53 GB used, 8 GB available
outside backup peak; main DB about 7.92 GB and member about 1.60 GB. This is an
actual peak-storage failure even though idle free space is nonzero. Preserve
live data and existing backup artifacts; no deletion, spending or retention
change was performed. Restore capacity or approve a reviewed space-reduction
strategy before retry/deployment; current recovery verification gates remain.
Automatic off-host bucket setup is still outstanding; no repeated credentials
request was made. No completed host review marker was written because maintenance
remains unhealthy and investigation/repair is incomplete.

The previously blocked six-channel query now succeeded. Saved outbox acknowledgements
show intern-IB 4 delivered, intern-strategy/business-analysis 3, new-grad-consulting
5 and new-grad-strategy/business-analysis 4. This refutes universal routing failure.
No delivered job entries appeared for intern-consulting or new-grad-IB in that
aggregation. Baseline/qualification/validation and source coverage still need
per-record review before changing behavior. Preserve dedupe/history and filters.
Main cf1cf50 CI 49988470429 passed. Monitoring mail also records a scraper failure
December 19 05:24:49 UTC recovered 05:32:14; its cause is not inferred solely from
mail. No code defect was safely repaired/deployed on this review. Notify owner
about confirmed supervisor timeout and backup capacity failure, not every source.

### December 22 Pacific: partial weekly review with live diagnostics

Read policy and latest acceptance/review notes. Existing SSH succeeded without
access changes. Personal runs 24823-24825 and member 8491-8493 completed degraded;
latest source successes were 161/213 personal and 143/152 member (six deferred).
Both outboxes were empty; recent saved Discord incident/recovery receipts exist.
This is continuing collection/delivery evidence, not complete source health.
Validation due was 4,169 personal and 1,983 member. Main ed49571 CI 50910683273
passed. No code/configuration/database change or deployment occurred.

Existing supervisor timeout remains unresolved: export still dated December 16
02:45 UTC. Bounded process inspection at December 23 04:01 UTC found its process
waiting in folio_wait_bit_common after about 4.37 GB physical reads, with the
primary and repair SQLite files open. This supports an I/O bottleneck hypothesis
but does not identify a Python stack frame or prove quick_check is the cause.
Do not disable integrity checks or assume timeout expansion is sufficient.
Latest local backup attempt December 22 failed ENOSPC copying member data into
the restore-check directory. Free disk outside backup is 7.4 GB. Preserve existing
data/artifacts; previously reported storage decision is unchanged. No fresh
verified off-VM predeployment snapshot exists, so deployment remains gated.
No completed host review marker was written while this investigation remains
incomplete. Off-host bucket setup is unchanged; no repeated credential request.

Partial weekly metadata check: configured Simplify internship feed dev/path
commit b29ee7bae11c3c22b75234f537cf6624992edd11 at December 23 03:32:54 UTC;
new-grad 64b1f2f2ebfd2ec32f99e881635ccb6c4227950d at 03:01:26 UTC. This checks path
freshness, not the whole website, current schema or every company's coverage.
Dependency PR #8 now supersedes prior runtime proposals; Actions #1/#2 remain
open. No proposals were merged or installed. Remaining cursor: supervisor stack
and storage repair, current restore proof, official employer/ATS migrations,
feed schema, dependency compatibility, Trexquant/MSCI/Atlassian baseline,
validation throughput and business coverage. No comprehensive employer audit
is claimed. Monitoring mail adds a short scraper failure/recovery December 22
04:53:43-05:08:26 UTC; no cause inferred from mail, and no mail was modified.
Private evidence: work/maintenance/dec22-followup. Suppress repeated notifications
for the already reported supervisor/storage issues while their state is unchanged.

### December 23 Pacific: disk exhausted; new live SQLite I/O failure

Read maintenance policy and latest acceptance/review notes. Main 6fd04ff passed
CI 51243200923. SSH authenticated, but read-only production inspection failed
with sqlite3.OperationalError: disk I/O error before current runs/receipts could
be returned. A bounded follow-up df confirmed root filesystem 61 GB used with
zero available, 100 percent full. This materially worsens the already reported
backup-capacity issue; do not claim workers or delivery healthy from yesterday's
runs. A combined read-only service/kernel inspection timed out after 35 seconds;
no current service state or corruption diagnosis was established.

Healthchecks mail shows scraper DOWN at December 23 05:09:11 UTC (received a
failure signal); no later recovery was found in the matching mailbox search.
This is separate evidence from the disk measurement. Disk exhaustion can explain
write failures, but the observed I/O exception does not prove database corruption.
Group storage/backup evidence with the existing storage and local-backup repair
issues; retain the supervisor timeout issue. Never force job statuses, delete
SQLite/WAL files, restore stale data or silence checks to clear these incidents.

No deletion, spending, capacity change, runtime deployment or completed-review
marker was performed. A reviewed space-reclamation action or approved capacity
increase is required; verify current data and create a verified off-VM snapshot
before deploying repair code. Existing bucket setup gap remains unchanged;
no repeated credential request was issued. Private evidence/scripts are under
work/maintenance/dec23-followup. Notify owner of the newly exhausted disk and
unverified job delivery, rather than repeating individual source failures.

### December 25 UTC: member service failed; concrete storage recovery option

Read maintenance policy and latest acceptance/review notes. Main 72bba83 passed
CI 51453381845. Bounded SSH inspection at 09:35 UTC confirms disk still 100%
full with zero space available. Personal worker process is active, but that alone
does not establish successful collection/delivery. Member and maintenance units
are now both failed with exit-code results. A bounded member-journal read did
not return, so no precise exception or corruption diagnosis is claimed. Avoid
large integrity scans, repeated restarts or backup copies while disk is full.

Journal usage is 3.2 GB. A concrete emergency option for owner approval is to
transfer and verify archived system journals off-host, then trim archived journal
storage to a bounded size. This would reclaim some headroom while retaining
SQLite/WAL, jobs, outbox history and existing backup artifacts. It does not solve
long-term database/restore peak capacity, and exact reclaimable archived bytes
must be checked before action. No journals were removed: destructive log trimming
needs owner approval under the standing maintenance instructions. No paid
capacity, firewall or runtime/data changes were performed.

Healthchecks scraper recovered December 25 00:33:03 UTC after reported downtime
1 day 19 hours, then failed again at 00:39:11 (received failure signal); no later
recovery was found. Group with existing scraper/storage incident history. No
full live SQLite inspection, new restore proof or successful production review
marker was possible. Deployment remains gated by verified off-VM recovery.
No bucket credential request was repeated. Private evidence is under
work/maintenance/dec25-followup. Notify about newly confirmed member-unit failure
and the concrete approval option rather than repeating unchanged source alerts.

### December 29 Pacific: partial weekly metadata review; recovery action unchanged

Read policy and latest acceptance/review notes. Main eaa724f passed CI 52411839637.
A bounded SSH host read returned unavailable; no fresh disk, unit, SQLite, source,
notification-receipt or restore evidence was obtained. Last directly measured
state remains exhausted disk and failed member/maintenance units from December 25;
do not claim that it recovered or infer current VM state from access failure.
No host review marker, cleanup, spending or deployment was performed.

Monitoring mail adds scraper UP at December 27 00:33:09 UTC (reported downtime
1 day 23 hours), followed by DOWN at 00:39:28 (received failure signal). No later
recovery was found. This repeats the already reported brief recovery/relapse
pattern, grouped with existing storage/scraper issues. Do not notify unchanged
incidents or repeat the pending archive/trim approval or off-host credentials ask.
No mail was modified. Private evidence: work/maintenance/dec29-followup.

Partial weekly checks: both Simplify repositories remain canonical, unarchived,
default dev; configured listings path commits are internship
c5248911fe1788cc262ed377b3782d60a5b20058 at December 30 03:31:56 UTC and new-grad
aa3ced608d4416277296f9747589f0422a130770 at 04:02:02 UTC. Metadata freshness does
not prove current ingestion, schema or full website coverage. PRs #8/#2/#1
remain pending; no dependency merge or install. Remaining cursor: storage
recovery and verified off-VM snapshot, supervisor bottleneck, current worker/
source/delivery/restore evidence, official employer/ATS migrations, feed schema,
dependency compatibility, existing source baseline and business coverage gaps.
No comprehensive employer review or production repair is claimed.
