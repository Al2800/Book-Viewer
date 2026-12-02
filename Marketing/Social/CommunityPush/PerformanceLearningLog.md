# BookQuotes Social Performance Learning Log

Updated: 2 December 2026, 09:00 Europe/London

## Purpose

This is the durable record of what BookQuotes learns from Facebook, Instagram and TikTok.
Each monitoring run should append evidence here, compare it with earlier observations, and update
the hypothesis register only when the evidence warrants it.

The goal is not to maximise raw views. Prefer downstream value:

- saves and shares;
- meaningful reader comments;
- profile visits and follows;
- link clicks and App Store signals;
- watch completion and repeatable audience language;
- useful product feedback.

## Learning Rules

1. Record the observation before interpreting it.
2. Distinguish platform-wide trends from BookQuotes account evidence.
3. Do not treat one post as proof. Normally require at least three comparable posts or seven days
   of data before raising a hypothesis to high confidence.
4. A publishing failure, rights issue or clearly harmful response can justify immediate action.
5. Compare content by topic, format, hook, posting time and commercial intensity.
6. Keep app-led content near 15% of output unless account evidence supports changing that prior.
7. Routine organic Facebook content may be created, scheduled and published automatically when it
   passes every gate in `AutomatedPublishingRunbook.md`. Sensitive, commercial, legal, ambiguous
   or rights-uncertain content still requires approval.
8. Preserve every historical entry. Correct errors with a dated note rather than rewriting history.

## Hypothesis Register

| ID | Hypothesis | Confidence | Evidence for | Evidence against | Next test |
| --- | --- | --- | --- | --- | --- |
| H1 | Recommendation-led carousels will produce more saves and meaningful comments than app demonstrations. | Medium prior | BookTok is recommendation-led; carousel readers control the pace. | No BookQuotes comparison data yet. | Compare the first three editorial carousels with the first three product Reels. |
| H2 | Specific identity prompts will outperform broad engagement questions. | Medium prior | Reader identities such as underliner, tabber and margin writer invite an easy personal answer. | No BookQuotes comment data yet. | Compare annotation roll-call comments with open-ended reading prompts. |
| H3 | Early evening posts will outperform midday posts for downstream engagement. | Low prior | The initial calendar concentrates visual posts around 18:30-19:00. | No account evidence yet. | Compare similar editorial prompts at midday and early evening. |
| H4 | Practical reading rituals will generate more saves than product-feature explanations. | Medium prior | Checklists and repeatable habits offer durable value independent of the app. | No save data yet. | Compare commonplace-book and reading-memory posts with capture-flow content. |
| H5 | A direct hook in the first three seconds will improve Reel completion. | Medium prior | Current platform guidance emphasises immediate content propositions. | No BookQuotes retention curve yet. | Compare completion and drop-off across the first three Reels. |

Confidence vocabulary: **Low** means a plausible starting assumption; **Medium** means supported by
relevant external evidence or repeated account signals; **High** requires repeatable BookQuotes
account evidence.

## Daily Entry Format

Each run should append:

- date, time and platforms checked;
- content expected, published or failed;
- reach, non-follower reach, views, meaningful comments, shares, saves, watch time, completion,
  profile visits, link clicks, follows and App Store signals where available;
- new comments, messages and recurring audience language;
- routine replies made and drafts awaiting approval;
- trend signals relevant to readers, BookTok, biographies, history, annotation or reading habits;
- hypothesis updates with the evidence and confidence change;
- one or two next actions, clearly distinguishing automatic routine work from anything requiring
  approval.

Use `Not available` rather than zero when a platform does not expose a metric.

## Entries

### Daily audit — 2 December 2026, 09:00 Europe/London

**Facebook**

- The bound BookQuotes Page is verified; latest returned post `122122305279415831` is Published
  once at 12:30 on 11 November. A read-only `scheduled_posts` read confirms zero scheduled rows,
  below the three-day warning. No current post-level insights or native Planner/Content Library
  data are available. Views, reach, viewers, interactions, comments, shares, saves, link clicks,
  follows, watch time/completion and App Store signals are Not available, not zero.
- The comments request failed with OAuth error 10 (missing `pages_read_user_content` / Page Public
  Content Access); comments/messages remain unknown and no reply was sent. The local policy blocks
  `social_publish`, has `writes_enabled=false` and a zero Facebook routine budget.
- Selected `bq14-06`, “A useful recommendation includes one honest reservation,” as an evergreen
  replacement draft. Its original 1080×1920 card is legible on a phone and contains no visible
  third-party asset, extract or watermark; no exact same topic/hook appears in the last returned
  30-day feed. Native account/audience/AI-label/boost/location/tag/cross-post controls could not be
  verified, so it was not scheduled and is not counted in the live queue.

**TikTok**

- Account `@bookquotes.app` is active and analytics access is reported, but `analytics_last_synced_at`
  is null; newest returned published item is 12 September. Controlled ID `7667570006032387350` is
  absent. A failed-post row from 12 September (`6aa4f018662ee2d345bceb39`) was surfaced without a
  failure reason; it is a historical failure, not evidence of the cause, and was not retried. No
  current 24-hour/72-hour/seven-day checkpoint or per-1,000 comparison is valid. Token expiry is
  17:44:08.353 UTC today; local policy blocks reconnection.
- Preparation remains below three viable items: `cr-03`/`cr-04` need illustrated cuts,
  `cr-05`–`cr-07` are already published and TK-012 remains unrendered/unscored with native checks
  pending.

**Research, learning and decisions**

- Official UK Creative Center detail is login-gated. Eighteen recent public post summaries across
  three account sizes were reviewed through independent aggregators; the sample is selection-biased
  and metadata/caption-based, not native analytics or full-video testing. Reader-need framing
  reinforces existing BQ-01 but does not support an outcome claim or confidence increase. The
  official Dec 2–3 shoppable/giveaway activity is excluded from automatic content.
- Repeat: reader-fit framing, original execution and explicit rights boundaries. Modify only when
  account analytics or a more representative creator sample supports it. Pause platform writes,
  TikTok mutations and all result labels/cadence changes under the policy and controlled-post hold.
  Keep 60/20/15/5 publishing and the 70/20/10 preparation proposal. No confidence or metric status
  changed; no sensitive community item is known because comment/message text was inaccessible.

### Daily audit — 1 December 2026, 08:59 Europe/London

**Facebook**

- The bound BookQuotes Page is verified. The latest returned published post remains
  `122122305279415831` from 11 November at 12:30; no returned published rows cover 24 November–1
  December. The read-only `scheduled_posts` response is empty, confirming a zero queue and the
  under-three-days alert. Planner/Content Library and post insights are unavailable; reach,
  non-follower reach, views, comments, shares, saves, profile visits, link clicks, follows, Reel
  watch time/completion and App Store signals are Not available, not zero.
- A read-only comments request was denied with Meta OAuth error 10 (missing
  `pages_read_user_content` / Page Public Content Access). Comments and messages remain unknown;
  no reply was sent. Local policy blocks social publication and gives Facebook routine publishing
  a zero write budget. No replacement, retry, schedule or publish occurred.

**TikTok**

- `@bookquotes.app` is active and analytics access is reported, but the last-sync time is null and
  the newest returned post is 12 September. Controlled ID `7667570006032387350` is absent from
  returned analytics, so once-only publication and attribution remain unconfirmed. No current
  24-hour, 72-hour or seven-day checkpoint or per-1,000 comparison is valid; unavailable data is
  not zero. The token expiry is 17:26:55.959 UTC today; account reconnection is policy-blocked.
- Preparation remains below three viable items (`cr-03`/`cr-04` need illustrated cuts; TK-012 is
  unrendered/unscored and needs phone-size and native 30-day duplicate checks). No item was counted
  ready or promoted.

**Research, learning and decisions**

- Official UK Creative Center detail is login-gated; indexed topics were unrelated to reading.
  TikTok's 30 November BookTok prompt is seasonal editorial context, not performance evidence.
  No representative 15–20-post creator sample or current audience language was available. No
  hypothesis confidence, style, result label or editorial mix change is warranted. Keep the
  60/20/15/5 publishing mix and proposed 70/20/10 preparation portfolio; pause mutations under
  policy/validation holds. No sensitive community item is known because comment/message content
  could not be accessed.

### Monday seven-day review — 23–29 November 2026; performed 30 November, 09:07 Europe/London

**Facebook**

- The bound BookQuotes Page identity is verified. The read-only Page `/posts` feed returns no
  published items in the review window; its newest returned row is `122122305279415831` from 11
  November at 12:30. A separate read-only GET to `scheduled_posts` returned an empty list, confirming
  the current queue is zero and below the three-day threshold. Meta Planner/Content Library UI and
  post insights are unavailable, so planned-item preflight and performance cannot be reconciled.
  Reach, non-follower reach, views, comments, shares, saves, profile visits, link clicks, follows,
  watch time and App Store signals for this week are Not available, not zero.
- The local runtime policy continues to block `social_publish`, set `writes_enabled=false` and give
  routine Facebook publishing a zero write budget. No replacement, retry, schedule or publication
  occurred. The queue gap is operational, not evidence of audience rejection or a verified
  technical failure.

**TikTok**

- `@bookquotes.app` is active and analytics access is reported. The analytics sync timestamp is
  null; the newest returned analytics item is 12 September. No post for 23–29 November or
  attributable checkpoint for controlled ID `7667570006032387350` is present in the response. The
  stale/incomplete feed cannot establish a true zero or a valid 24-hour, 72-hour or seven-day
  result. No per-1,000-view or rolling-median comparison is valid.
- The controlled-post activation gate remains unmet. The token expires at 16:04:52 UTC today, but
  account reconnection is blocked by local policy. Do not upload, schedule, edit, delete, reconnect
  or publish.

**Learning and decisions**

- Repeat: reader-first, evidence-led recommendations after a valid source/asset review. Modify:
  complete the platform read path for scheduled items and insights before interpreting cadence or
  outcomes. Pause: Facebook content mutation under the zero write budget; TikTok mutations,
  second-slot testing and format verdicts while the controlled-post gate and analytics sync remain
  unresolved.
- The proposed next preparation portfolio remains 70% reader-fit recommendations, 20% reader
  identity/culture/practices, and 10% reader-first product proof; the publishing mix remains
  60/20/15/5. Representation cannot be audited from a creator sample this run. Production burden
  remains material: `cr-03`/`cr-04` need usable illustrated cuts and TK-012 still needs rendering,
  scoring, phone-size review and a native 30-day duplicate check. Do not count these as viable.
- No confidence, result-label, style-catalogue or evidence-ledger change is supported. Comments,
  messages and audience language remain unavailable; no replies were sent and no sensitive item is
  known from this check.

### Daily audit — 28 November 2026, 09:02 Europe/London

**Facebook**

- Meta identity and Facebook post reads fail on DNS, and there is no native Business Suite
  connector. Current queue, post status, metrics and Inbox are unknown. Last confirmed queue was
  zero on 17 November; retain the under-three-days warning. The local policy still disables
  social writes and assigns a zero Facebook routine budget. No replacement, retry, schedule,
  publish or reply occurred.

**TikTok**

- TikTok post reads fail on DNS; no Studio or OAuth tab is available in the current browser
  inventory. Controlled ID `7667570006032387350` has no confirmed once-only publication plus
  attributable analytics on the last native evidence. No checkpoint or per-1,000 comparison is
  valid. Preparation remains below three viable items; blocked work is not counted as ready.

**Research, learning and decisions**

- Official UK Creative Center search surfaced unrelated gaming/news-entertainment tags; detailed
  Trends require login. TikTok's 20 November discovery report supplies broad youth-interest/search
  context, not BookTok creator-format evidence. No varied-size 15-20 creator sample, audience
  language or community threads were accessible. No confidence, style, result-label or portfolio
  change. Pause platform writes and TikTok mutations under current policy/validation holds; no
  account or credential reconnection was attempted.

### Daily audit — 27 November 2026, 09:03 Europe/London

**Facebook**

- The read-only Meta identity/posts requests fail on DNS. There is no native Meta Business Suite
  connector in this run, so Planner, Content Library, the previous item's current status, metrics
  and Inbox are unknown. Last confirmed queue: zero on 17 November; the under-three-days warning
  remains unresolved. The local policy still disables writes and gives the routine Facebook budget
  zero. No replacement, retry, schedule, publish or reply occurred.

**TikTok**

- The read-only TikTok posts request fails on DNS. The only browser surface is a Zernio OAuth login
  route and was not advanced. Controlled ID `7667570006032387350` remains unresolved from the last
  native evidence; no attributable checkpoint or per-1,000 measure is valid. Preparation remains
  below three viable items; blocked assets and TK-012 are not ready.

**Research, learning and decisions**

- Official UK Creative Center search results are broad gaming/news-entertainment tags, not a
  BookTok signal; direct Trends details require login. No representative 15-20-post sample,
  comments, searches or audience wording was accessible. TikTok Next 2026 offers broad
  search/community context only. No hypothesis confidence, style, result label or portfolio mix
  change. Pause all platform writes and TikTok mutations under the current policy and unresolved
  validation gate; no account/credential reconnection was attempted.

### Delayed Monday seven-day review — 16-22 November 2026; performed 26 November, 22:06 Europe/London

**Facebook**

- Current native Planner, Content Library, published posts, insights and Inbox could not be read:
  the read-only Meta CLI identity/posts calls fail on DNS and no native UI connector is available.
  The last verified queue was zero on 17 November, not a current observation; at this late review
  the queue remains unverified and the under-three-days warning is not cleared. The 11 November
  post's 1 view/1 viewer and available zero interaction fields are not evidence for this review
  week. Reach, link clicks and watch time remain unavailable in the last confirmed row.
- The local policy still disables writes and sets the routine Facebook budget to zero. No
  replacement, schedule, retry or publish occurred. A queue gap is not evidence of audience
  rejection or a verified technical failure.

**TikTok**

- The read-only account/posts request fails on DNS and no native Studio surface is available. The
  last 17 November account-level totals are stale and not attributable to controlled ID
  `7667570006032387350`; there is no valid checkpoint or per-1,000 comparison for 16-22 November.
- The last documented preparation queue was below three viable items. Representation and
  production burden cannot be cleared: `cr-03`/`cr-04` need illustrated cuts and TK-012 remains
  unrendered/unscored with native duplicate and phone-size checks pending. Do not count them as
  ready.

**Learning and decisions**

- Repeat read-only reconciliation and evidence/quality work. Modify only after account, source,
  rights, asset and preflight checks become available. Pause Facebook writes under the local policy
  and all TikTok mutations under the unresolved controlled-post gate. No hypothesis confidence,
  style or result-label change. Keep the preparation proposal at 70/20/10 and publishing mix at
  60/20/15/5.
- Current comments/messages are unverified, not absent; no reply was sent and no sensitive item is
  known from this run.

### Daily audit — 17 November 2026, 10:10 Europe/London

**Facebook observation**

- Meta Business Suite confirms the active BookQuotes Page. Planner and Scheduled Library both show
  no scheduled posts; the latest of seven Published rows in the 18 October-17 November view is the
  11 November 12:30 photo post. It has 1 view/1 viewer and zero on available interaction fields;
  reach, link clicks and watch time are unavailable. No new item has appeared since 11 November,
  leaving the seven-day queue at zero. No technical failure is established.
- The local publishing policy still blocks social writes and gives routine Facebook writes a zero
  budget. No replacement or platform mutation was made. Treat the queue gap as urgent operational
  coverage, not evidence of audience rejection.

**TikTok observation**

- Studio account totals are 5 views in the last seven days, 0 profile views/likes/shares, comments
  unreported; none is attributable to controlled ID `7667570006032387350`, which is absent from
  inventory and unavailable at its public URL. No checkpoint or per-1,000 comparison is valid.
- Preparation remains below three viable items. `cr-03`/`cr-04` need illustrated cuts; TK-012 lacks
  rendered output, final quality score, phone-size review and native duplicate clearance. Do not
  count these as viable or raise format confidence.

**Learning and actions**

- Repeat read-only reconciliation and evidence/quality work. Keep Facebook scheduling paused under
  the current write gate; keep TikTok publishing and second-slot tests paused until the controlled
  post gate is resolved. No confidence, result label, style or editorial-mix change is warranted.
- Facebook Inbox Comments and Messenger, and TikTok Studio Latest Comments and Messages, show no
  comments or messages. No reply was sent; no sensitive community item is pending.

### Monday review — 16 November 2026, 09:05 Europe/London

**Facebook: latest available seven-day sample (5-11 November)**

- Native data for 9-15 November are unavailable. On 11 November, the prior seven published days
  contained seven primary items and one product-led item (14.3%). Visible reported view and
  interaction fields were zero; reach, link clicks and watch time were unavailable. Do not present
  this stale sample as the current week or infer a current publishing failure.
- Repeat reader-first, specific prompts once the BookQuotes identity, Planner/Library queue, assets,
  preflight and policy are verifiable. Modify only after current reconciliation. Pause publication
  while `writes_enabled=false` and the routine budget is zero. The last confirmed queue was zero on
  11 November; today's length is unknown and the queue warning remains active.

**TikTok: latest available seven-day account sample (reported 11 November)**

- The 9-15 November Studio window is unavailable. The previous dashboard reported 5 account-level
  views, zero profile views/likes/shares and comments unreported; these are not controlled-post
  results. ID `7667570006032387350` still lacks an attributable result in the last native evidence.
  No 24-hour/72-hour/seven-day checkpoint, per-1,000 measure or confidence change is valid.
- Repeat research, evidence and quality control. Modify TK-012 only after asset, phone-size,
  duplicate and score gates clear. Pause publishing, reconnection, the second slot and automated
  replies. Preparation remains below three viable items. Representation sample and production
  burden cannot be fully audited because TikTok creator posts are inaccessible; remaining clips
  need illustrated cuts, so do not manufacture queue volume.
- Proposed preparation portfolio remains 70% reader-fit recommendation, 20% reader culture/practice,
  10% reader-first product proof. The live 60/20/15/5 editorial mix remains unchanged. No style,
  result label or hypothesis confidence changed.

### Daily audit — 15 November 2026, 13:22 Europe/London

**Observation**

- Native-app discovery timed out with no apps; the TikTok browser tab is an OAuth/login route and
  was not advanced. Meta identity/posts and TikTok posts read-only CLI calls fail on DNS. Current
  Facebook queue, post and metric data are unavailable. The last native queue confirmation remains
  zero on 11 November, below three days; today's status is unknown, not a verified failure. Policy
  still blocks social writes and Facebook routine write budget is zero. No replacement, retry or
  schedule was attempted. Comments/messages and current metrics are unavailable; no reply was sent.
- TikTok account and post analytics are unavailable. The last native audit still has no attributable
  result for `7667570006032387350`; no 24-hour/72-hour/seven-day checkpoint or per-1,000 comparison
  is valid. The preparation queue remains below three viable items; TK-012 is draft-only.
- The official Creative Center GB search snapshot surfaced broad seasonal/entertainment tags, which
  were rejected as irrelevant to reading. The latest UK BookTok monthly chart located is the
  September snapshot published 26 October; it is not current creator-format evidence. TikTok video
  pages were robot-blocked, preventing a representative sample.

**Learning and actions**

- No hypothesis confidence or result label changed. No new format or style was adopted.
- Keep Facebook publication paused under current policy and inaccessible native reconciliation.
  Keep TikTok publishing, reconnect, second-slot tests and automated replies paused. Do not treat
  stale ContentBank records or the unrendered TK-012 draft as current viable queue items.

### Daily audit — 13 November 2026, 10:32 Europe/London

**Observation**

- CUA reports the Mac locked and no native apps available. Meta and TikTok read-only CLI requests
  both fail on DNS. The latest confirmed Facebook native queue remains zero from 11 November,
  below three days; today's Planner/Library status is unknown. No publishing failure is confirmed.
  The external policy still disables writes, blocks `social_publish` and gives Facebook a zero
  routine write budget, so no replacement, retry or schedule was attempted.
- Current Facebook metrics, comments and messages could not be read. Existing historical zeroes
  remain distinct from today's unavailable measures; no reply was sent.
- TikTok account/Studio data and community activity could not be refreshed. The 11 November audit
  still has no attributable result for `7667570006032387350`; no 24-hour/72-hour/seven-day
  checkpoint or per-1,000 comparison is valid. The last validated prep queue was below three viable
  items; new draft TK-012 is not yet production-ready and does not change that count.
- Official TikTok reporting identifies the September UK BookTok chart as combining retail data and
  TikTok engagement. Its genre/series observations support a reader-fit research lead, not a
  causal or creator-format claim.

**Learning and actions**

- No Facebook or TikTok hypothesis confidence changed. The TK-012 idea remains an unscored draft;
  a completed visual/phone-size review and a score of at least 75 are required before advancement.
- Repeat no publishing action. Modify only after native account/queue and policy reconciliation;
  keep TikTok reconnect, controlled-post conclusions and second-slot tests paused. Report the
  Facebook queue warning and TikTok viable-preparation shortfall.

### Daily audit — 12 November 2026, 09:25 Europe/London

**Observation**

- Facebook Planner, Scheduled Library, current post metrics and Inbox/Messenger could not be
  inspected in this run: the Mac surface reported locked, no Meta Planner tab was available, and
  read-only Graph access failed on DNS. The 11 November audit is the latest native evidence: no
  real items after 11 November and an empty Scheduled Library (last confirmed queue: zero, below
  three days). Do not claim today's status or a publishing failure. The external policy still
  blocks social writes with a zero routine budget; no replacement, retry or duplicate was made.
- TikTok Studio is not freshly accessible; the connected API read failed on DNS. The last 11
  November evidence says the controlled post lacks attributable analytics and the last validated
  prep queue is below three viable items (`cr-03`/`cr-04` fail frame decoding; no third cleared
  brief). No valid post checkpoint or per-1,000 comparison can be added. Comments/messages could
  not be reviewed; no reply was sent.
- TikTok's 8 October official newsroom report describes a commissioned, multi-market survey and
  Media Control bestseller data. It reports genre discovery/reading expansion but is not evidence
  for a specific creator format, current UK trend or BookQuotes result. Keep it as background only.

**Learning and actions**

- No Facebook or TikTok hypothesis confidence changed. Historical Facebook reported zeroes remain
  distinct from unavailable measures; today's platform measures are unavailable, not zero.
- Repeat none; modify only after native queue/account reconciliation and policy clearance; pause
  social writes, TikTok reconnect, controlled-post conclusions and second-slot tests. TikTok
  preparation remains below three viable items on the last validated count; do not manufacture a
  replacement from this market-level source.

### Daily audit — 11 November 2026, 15:32 Europe/London

**Observation**

- Facebook Published confirms 10 November text post `122122166019415831` and 11 November photo
  post `122122305279415831` each appeared once at 12:30 Europe/London. Both public permalinks are
  recorded in the publishing status/runbook. The 11 November Library metrics are reach unavailable,
  0 views, 0 viewers, 0 follows, 0 interactions, 0 likes/reactions, 0 comments, 0 shares, 0 saves,
  link clicks unavailable, watch time unavailable, average play time unavailable and 0 3-second
  views. The previous text item shows zero for reported engagement/view fields and unavailable
  reach, link-click and watch-time fields. Non-follower reach, profile visits and App Store signals
  are not exposed. Native Scheduled is empty; no actual Planner items follow 11 November. The
  external social-write policy is disabled, so no schedule/retry/replacement was attempted.
- Of the seven daily posts from 5-11 November, one (9 November collections/tags demonstration) is
  product-led: 1/7 = 14.3%, near the 15% prior. The 11 November book-pairing prompt is editorial,
  despite being a photo. This corrects no prior record; the 2-8 November 0/7 window was accurate
  for its own dates.
- TikTok Studio's Last 7 days aggregate is 5 views (+1), 0 profile views, 0 likes, comments
  unreported, 0 shares and $0 estimated rewards. The controlled ID `7667570006032387350` is
  “Video currently unavailable” at its public URL and lacks a current attributable analytics row.
  These aggregates cannot be assigned to the controlled post. API reads fail on DNS. No valid
  24-hour/72-hour/seven-day post checkpoint or per-1,000 comparison exists.

**Learning and actions**

- Facebook's reported zeros remain descriptive only; unavailable reach/click/watch measures are
  not zero. No H1-H5 confidence change is warranted. The 14.3% product-led share is on target; do
  not add a product-led post solely to correct the mix. The zero future queue remains a material
  operational gap under the external write lock.
- TikTok's target post remains unresolved, not a confirmed deletion or publishing failure. No
  confidence/result label changes. Repeat none, modify by resolving the Facebook write-policy
  approval/queue state and TikTok account/media evidence, and pause TikTok mutation and second-slot
  tests. Preparation remains below three viable items: `cr-03`/`cr-04` frame-decode blocked, no
  third cleared brief. No weak replacement was manufactured.

### Operational follow-up and Monday review — 9 November 2026, 09:38 Europe/London

**Observation**

- Facebook native Published still has the 8 November post `122121855219415831` once. For 2-8
  November, seven text posts show zero in the Library's reported view/viewer/follow/interaction
  fields. Reach is unavailable after 31 October; link clicks and watch time are unavailable.
  Planner and Scheduled Library show only one future item (10 November, 12:30, Public, not boosted),
  with today and 11-14 November blank. Graph reads fail on DNS, leaving earlier Graph-only rows
  unresolved. The local social-write policy is disabled and has a zero Facebook routine budget, so
  no replacement or retry was made. Inbox shows no comments or Messenger messages.
- TikTok Studio's 1-7 November aggregate is 3 views, 0 profile views/likes/shares, comments
  unreported and $0 rewards. Search labels `lincoln` and `outloer` each show 50% in the dashboard;
  no counts or controlled-post attribution are exposed. Controlled ID `7667570006032387350` returns
  “No results found” in Studio; the API is unavailable on DNS with no sync timestamp. Comments are
  empty. No content-level 24h/72h/7d checkpoint or per-1,000 comparison is valid.

**Seven-day learning review**

- Facebook: the seven-post window supplies repeated zeroes only for the Library's reported fields;
  unavailable reach and downstream measures cannot be treated as zero. This reinforces a
  distribution/reporting concern but does not isolate creative quality. Keep H1-H5 confidence
  unchanged. The one-item Facebook queue is below the three-day warning and the seven-day target.
  All seven published items are text prompts (0/7 app-led), below the approximately 15% content-mix
  target; after policy and native reconciliation clear, use one future eligible slot for a low-risk
  app demonstration.
- TikTok: account totals and search labels are not attributable to the controlled post. Keep all
  experiment results/confidence unchanged and retain the 70/20/10 planning portfolio (core reader
  discovery / reader culture / product-proof experiments) separately from the 60/20/15/5 TikTok
  editorial mix. Repeat none; modify by resolving Meta queue reconciliation, API access and media
  decoding; pause all TikTok publication and second-slot tests.

**Actions**

- Do not create Facebook content while the external policy disables writes; do not duplicate or
  retry Graph-only rows whose status is uncertain.
- Keep TikTok frozen until the controlled post is attributable exactly once with analytics and all
  native validation is complete. Preparation remains below three viable items (`cr-03`/`cr-04`
  frame decoding blocked, no third quality-cleared brief).

### Daily audit and Monday review — 9 November 2026, 05:43 Europe/London

**Observation**

- Facebook's 8 November post `122121855219415831` published once at 12:30 Europe/London
  ([live post](https://www.facebook.com/122107379391415831/posts/122121855219415831)). Content
  Library shows true zeros for views, viewers, follows, interactions, likes, comments, shares and
  saves. Reach is unavailable after Meta's 31 October metric change; link clicks and watch time are
  unavailable. The seven published items for 2-8 November are text-only and show zero for reported
  Library metrics. Non-follower reach, profile visits and attributable App Store outcomes were not
  exposed.
- Graph currently returns Public rows for 9, 10 and 11 November. The 9 November approved photo
  `122121867855415831` and 11 November photo `122122305279415831` are not visible in Meta Planner or
  native Scheduled. The 10 November text post `122122166019415831` is visible natively, Public and
  not boosted. Native scheduled coverage is one day, below the three-day alert. The 9 November
  Graph item is not proven failed or absent from delivery; no duplicate/retry/replacement was made
  while status is uncertain. The external Meta policy also has `writes_enabled=false` and a zero
  Facebook routine write budget. Facebook Inbox showed no comments; Messenger showed no messages.
- TikTok Studio shows the active `@bookquotes.app` account and 19 public posts, 0 drafts, newest 12
  September. The seven-day summary is 3 video views, 0 profile views, 0 likes, 0 shares, comments
  `--` (not reported), and $0 rewards. The connected API returns 20 records but the token expired at
  `2026-11-09T04:19:28.615Z`; it reports `reconnect_required`. Controlled ID
  `7667570006032387350` is absent, with no attributable analytics row or sync timestamp. Studio's
  latest-comments panel says “No comments yet”; inbox message content was not exposed. These
  account-level data are not controlled-post checkpoints.
- Official UK Creative Center search results show broad unrelated tags; the direct trends surface
  is login-gated. UK Studio Inspiration is mostly unrelated, with three fanfiction/reading-adjacent
  posts; public `#booktok` search returns “Page not available.” The requested 15-20 varied-account
  sample could not be assembled. No new style/evidence brief is supported; `cr-03`/`cr-04` remain
  frame-decode blocked and no third viable preparation item exists.

**Seven-day learning review**

- Facebook: seven comparable daily text prompts, each with zero reported views/viewers and zero
  reported interactions in the Library. Reach is not available; link-click/watch-time and
  non-follower/profile signals are unavailable. This confirms an operational distribution concern,
  but does not distinguish content quality from delivery or reporting and does not justify changing
  hypothesis confidence.
- TikTok: the only current seven-day figures are aggregate account totals (3 views; reported
  profile views, likes and shares zero; comments unreported). No post-level 24h/72h/7d checkpoint or
  per-1,000-view comparison is attributable. Keep every experiment status/confidence unchanged.
- Provisional 70/20/10 planning portfolio: 70% core reader discovery/recommendation, 20% reader
  culture and discussion, 10% product-proof or format experiments. For TikTok, retain its separate
  60/20/15/5 editorial mix once integrity and native validation holds clear. No distribution
  expansion or twice-daily test is supported.

**Actions**

- Preserve the three Graph schedule rows and request manual native reconciliation of 9 and 11
  November before adding or retrying anything. Do not bypass the active Meta policy lock.
- Keep TikTok publishing, second-slot testing and automated replies paused. Restore the authorized
  API connection and resolve target-ID attribution, integrity checks, frame decoding and the
  three-viable-item queue before any content mutation.

### Daily audit — 7 November 2026, 09:00 Europe/London

**Observation**

- Facebook Page BookQuotes (`1246405755221229`) confirms the 6 November item
  `122121633429415831` published once at 13:00 GMT
  ([live post](https://www.facebook.com/122107379391415831/posts/122121633429415831)). Native
  values were 0 views, follows, likes/reactions, comments, shares and saves. Viewers, interactions,
  reach, link clicks and watch time were unavailable. Today's item `122121633693415831` is present
  in Graph and native Library, scheduled Public for 13:00, text-only and not boosted.
- The Graph queue has five Public rows (7-11 November), but native Scheduled shows 7, 8 and 10
  only, and Planner shows 8 and 10 in the 8-14 November week. The 9 and 11 November photo rows
  disagree across surfaces; Graph has no 12/13 November items. Confirmed consecutive native daily
  coverage is only two days, so the queue is below the three-day alert and seven-day target. App-led
  share among Graph rows is 1/5 (20%), and two consecutive text prompts remain a variety weakness.
  No retry/replacement/duplicate was made because today's item exists and the discrepancy is not a
  verified publication failure. Comments inbox is empty; Messenger has no messages.
- TikTok account access is healthy for `@bookquotes.app` (20 connected records, 5 followers,
  analytics access; token valid through `2026-11-08T01:46:04.270Z`). The controlled ID is absent
  from current connected/native inventory, its public route is unavailable, and there is no
  attributable analytics row or sync timestamp. Studio's account-level totals (4 views, 0 profile
  views, 0 likes, 0 shares, comments unreported, $0 rewards) are not controlled-post results. The
  latest comments panel is empty. No TikTok action was taken.
- TikTok preparation remains below three viable items (`cr-03`/`cr-04` frame decoding blocked; no
  third validated brief). UK Creative Center signals are broad and unrelated. Ten UK Studio
  Inspiration posts were mostly outside the niche; no representative 15-20-post sample or new
  style evidence was available.

**Learning update**

- No Facebook or TikTok hypothesis confidence changed. Facebook's queue length/surface mismatch is
  an operational control issue, not a reason to publish through an unreconciled state. No new TikTok
  24-hour, 72-hour or seven-day post-level checkpoint or per-1,000-view rate is attributable; do not
  use account totals or infer zero for unavailable metrics.
- The scorecard generator was corrected and regenerated on 7 November. Its Facebook totals now mark
  all-null metrics unavailable, label mixed coverage partial rather than presenting it as a total,
  and distinguish missing reach from a true zero. The focused regression test covers both null and
  explicitly zero reach; historical source observations remain unchanged.

**Actions**

- Keep today's Facebook item unchanged; manually reconcile the 9/11 November native-vs-Graph rows
  before adding any posts. Do not create an extra post to fill a slot until that duplicate risk is
  resolved.
- Keep TikTok mutations and automatic replies on hold pending current controlled-ID publication and
  attributable analytics evidence plus resolution of integrity gates. Continue media recovery and
  research without manufacturing content.

### Daily audit — 6 November 2026, 09:00 Europe/London

**Observation**

- Facebook's 5 November post `122121462009415831` is confirmed published once at
  `2026-11-05T13:00:03+0000` ([live post](https://www.facebook.com/122107379391415831/posts/122121462009415831)).
  Native Content Library showed true zeros for views, viewers, follows, interactions, likes,
  comments, shares and saves. Reach is unavailable from 31 October onward; link clicks and watch
  time are unavailable. Today's post is still scheduled Public for 13:00 Europe/London. Graph
  exposes six Public rows for 6-11 November, but native Planner/Library expose four dates (6, 7, 8,
  10); the 9 and 11 November photo rows do not reconcile, and 12 November is missing from Graph.
  Do not treat the native gap as proof of a failed post. No duplicate or schedule mutation was made.
  App-led share among the six existing Graph rows is 1/6 (16.7%); the seventh daily slot is missing.
  6-8 November are three consecutive text prompts. Queue is below the seven-day target and variety
  is weak.
- Meta Inbox/comment surfaces have no readable thread text. TikTok account-level Studio metrics for
  the last seven days are 4 video views, 0 profile views, 0 likes, 0 shares, comments `--` (not
  reported), and $0 rewards. These are account-level observations and are not attributable to the
  controlled ID. The connected inventory still has 20 records, latest 12 September; the controlled
  ID is absent from API and Studio search, and no analytics sync timestamp or attributable row is
  available. Studio's latest-comments panel says “No comments yet.”
- Current UK trend indicators are unrelated broad hashtags; Studio Inspiration is mostly outside
  BookQuotes' niche. A HistoryExtra history clip is only adjacent context and lacks sufficient
  linked detail. The intended 15-20-post sample could not be assembled. Two preparation assets fail
  frame decoding and no third validated brief exists. No rights/evidence-ready TikTok brief or new
  style signal was identified.

**Decision**

- Keep the existing Facebook item scheduled; do not retry, cancel, or duplicate while Graph and
  native Meta surfaces disagree. Escalate the missing 9/11 November rows for native reconciliation;
  rebuild the incomplete seven-day queue only after the discrepancy is understood. Record the
  publishing-control gap, not a confirmed publication failure. No Facebook performance hypothesis
  changes are warranted.
- Keep TikTok upload, scheduling, edits, deletion, replies, and second-slot tests on hold until the
  controlled ID is evidenced once with attributable analytics and remaining integrity gates pass.
  Continue media recovery and research; do not manufacture a third queue item. No TikTok experiment
  checkpoint or hypothesis confidence change is warranted. No community reply was sent.

### Daily audit — 5 November 2026, 09:11 Europe/London

**Observation**

- Facebook's 4 November post `122121333921415831` is confirmed published once at
  `2026-11-04T13:00:08+0000` ([live post](https://www.facebook.com/122107379391415831/posts/122121333921415831)).
  The native Content Library showed true zeros for views, viewers, follows, interactions, likes,
  comments, shares and saves. Reach is unavailable from 31 October onward (Meta labels Viewers the
  primary metric); link clicks and watch-time fields were also unavailable. Do not treat missing
  fields as zero. The Graph post/comment/insights reads failed (`#12`, `#10`, `#100`), so the native
  table is the only available metric source for this item. No App Store outcome is attributable to
  this no-link prompt; the latest recorded App Store snapshot (17 August) still marks downloads and
  first-time downloads Not available.
- The rolling 5-11 November Facebook queue has seven rows in the read-only Graph edge, all Page-authored
  and Public. The approved original `bq14-08` typography prompt was scheduled once for 11 November
  12:30 and read back as a Public photo (`122122305279415831`). Yet Planner shows a blank 11 November
  slot and Content Library lists only five text rows; the earlier 9 November photo is missing there
  too. This is a native reconciliation failure, not proof of failed publishing. No retry, cancellation
  or duplicate was attempted because the API and native views disagree. Four consecutive text posts
  remain in the 5-8 November run; app-led output remains 1/7 (14.3%).
- Meta Inbox and Facebook-comments views exposed no readable thread text. No reply was made, and no
  sentiment is inferred. TikTok is accessible as `@bookquotes.app` with 20 records, 5 followers and
  analytics; token status is healthy through `2026-11-05T22:10:02.264Z`. Controlled ID
  `7667570006032387350` remains absent and has no attributable analytics. Latest connected public row
  remains 12 September `Gladwell` (3 views/reach, 1 save, 0 shares/comments), outside the review
  window. Account Check and comment/message text remain unavailable; no TikTok mutation/reply was
  made.
- TikTok queue remains below three viable items: `cr-03` and `cr-04` fail frame decode, with no third
  validated brief. The current UK Creative Center is login/dynamic-shell only; four varied-size
  creator profile attempts yielded no readable posts, so a 15-20-post sample and new style evidence
  are unavailable. Platform-level reading-discovery reporting is contextual only.

**Decision**

- Keep Facebook at one primary post a day and app-led output near 15%. Treat the seven Graph rows as
  scheduled but not fully reconciled; do not retry or alter the two photo IDs until Meta's native
  Planner/Content Library state is manually reconciled. Record the publishing-control discrepancy as
  an operational failure. No hypothesis confidence changes: this one native measurement row and the
  missing native schedule rows are not a like-for-like performance result.
- Keep TikTok publishing and all other mutation on hold until the controlled ID is evidenced once
  with attributable analytics and the remaining native metadata/integrity gates pass. Keep the second
  slot and automatic replies paused. Continue media recovery and research; do not manufacture a third
  queue item. No TikTok checkpoint or confidence change is due.

### Daily audit — 4 November 2026, 09:05 Europe/London

**Observation**

- Facebook's 3 November text post `122121333891415831` is confirmed published once at
  `2026-11-03T13:00:31+0000`:
  [live post](https://www.facebook.com/122107379391415831/posts/122121333891415831). This is an
  editorial miss: its reading-note topic repeated the 7 October topic flagged the previous day.
  The local `writes_enabled=false` lock prevented correction or cancellation before it went live.
  Views, reach, non-follower reach, comments, shares, saves, clicks, profile visits, follows and
  App Store signals are Not available: post/comments reads return `#12`; insights return `#100`.
  Metrics remain null, not zero. `growth_scorecard.py` validated the ledger but converted the
  all-null aggregate to zero and labeled unavailable rows as insufficient distribution; its
  generated output was corrected to Not available and should remain corrected until the generator's
  null handling is repaired.
- Meta's live scheduled edge confirms seven Page-authored items for 4-10 November, all
  `privacy.value=EVERYONE` (Public). Today's 4 November item remains scheduled for 13:00 GMT. The
  new text-only prompt `122122166019415831` is scheduled once for 10 November at 12:30 GMT and
  read back as Public. The approved `bq14-13` photo remains on 9 November, giving 1/7 app-led
  output (14.3%). The 4-8 November sequence is still five consecutive text posts; no existing
  items were changed under the local edit lock.
- TikTok account access is healthy for `@bookquotes.app` (20 API records, 5 followers, analytics
  access; token valid through `2026-11-04T21:10:06.573Z`). Controlled ID `7667570006032387350`
  remains absent from the connected inventory and has no attributable analytics, so activation
  remains unproven and no TikTok mutation occurred. The latest public post remains the 12 September
  `Gladwell` item (3 views, reach 3, 1 save, 0 shares/comments), outside the seven-day review
  window. Native Account Check and comment/message text are unavailable; no replies were sent.
- The TikTok preparation queue remains below three viable items because `cr-03` and `cr-04` video
  frames still fail decoding and there is no third validated brief. UK Creative Center data remains
  login-gated. Three creator profile links across small/medium account sizes failed to return
  readable posts; the 15-20-post sample was not accessible. Current official/industry reporting
  was logged as context only. No 24-hour, 72-hour or seven-day TikTok checkpoint is due.

**Decision**

- Keep Facebook at one primary post per day and approximately 15% app-led. The seven-day queue is
  restored for 4-10 November, but the consecutive-text run and published duplicate remain visible
  operational issues; arrange safe update/cancel capability before attempting to correct future
  rows. Do not alter hypothesis confidence without available performance data.
- Keep TikTok publishing, second-slot expansion and automatic replies on hold until the controlled
  post has attributable analytics and all integrity, native metadata and evidence gates clear.
  Continue media recovery and research; do not promote the unverified videos or fabricate a third
  queue item.

### Daily audit — 3 November 2026, 09:00 Europe/London

**Observation**

- Facebook's 2 November text prompt `122121072519415831` is confirmed published once at
  `2026-11-02T13:00:03+0000`:
  [live post](https://www.facebook.com/122107379391415831/posts/122121072519415831). Its views, reach,
  non-follower reach, comments, shares, saves, clicks, profile visits, follows and App Store signals
  are Not available: post `get` returns `#12` and insights return `#100` invalid metric. Comment text
  remains unavailable (`#10`), so no reply was sent and no sentiment inference is possible.
- The live Facebook queue has seven daily Page-authored items for 3-9 November. Today's
  `122121333891415831` remains due at 13:00 GMT but repeats the 7 October reading-note topic. The
  local Meta edit path is blocked by `writes_enabled=false`; no correction, cancellation or duplicate
  replacement was made. In addition, 3-8 November are six consecutive text-only prompts; the approved
  `bq14-13` app-led photo on 9 November is the only visual/app-led slot (1/7, 14.3%). The queue count
  is full, but topic/format variety is not. The read API does not expose explicit per-post audience
  visibility.
- TikTok account access is healthy for `@bookquotes.app` (20 returned records, 5 followers, analytics
  access; token valid through `2026-11-03T19:47:26.637Z`). The controlled 28 July ID
  `7667570006032387350` is not present in the connected inventory. Prior native Studio evidence says
  it appeared once as Public, but attributable analytics remain unavailable, so no new activation or
  clearance follows. The latest API row is the 12 September `Gladwell` post (3 views, reach 3, 1 save,
  0 shares/comments), retained as an old integrity observation rather than current creative evidence.
- TikTok native Account Check and comment/message text are not available; the failed Creator Inbox
  request remains unresolved. No new 24-hour, 72-hour or seven-day checkpoint is due, and no
  per-1,000-view comparison or hypothesis confidence change is warranted.
- The UK Creative Center still exposes no usable trend ranking (login shell/501), and a representative
  15-20-post creator sample could not be read. Existing `cr-03` and `cr-04` videos fail frame decoding
  at sampled points, so their full phone-size/muted preflight remains blocked and the preparation
  queue is below three viable items. Two contextual external signals were recorded without changing
  the slate or style catalogue.

**Decision**

- Facebook cadence and queue remain; the 3 November duplicate needs manual correction or cancellation
  in Meta Planner before the scheduled time. The 3-8 November text-format run also needs manual
  attention to restore format variety. No automatic edit is permitted by the current local policy.
- Keep TikTok upload, scheduling, editing, deletion, second-slot testing and replies paused until the
  integrity, native metadata, evidence and preparation gates clear.
- Do not revise H1-H5 or TikTok experiment confidence; current audience metrics are either unavailable
  or not comparable clean executions.

**Next actions**

- User: correct or cancel the 3 November duplicate before 13:00 GMT and consider varying the
  consecutive text-only formats in the 4-8 November queue.
- Automation: verify today's Facebook status after the due slot, preserve unavailable metrics as null,
  extend the queue on the next daily run and continue TikTok research/quality control without mutation.

### Daily audit — 2 November 2026, 09:49 Europe/London

**Observation**

- The direct Facebook scheduled edge still contains exactly eight one-per-day Page-authored rows for
  2-9 November. The 1 November item remains confirmed published once; today's 2 November item is
  scheduled for 13:00 GMT and is not yet due. The approved `bq14-13` card remains the only app-led
  item in the bridge queue (1/8, 12.5%); its approved asset hash was rechecked. The 3 November
  reading-note prompt remains a duplicate topic and requires manual correction or cancellation.
- Facebook comments remain unavailable (`#10`) and insights remain unavailable (invalid query); do
  not interpret unavailable reach, views, comments, shares, saves, clicks or follows as zero.
  Instagram's latest media comments read returned an empty list. No reply or platform mutation was
  made.
- TikTok account and analytics access remain available with 20 records, 5 followers and a healthy
  token expiring at `2026-11-02T18:32:49.325Z`. No new public row or attributable analytics entry
  appeared. Native Account Check and comment/message text remain unavailable; all mutation holds stay
  active. The preparation queue remains below three viable items and no weak replacement was made.
- The official UK Creative Center read remains login-gated, and no current 15-20-post sample or new
  style evidence was available. No hypothesis confidence changed.

**Decision**

- Keep the Facebook cadence and the read-back queue unchanged; user action is still required for the
  3 November duplicate because the safe edit/delete path is unavailable.
- Keep TikTok paused for upload, scheduling, editing, deletion, second-slot tests and automatic
  replies until publishing-integrity, duplicate, metadata, evidence and preparation gates clear.

**Next actions**

- User: correct or cancel the 3 November Facebook duplicate in Meta Planner.
- Automation: verify the 2 November Facebook publication after the 13:00 slot and continue recording
  unavailable metrics as null; continue TikTok research and quality control without mutation.

### Monday review — 2 November 2026, 05:39 Europe/London

**Observation**

- Facebook's 26 October-1 November window contains seven confirmed daily text prompts. No post-level
  insight values are available: the current insights request returns `#100` invalid metric and the
  legacy post read returns `#12`. The comments edge returns `#10` because the connected app lacks
  `pages_read_user_content` or Page Public Content Access. Do not interpret unavailable comments,
  reach, views, shares, saves, link clicks or follows as zero.
- The upcoming Facebook queue contains one primary item per day for 2-9 November. The eight-day bridge
  includes one previously approved app-led `bq14-13` typography card on 9 November (1/8, 12.5%),
  within the intended ~15% mix; all other scheduled items are reader prompts. The 3 November note
  prompt still duplicates the 7 October reading-note topic and requires manual correction or
  cancellation; the safe edit/delete path is disabled.
- TikTok account read is healthy and analytics-accessible (5 followers; 20 API post records; token
  expiry `2026-11-02T18:32:49.325Z`). No new public TikTok post appeared in the review window. The
  latest public post is dated 12 September (3 views, 3 reach, 1 save), outside this review window and
  retained only as an integrity observation. Native Account Check and comment/message text are not
  available through the connected surface.
- UK Creative Center returned a 501 when loading its hashtag list; direct TikTok creator pages were
  blocked. No representative 15-20-post sample was available. The existing annual TikTok Next signal
  is already captured in the style catalogue; no new creative pattern was established.

**Decision**

- Repeat the reader-first, specific-question Facebook baseline, while retaining varied topics and
  avoiding the flagged 3 November duplicate. The approved product card is placed on 9 November to
  restore the planned app-led share without adding a second item to any day.
- No Facebook or TikTok performance hypothesis changed; current metric access cannot support a
  like-for-like result. TikTok's next post portfolio remains a proposal of 70% reader-fit
  recommendations, 20% reader identity/culture/rituals and 10% reader-value-first product proof,
  applied only after all active account, metadata, duplicate and evidence holds clear.
- TikTok remains paused for upload, scheduling, editing, deletion, second-slot tests and automated
  replies. The prep queue is below three viable items: `cr-03`/`cr-04` need full phone-size/frame
  quality preflight despite existing renders; there is no third validated item. Do not fill the gap
  with weak replacements.

**Next actions**

- User: correct or cancel the 3 November Facebook duplicate in Meta Planner; this connection exposes
  no safe edit/delete path.
- Automation: recheck Facebook publication and metrics after the daily slot; keep unavailable fields
  null. Continue TikTok research and only promote a Reel after full production QC and native gates.

### Daily audit — 2 November 2026, 05:39 Europe/London

- Facebook: 1 November prompt confirmed live once at 13:00:10 GMT. Today's 2 November prompt is
  scheduled for 13:00 GMT. The direct schedule edge confirms rows for 2-9 November; the 8 November
  prompt is the original text-only reading-feature question, and the 9 November card is the previously
  approved product-led graphic. The latter's CLI response lacked a read-back, but the direct edge
  confirmed it exactly once, so no retry was made.
- Facebook: no current comment text was available; permissions error `#10`. Insights remain null;
  latest Instagram comments were empty. No message or reply action was available or made.
- TikTok: account active with 20 records and analytics access; token healthy through 18:32:49Z.
  No new post or comments/message text surfaced. No TikTok mutation or reply was made.
- UK Creative Center's current GB trends surface returned a 501 and direct TikTok creator profiles
  were blocked from this read. No 15-20 post sample or new evidence/style change was recorded.

### 31 October 2026, 09:07 Europe/London

**Observation**

- Facebook confirms the 31 October prompt `122120791377415831` published once at Graph
  `created_time=2026-10-31T12:00:01+0000`; its permalink is
  `https://www.facebook.com/122107379391415831/posts/122120791377415831`. The direct scheduled edge
  contains exactly seven future Public text-only rows for 1-7 November. Two distinct prompts were
  preflighted, approved, scheduled and read back for 6 November (`122121633429415831`) and 7 November
  (`122121633693415831`), both at 13:00 Europe/London. The 3 November row still overlaps the 7 October
  reading-note topic and requires manual correction or cancellation before publication because the
  configured update path is disabled. Facebook post-level insights and latest-post comments remain Not
  available because both Graph reads return HTTP 400 (`#12`, singular statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August; no Instagram write or reply was
  made. No new sensitive or ambiguous audience response was exposed.
- TikTok is active as `@bookquotes.app` with 20 post records returned, 5 followers and analytics access.
  Token health is `ok`, with reconnect flags false and expiry at `2026-10-31T17:25:17.352Z`. No new
  public row or attributable analytics entry appeared. The latest public row remains the 12 September
  Gladwell item (3 views, 3 reach, 1 save), an integrity observation rather than a clean creative result.
  The preparation queue remains below three viable items because `cr-03` and `cr-04` need illustrated cuts.

**Decision**

- Repeat the verified Facebook baseline and keep seven future days queued. Retain the 6 and 7 November
  prompts. Request manual correction or cancellation of the 3 November duplicate-topic row before
  publication; do not use an unverified workaround. Continue treating Facebook metrics as unavailable,
  not zero. Keep TikTok mutation, the second slot and automatic replies paused until the remaining holds
  clear. No hypothesis confidence or result label changed.

### 30 October 2026, 08:58 Europe/London

**Observation**

- Facebook read-back confirms the 29 October prompt `122120437803415831` published once. Graph
  `created_time` is `2026-10-29T12:00:30+0000` and the Page permalink is
  `https://www.facebook.com/122107379391415831/posts/122120437803415831`. One distinct original text
  prompt was preflighted, approved, scheduled and read back for 5 November as
  `122121462009415831`. The direct scheduled edge contains exactly seven future Public text-only
  rows for 30 October-5 November. A post-schedule audit confirms the 3 November hook overlaps the
  7 October reading-note prompt; the row requires manual correction or cancellation before
  publication because the configured update path is disabled. Pre-existing 30-31 October rows are
  scheduled at 12:00 UTC (12:00 GMT), 30 minutes earlier than the normal 12:30 text slot; no safe
  reschedule route is available. Facebook post-level insights and latest-post comments remain Not
  available because both Graph reads return HTTP 400 (`#12`, singular statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August; latest media comments
  returned an empty list and no Instagram write or reply was made.
- TikTok is active as `@bookquotes.app` with 20 post records returned, 5 followers and analytics
  access. Token health is `ok`, with reconnect flags false and expiry at
  `2026-10-30T17:26:12.583Z`. No new public row or attributable analytics entry appeared. The latest
  public row remains the 12 September Gladwell item (3 views, 3 reach, 1 save), an integrity
  observation rather than a clean creative result. The preparation queue remains below three viable
  items because `cr-03` and `cr-04` need illustrated cuts.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven future days. Retain the 5 November
  reader prompt and ask for manual correction or cancellation of the 3 November duplicate-topic row
  before publication; the configured edit path is disabled. Note the 30-31 October local-time offset
  for future scheduling. Pause TikTok mutation, the second slot and automatic replies until the
  remaining publishing-integrity, duplicate, native metadata and evidence holds clear. The official
  Creative Centre route is login-gated and creator profiles provided no readable sample; no new UK
  trend signal or style evidence was recorded. No hypothesis confidence or result label changed.

### 29 October 2026, 09:01 Europe/London

**Observation**

- Facebook read-back confirms the 28 October prompt `122120300115415831` published once. Graph
  `created_time` is `2026-10-28T12:00:02+0000` and the Page permalink is
  `https://www.facebook.com/122107379391415831/posts/122120300115415831`. Two distinct original text
  prompts were approved, scheduled and read back for 3 and 4 November:
  `122121333891415831` and `122121333921415831`. The direct scheduled edge contains exactly seven
  future Public text-only rows for 29 October-4 November. A post-schedule preflight audit identified
  that the 3 November hook overlaps the 7 October reading-note prompt; the row requires manual
  correction or cancellation before publication because the configured update path is disabled. The
  pre-existing 29-31 rows are returned at 12:00 UTC after the UK clock change; no reschedule mutation
  was attempted because the CLI has no safe edit/delete path. Facebook post-level insights and
  latest-post comments remain Not available because both Graph reads return HTTP 400 (`#12`, singular
  statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August; the latest media comments read
  returned an empty list and no Instagram write or reply was made.
- TikTok remains active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access.
  The token expires at `2026-10-29T14:33:41.900Z` and reports `reconnect_required=true`,
  `needs_reconnection=false`, `status=expiring_soon` and approximately 5.5 hours remaining. An OAuth
  flow was opened in Brave but still needs the user to complete authorization. No new public row or
  attributable analytics entry appeared. The latest public row remains the 12 September Gladwell item
  (3 views, 3 reach, 1 save), an integrity observation rather than a clean creative result. The
  preparation queue is below three viable items because `cr-03` and `cr-04` need illustrated cuts.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven future days. Retain the 4 November
  reader prompt and ask for manual correction or cancellation of the 3 November duplicate-topic row
  before publication; the existing preflight gates remain mandatory. Pause TikTok mutation, the second
  slot and automatic replies until the user completes reconnect and
  the remaining publishing-integrity, duplicate, native metadata and evidence holds clear. The
  official Creative Centre route is login-gated and exposed no usable current UK sample. No hypothesis
  confidence or result label changed.

### 27 October 2026, 09:15 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms the 26 October prompt `122119976613415831` published once. Graph
  `created_time` is `2026-10-26T12:00:06+0000` and the Page permalink is
  `https://www.facebook.com/122107379391415831/posts/122119976613415831`. The direct
  `scheduled_posts` edge contains exactly seven future Public text-only rows for 27 October-2
  November; the queue extension created `122121072519415831` for 2 November at 13:00 Europe/London.
  The pre-existing 27-31 rows are returned at 12:00 UTC after the UK clock change; no reschedule
  mutation was attempted because the CLI has no safe edit/delete path. Facebook post insights and
  latest-post comments remain Not available because both Graph reads return HTTP 400 (`#12`, singular
  statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August. The latest media comments
  read returned an empty list; no Instagram write or automatic reply was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  account read reports token `expires_at=2026-10-27T11:14:06.569Z`, `reconnect_required=true`,
  `needs_reconnection=false`, `status=expiring_soon` and approximately 1.46 hours remaining. No
  new public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven days. Modify only through the
  distinct reader prompt scheduled for 2 November and the existing preflight gates. Pause TikTok
  mutation, the second slot and automatic replies until reconnect and the remaining integrity,
  duplicate, native metadata and evidence holds clear. The official Creative Centre route is
  login-gated and exposed no usable current UK sample; the preparation queue is below three viable
  items because `cr-03` and `cr-04` need illustrated cuts. No hypothesis confidence or result label
  changed.

### 26 October 2026, 09:03 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119828977415831` published once. Graph read-back shows
  `created_time=2026-10-25T12:00:18+0000` and the Page permalink is
  `https://www.facebook.com/122107379391415831/posts/122119828977415831`. The seven-day scheduled
  edge contains exactly seven future Public text-only rows for 26 October-1 November; the queue
  extension created `122120952153415831` for 1 November at 13:00 Europe/London. No duplicate copy was
  found. The pre-existing 26-31 rows are returned at 12:00 UTC after the UK clock change; no
  reschedule mutation was attempted because the CLI has no safe edit/delete path. Facebook post
  insights and latest-post comments remain Not available because both Graph reads return HTTP 400
  (`#12`, singular statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August. The latest media comments
  read returned an empty list; no Instagram write or automatic reply was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  account read reports token `expires_at=2026-10-25T10:11:23.478Z`, `reconnect_required=true` with
  `status=expiring_soon`. No new public row or attributable analytics entry appeared. The latest
  public row is the 12 September Gladwell item with 3 views, 3 reach and 1 save; this remains an
  integrity observation, not a clean creative result. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven days. Modify only through distinct
  reader prompts and the existing preflight gates. Pause TikTok mutation, the second slot and
  automatic replies until reconnect and the remaining integrity, duplicate, native metadata and
  evidence holds clear. The official Creative Centre trends route remains login-gated; the preparation
  queue is below three viable items because `cr-03` and `cr-04` need illustrated cuts. No hypothesis
  confidence or result label changed.

### 25 October 2026, 09:02 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119674267415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 25-31 October;
  the queue extension created `122120791377415831` for 31 October at 13:00. The approved scheduling
  call timed out with a network read error, but the direct edge confirmed the row and no retry was
  issued because duplicate creation was unsafe. No duplicate copy was found. Facebook post insights
  and latest-post comments remain Not available because both Graph reads return HTTP 400 (`#12`,
  singular statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August. The latest media comments
  read returned an empty list; no Instagram write or automatic reply was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token expires at `2026-10-25T10:11:23.478Z` and the account read reports `reconnect_required=true`
  with `status=expiring_soon`. No new public row or attributable analytics entry appeared. The latest
  public row is the 12 September Gladwell item with 3 views, 3 reach and 1 save; this remains an
  integrity observation, not a clean creative result. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven days. Modify only through distinct
  reader prompts and the existing preflight gates. Pause TikTok mutation, the second slot and
  automatic replies until reconnect and the remaining integrity, duplicate, native metadata and
  evidence holds clear. The official Creative Centre trends route remains login-gated; the preparation
  queue is below three viable items because `cr-03` and `cr-04` need illustrated cuts. No hypothesis
  confidence or result label changed.

### 24 October 2026, 09:06 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119550679415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 24-30 October;
  the queue extension created `122120616441415831` for 30 October at 13:00. No duplicate copy was
  found. Facebook post insights and latest-post comments remain Not available because both Graph reads
  return HTTP 400 (`#12`, singular statuses API deprecated).
- Instagram remains at 19 media rows with latest publication 30 August. The latest media comments
  read returned an empty list; no Instagram write or automatic reply was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token expires at `2026-10-24T09:14:20.038Z` and the account read reports `reconnect_required=true`
  with `status=expiring_soon`. No new public row or attributable analytics entry appeared. The latest
  public row is the 12 September Gladwell item with 3 views, 3 reach and 1 save; this remains an
  integrity observation, not a clean creative result. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat the verified Facebook baseline and keep the queue at seven days. Modify only through distinct
  reader prompts and the existing preflight gates. Pause TikTok mutation, the second slot and
  automatic replies until reconnect and the remaining integrity, duplicate, native metadata and
  evidence holds clear. The official Creative Centre trends route remains login-gated; the preparation
  queue is below three viable items because `cr-03` and `cr-04` need illustrated cuts. No hypothesis
  confidence or result label changed.

### 23 October 2026, 09:03 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119419057415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 23-29 October;
  the queue extension created `122120437803415831` for 29 October at 13:00. The approved scheduling
  call initially timed out, but the direct edge read confirmed the row and no retry was issued because
  duplicate creation was unsafe. No duplicate copy was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19
  media rows with latest publication 30 August; the latest media comments read returned an empty
  list, and no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token expires at `2026-10-23T08:18:07.294Z` and the account read reports `reconnect_required=true`.
  No new public row or attributable analytics entry appeared. The latest public row is the 12
  September Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation,
  not a clean creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains
  failed. No sensitive replies or searchable audience language were exposed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline, direct scheduled-edge read-back, and
  distinct reader-practice prompts; continue TikTok research, briefing and quality-control work.
- Modify: reconnect TikTok before any future mutation, keep consecutive topics and openings distinct,
  and prepare three evidence-cleared future briefs without re-uploading already-live or held rows.
- Pause: TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed. Facebook distribution metrics and comments remain
  unavailable, and there is still no clean TikTok comparison.

### 22 October 2026, 09:03 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119270005415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 22-28 October;
  the queue extension created `122120300115415831` for 28 October at 13:00 and the direct edge read
  confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19
  media rows with latest publication 30 August; the latest media comments read returned an empty
  list, and no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-23T08:18:07.294Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed. No
  sensitive replies or searchable audience language were exposed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline, direct scheduled-edge read-back, and
  distinct reader-practice prompts; continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and openings distinct and prepare three evidence-cleared future
  TikTok briefs; do not re-upload already-live or held category rows.
- Pause: TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed. Facebook distribution metrics and comments remain
  unavailable, and there is still no clean TikTok comparison.

### 21 October 2026, 09:01 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122119132413415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 21-27 October;
  the queue extension created `122120146329415831` for 27 October at 13:00 and the direct edge read
  confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19
  media rows with latest publication 30 August; the latest media comments read returned an empty
  list, and no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-22T06:55:53.007Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed. No
  sensitive replies or searchable audience language were exposed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline, direct scheduled-edge read-back, and
  distinct reader-practice prompts; continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and openings distinct and prepare three evidence-cleared future
  TikTok briefs; do not re-upload already-live or held category rows.
- Pause: TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed. Facebook distribution metrics and comments remain
  unavailable, and there is still no clean TikTok comparison.

### 20 October 2026, 09:00 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118994731415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 20-26 October;
  the queue extension created `122119976613415831` for 26 October at 13:00 and the direct edge read
  confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19
  media rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-21T06:57:02.421Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline, direct scheduled-edge read-back, and
  distinct reader-practice prompts; continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and openings distinct and use the additional time to prepare three
  evidence-cleared future TikTok briefs; do not re-upload already-live or held category rows.
- Pause: TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed. Facebook distribution metrics and comments remain
  unavailable, and there is still no clean TikTok comparison.

### 19 October 2026, 09:01 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118824007415831` published once at 13:00 Europe/London. The
  seven-day scheduled edge contains exactly seven future Public text-only rows for 19-25 October;
  the queue extension created `122119828977415831` for 25 October at 13:00 and the direct edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19
  media rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-20T04:50:21.753Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Monday review and decision**

- Facebook repeat: the verified 13:00 reader-first baseline and direct scheduled-edge read-back.
  Modify: keep consecutive topics, hooks and formats distinct, maintain the seven-day queue, and
  consider one visual/Reel only after rights, phone-sized visual and preflight gates pass. Pause extra
  primary volume while distribution metrics remain unavailable.
- TikTok repeat: research, briefing and quality-control work. Modify only after single-writer,
  duplicate, native metadata and evidence reconciliation. Pause upload, schedule, edit, delete,
  re-upload, second-slot testing and automatic replies. The next preparation portfolio remains 70%
  reader-fit recommendations, 20% reader identity/culture/rituals and 10% reader-value-first product
  proof; no consecutive product-led or sci-fi items. The preparation queue is below the required three
  viable items: no release-ready future brief is available; `cr-03` and `cr-04` need illustrated cuts,
  and the other current rows must not be re-uploaded. Do not manufacture weak content.
- Confidence: no hypothesis or result label changed. There is still no clean TikTok comparison and no
  usable Facebook distribution metric; integrity-only observations are not treated as creative wins.

### 18 October 2026, 09:15 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118635049415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 18-24 October; the
  queue extension created `122119674267415831` for 24 October at 13:00 and the direct scheduled-edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19 media
  rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-19T04:37:28.149Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct, maintain the seven-day queue, and continue
  token-health checks before any future TikTok decision. The current Creative Centre trends route is
  login-gated, so no new external pattern was promoted into the catalogue.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 17 October 2026, 09:09 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118468735415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 17-23 October; the
  queue extension created `122119550679415831` for 23 October at 13:00 and the direct scheduled-edge
  read confirmed it once after a transient page-token error. No duplicate copy or uncertain-response
  retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19 media
  rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-18T04:31:59.206Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct, maintain the seven-day queue, and continue
  token-health checks before any future TikTok decision. The current Creative Centre trends route is
  login-gated, so no new external pattern was promoted into the catalogue.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 16 October 2026, 09:02 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118285837415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 16-22 October; the
  queue extension created `122119419057415831` for 22 October at 13:00 and the direct scheduled-edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19 media
  rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-17T03:23:41.580Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct, maintain the seven-day queue, and continue
  token-health checks before any future TikTok decision. The current Creative Centre trends route is
  login-gated, so no new external pattern was promoted into the catalogue.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 15 October 2026, 09:00 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118285813415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 15-21 October; the
  queue extension created `122119270005415831` for 21 October at 13:00 and the direct scheduled-edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights and the latest-post comments read remain Not available because both
  Graph reads return HTTP 400 (`#12`, singular statuses API deprecated). Instagram remains at 19 media
  rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-16T02:12:56.749Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The latest public row is the 12 September
  Gladwell item with 3 views, 3 reach and 1 save; this remains an integrity observation, not a clean
  creative result. The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct, maintain the seven-day queue, and continue
  token-health checks before any future TikTok decision. The current Creative Centre trends route is
  login-gated, so no new external pattern was promoted into the catalogue.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 14 October 2026, 09:04 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118285789415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 14-20 October; the
  queue extension created `122119132413415831` for 20 October at 13:00 and the direct scheduled-edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights remain Not available because the Graph post-insights read returns
  HTTP 400; Page comments remain unreadable because the required permission is unavailable. Instagram
  remains at 19 media rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-15T00:06:28.132Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. Existing visible rows remain integrity
  observations, not clean creative results. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct, maintain the seven-day queue, and refresh
  token health before any future TikTok decision.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 13 October 2026, 09:00 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118285741415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 13-19 October; the
  queue extension created `122118994731415831` for 19 October at 13:00 and the direct scheduled-edge
  read confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights remain Not available because the Graph post-insights read returns
  HTTP 400; Page comments remain unreadable because the required permission is unavailable. Instagram
  remains at 19 media rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-13T23:40:01.381Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. Existing visible rows remain integrity
  observations, not clean creative results. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline and direct scheduled-edge read-back;
  continue TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct and record the current queue extension as one
  verified scheduling action; refresh token health before any future TikTok decision.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.
- Confidence: no hypothesis or result label changed; the current data still lacks usable Facebook
  distribution metrics and a new clean TikTok comparison.

### 12 October 2026, 09:01 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms `122118285717415831` published once at 13:00 Europe/London. The
  seven-day edge now contains exactly seven future Public text-only rows for 12-18 October; the
  queue extension created `122118824007415831` for 18 October at 13:00 and the direct read-back
  confirmed it once. No duplicate copy or uncertain-response retry was found.
- Facebook post-level insights remain Not available because the Graph post-insights read returns
  HTTP 400; Page comments remain unreadable because the required permission is unavailable. Instagram
  remains at 19 media rows with latest publication 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-12T23:33:49.532Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. Existing visible rows remain integrity
  observations, not clean creative results. The failed Creator Inbox request
  `6aa4f018662ee2d345bceb39` remains failed.

**Monday review: 6-12 October**

- Facebook: seven consecutive verified 13:00 reader prompts were delivered across 5-11 October.
  Distribution, comments and post-level insights are unavailable, so there is no defensible winner
  or evidence for increasing volume. The delivery baseline is reliable enough to repeat.
- TikTok: no new eligible public row or 24-hour, 72-hour or seven-day checkpoint was available for
  the review window. Keep the 24-row inventory and visible integrity values out of creative ranking;
  the publishing-integrity, duplicate, native metadata, evidence and second-slot holds remain active.
- Representation and production burden: Facebook currently over-represents low-production text prompts;
  TikTok has a prepared editorial mix but mutation is blocked by unresolved metadata and duplicate-path
  reconciliation. Do not manufacture more output to compensate for missing evidence.

**Decision**

- Repeat: the verified Facebook 13:00 reader-first baseline, direct scheduled-edge read-back, and
  TikTok research, briefing and quality-control work.
- Modify: keep consecutive topics and formats distinct; revisit one visual or early-evening test only
  after comparable metrics are available and keep account-level follower movement separate from post
  results.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity-only TikTok rows as creative performance evidence.

**Portfolio and confidence**

- Next TikTok planning portfolio: 70% reader-fit recommendations (`BQ-01`/`BQ-04`), 20% reader
  identity, culture and practical rituals (`BQ-05`/`BQ-02`), and 10% reader-value-first product proof
  (`BQ-06`). This is a preparation target, not permission to mutate the channel while holds are active.
- H1-H5 remain unchanged. No confidence or result label moved because the current account evidence
  does not contain a clean comparable TikTok result or usable Facebook distribution metrics.

### 11 October 2026, 09:04 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms the 10 October prompt `122118285693415831` published once at 13:00
  Europe/London. The scheduled edge contained six remaining rows for 11-16 October, so one new
  reader prompt was taken through dry-run preflight and scheduled for 17 October at 13:00:
  `122118635049415831`. The scheduling command's immediate read-back timed out after the mutation;
  a follow-up direct edge read confirmed the row exists once, so no retry was made.
- The final Facebook edge contains exactly seven future Public text-only rows for 11-17 October,
  with no duplicate copy. Facebook post-level insight metrics remain Not available because the Graph
  post-insights read returns HTTP 400; the comments edge still lacks the required Page permission.
  Instagram remains at 19 media rows/latest 30 August, with no Instagram write.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-11T23:37:34.014Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. Existing visible rows remain integrity
  observations, not clean creative results.
- The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed. No sensitive replies or
  audience language were exposed, no automatic replies were made, and no confidence change was warranted.

**Decision**

- Repeat: keep the verified Facebook 13:00 reader-first question baseline and direct scheduled-edge
  read-back; continue TikTok research and evidence-led preparation.
- Modify: treat a publish-command timeout as uncertain until the direct scheduled edge is checked;
  never retry before that check.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity rows as creative performance evidence.

### 10 October 2026, 09:16 Europe/London

**Account read and publishing verification**

- Facebook read-back confirms the 9 October prompt `122118285669415831` published once at 13:00
  Europe/London. The scheduled edge contained six remaining rows for 10-15 October, so one new
  reader prompt was taken through dry-run preflight and scheduled once for 16 October at 13:00:
  `122118468735415831`. The final edge contains exactly seven future Public text-only rows for
  10-16 October, with no duplicate copy and no uncertain-response retry.
- Facebook post-level insight metrics remain Not available because the Graph post-insights read returns
  HTTP 400; the comments edge still lacks the required Page permission. Instagram remains at 19 media
  rows/latest 30 August, with no Instagram write.
- TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
  token is healthy through `2026-10-10T21:29:25.226Z` with `reconnect_required=false`, but no new
  public row or attributable analytics entry appeared. The follower change from 6 to 5 is an account
  observation only. Existing visible rows remain integrity observations, not clean creative results.
- The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed. No sensitive replies or
  audience language were exposed, no automatic replies were made, and no confidence change was warranted.

**Decision**

- Repeat: keep the verified Facebook 13:00 reader-first question baseline and direct scheduled-edge
  read-back; continue TikTok research and evidence-led preparation.
- Modify: record follower movement separately from post performance and refresh token health before any
  future TikTok decision.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the second slot; automatic
  replies; and interpretation of integrity rows as creative performance evidence.

### 9 October 2026, 09:01 Europe/London

**Account read and publishing verification**

- Meta identity and permissions are verified for the BookQuotes Page `1246405755221229` and
  connected Instagram `bookquotes.app` (`17841434821362428`). The 8 October Facebook prompt
  `122117039901415831` is published once at 13:00 Europe/London. The direct `scheduled_posts` edge
  was empty, so the rolling Facebook queue was rebuilt once after dry-run preflight and each approval
  was read back immediately.
- The final Facebook scheduled edge contains exactly seven Public, original text-only prompts for
  9-15 October at 13:00 Europe/London: `122118285669415831`, `122118285693415831`,
  `122118285717415831`, `122118285741415831`, `122118285789415831`, `122118285813415831` and
  `122118285837415831`. No duplicate copy was found and no approval was retried after an uncertain
  response.
- Facebook post-level insight metrics remain Not available because the Graph post-insights read
  returns HTTP 400. The comments edge still lacks the required Page permission. Instagram remains
  at 19 media rows/latest 30 August; no Instagram write was made.
- TikTok is active as `@bookquotes.app` with 24 public rows, 6 followers and analytics access. The
  token is healthy through `2026-10-09T19:42:51.043Z` with `reconnect_required=false`, but no new
  public row appeared. Visible integrity values are Gladwell 3 views / 3 reach / 1 save, business
  non-fiction 3 views / 2 reach / 1 save, Freak! 252 views / 225 reach, SPACE 234 views / 225 reach /
  2 likes, uncaptioned 677 views / 638 reach / 4 likes / 2 comments, Bad Blood 246 views / 226 reach /
  1 like, and Carlo Rovelli 701 views / 652 reach / 6 likes. These are not clean creative results.
- The failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed. No sensitive replies or
  searchable audience language were exposed, no automatic replies were made, and no confidence or
  cadence change was warranted.

**Decision**

- Repeat: keep the verified Facebook 13:00 baseline and reader-first question format while the queue
  is healthy; continue research and evidence-led TikTok preparation.
- Modify: maintain direct scheduled-edge read-back after each Facebook queue repair and treat the
  newly healthy TikTok token as a prerequisite restored, not as permission to bypass the active
  publishing-integrity holds.
- Pause: all TikTok upload, schedule, edit, delete and re-upload actions; the TikTok second slot;
  automatic replies; and any interpretation of the integrity rows as creative performance evidence.

### 8 October 2026, 09:01 Europe/London

**Account read and publishing verification**

- Meta identity, Facebook posts/scheduled rows, Instagram media and TikTok account reads were
  attempted twice again and failed locally with DNS error `Errno 8`. Credentials were present, but
  no platform state was readable and no write or automatic reply was attempted.
- The last verified Facebook state remains the seven-row 2-8 October queue at 13:00 Europe/London.
  Today's 13:00 row and the current queue/publication state are unconfirmed, so no retry,
  replacement or duplicate was made. Instagram remains at its last verified 19 rows/latest 30 August.
- TikTok remains at its last verified 24 public rows/6 followers with an expired token requiring
  reconnect. No current views, reach, comments, saves, followers or row count are inferred. No
  confidence or result label changed after Monday's review.

**Decision**

- Repeat: preserve the last verified Facebook queue and the post-hold reader-fit/practical-ritual
  portfolio.
- Modify: restore connectivity, reconnect TikTok and read back Meta before any publishing action.
- Pause: TikTok mutations, the second slot, Facebook rescheduling and automatic replies while status
  is uncertain.

### 7 October 2026, 12:26 Europe/London

### 6 October 2026, 09:16 Europe/London

### 5 October 2026, 09:00 Europe/London

**Account read and publishing verification**

- Meta identity, Facebook posts/scheduled rows, Instagram media and TikTok account reads were
  attempted twice again and failed locally with DNS error `Errno 8`. Credentials were present, but
  no platform state was readable and no write or automatic reply was attempted.
- The last verified Facebook state remains the seven-row 2-8 October queue at 13:00 Europe/London.
  Today's row, the 2 October publication and current scheduled edge are unconfirmed, so no retry,
  replacement or duplicate was made. The last verified Instagram state remains 19 rows/latest
  30 August.
- The last verified TikTok state remains 24 public rows/6 followers with a token expiry of
  `2026-10-02T13:24:12.214Z` and reconnect required. No current views, reach, comments, saves,
  followers or row count are inferred from the outage. No confidence change is warranted.

**Decision**

- Repeat: preserve the last verified Facebook queue and existing research/production briefs.
- Modify: restore connectivity, reconnect TikTok and read back Meta before any publishing action.
- Pause: all TikTok mutations, Facebook rescheduling and automatic replies while status is uncertain.

**Monday review: 29 September–5 October**

- Facebook: no new live read or metrics were available after the 2 October queue rebuild. The last
  verified queue contains seven original text prompts for 2-8 October at 13:00 Europe/London, but
  the 2 October publication and current scheduled edge remain unconfirmed. This is a delivery and
  verification gap, not evidence of creative failure.
- Instagram: retain the last verified 19-row inventory/latest 30 August. No new media or current
  insights were readable, so there is no basis for a format or cadence conclusion.
- TikTok: retain the last verified 24-row/6-follower inventory and the integrity observations for
  Gladwell, business non-fiction and Freak!; the token expired and current reads remain unavailable.
  No valid comparable post set exists, so no result label or hypothesis confidence changed.

**Monday decisions**

- Repeat: keep reader-fit recommendations, practical reading rituals and the verified Facebook
  13:00 baseline as the intended editorial direction once the queue can be read back.
- Modify: restore connectivity, reconnect TikTok and require one atomic native check for caption,
  cover, audio, audience, rights basis and final public content ID before any TikTok publication is
  scored.
- Pause: TikTok uploads, the second daily slot, Facebook rescheduling and automatic replies while
  account state is uncertain.
- Proposed post-hold TikTok portfolio remains 70% reader-fit recommendations, 20% reading culture
  and practical rituals, and 10% product proof. This does not override the active 60/20/15/5
  establishment baseline or the current mutation holds.

### 4 October 2026, 09:13 Europe/London

**Account read and publishing verification**

- Meta and TikTok reads failed twice with local DNS error `Errno 8`; no current platform state,
  metrics, comments or messages were available. No write or automatic reply was attempted.
- Preserve the last verified Facebook queue, Instagram inventory and TikTok integrity observations.
  No confidence, cadence or result-label change was warranted.

### 3 October 2026, 09:13 Europe/London

**Account read and publishing verification**

- Meta identity, Facebook posts/scheduled rows, Instagram media and TikTok account reads were
  attempted twice and failed locally with DNS error `Errno 8`. Credentials were present, but no
  platform state was readable and no write or automatic reply was attempted.
- The last verified Facebook state is the seven-row 2-8 October queue at 13:00 Europe/London. The
  2 October publication and current scheduled edge are unconfirmed, so no retry, replacement or
  duplicate was made. The last verified Instagram state is 19 rows/latest 30 August.
- The last verified TikTok state is 24 public rows/6 followers with a token expiry of
  `2026-10-02T13:24:12.214Z` and reconnect required. No current views, reach, comments, saves,
  followers or row count are inferred from the outage. No confidence change is warranted.

**Decision**

- Repeat: preserve the verified Facebook queue and existing research/production briefs.
- Modify: restore network access, reconnect TikTok and read back Meta before taking any publishing
  action.
- Pause: all TikTok mutations, Facebook rescheduling and automatic replies while status is uncertain.

### 2 October 2026, 08:32 Europe/London

**Facebook queue reconciliation**

- The 27 September Page prompt `122114956167415831` is confirmed published once at 13:00 BST.
  The authoritative scheduled edge was empty, so the rolling queue was rebuilt for 2-8 October at
  13:00 Europe/London with seven original text-only reader prompts. Each row passed the dry-run
  preflight, was scheduled once under the standing routine authority and read back once.
- New read-back IDs: `122117039883415831`, `122117039979415831`, `122117039967415831`,
  `122117039889415831`, `122117039907415831`, `122117039895415831` and `122117039901415831`.
- Facebook post-level insights still return Graph HTTP 400 and the comments request still lacks
  `pages_read_user_content` or Page Public Content Access. Views, reach, saves, shares, comments,
  profile visits, link clicks and follows are Not available, not zero. No confidence change is
  warranted.

**TikTok account and learning check**

- The active account is `@bookquotes.app`, with 24 public rows, 6 followers and analytics access.
  The current inventory exposes no analytics sync timestamp and no new public row. Gladwell reads
  3 views / 3 reach / 1 save; business non-fiction reads 3 views / 2 reach / 1 save; and Freak!
  reads 252 views / 225 reach. The visible business-row increase is too small and remains an
  integrity observation, not a clean creative result.
- Token health is `expiring_soon` with `reconnect_required=true` and expiry
  `2026-10-02T13:24:12.214Z`. The failed Creator Inbox request remains capped. No TikTok upload,
  schedule, edit, delete, re-upload or automatic reply was made; no confidence or result label
  changed.
- Repeat: keep the 19:30 reader-first baseline and research/production-ready briefs. Modify:
  reconcile token, native metadata, exact brief mapping and the single-writer path. Pause all TikTok
  mutations and the second-slot test until the holds clear.

**Research and community**

- The current [TikTok Creative Centre Trends surface](https://ads.tiktok.com/creative/creativeCenter/trends?region=GB)
  is available for the United Kingdom, but individual BookTok post inspection through public web
  search remains blocked by TikTok robots. No 15-20 post sample was treated as verified account
  evidence in this run.
- The official [TikTok Next 2026 trend report](https://ads.tiktok.com/business/en-GB/next) points
  to grounded, useful stories, search-led curiosity and comments as a creative surface. This is
  platform guidance, not a BookQuotes performance result; it supports the existing EXT-012 pattern
  and does not change confidence.
- The official [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains list context rather than an account benchmark. The [UK Books and Literature creator
  ranking](https://infludata.com/pl/rankings/top-20-influencer-united-kingdom-books-tiktok) provides
  a current varied-size sampling frame, but its aggregator methodology is not used as a performance
  benchmark. No readable audience comments, messages or searches were exposed; no replies were made.

**Next actions**

- Automatic: read back the 2 October Facebook publication next run and keep the seven-day queue
  current from the native scheduled edge.
- Automatic: allow the TikTok reconnect path to handle the expiring token, but do not mutate TikTok
  until the single-writer, duplicate, metadata and evidence holds clear. Preserve unavailable
  metrics as `null` in `GrowthEvidence.json`.

### 21 September 2026, 08:02 Europe/London

**Seven-day review: Facebook**

- The 18-20 September Page prompts are confirmed published once in the expected 13:00 BST slot;
  the 20 September item is `122113678365415831`.
- The direct Page `scheduled_posts` edge now confirms seven future rows for 21-27 September at
  13:00 Europe/London. Three original text-only reader prompts were added for 25-27 September,
  read back once as `122114955891415831`, `122114955939415831` and `122114956167415831`.
- Page post-level insights still return Graph HTTP 400 and the comments edge still lacks the
  required page-comment permission. Views, reach, saves, shares, comments, profile visits, link
  clicks and follows are therefore Not available, not zero. No confidence change is warranted.

**Seven-day review: TikTok**

- The active account is `@bookquotes.app` with 24 public rows, 7 followers and analytics access.
  Latest sync is `2026-09-21T06:07:12.156Z`; no new public row appeared. Gladwell is 3 views / 3
  reach / 1 save, business non-fiction is 1 view / 0 reach / 1 save, and Freak! is 252 views /
  225 reach. The rows remain publishing-integrity observations rather than clean experiment results.
- Token health is `expiring_soon` with `reconnect_required=true`; the single-writer, duplicate,
  metadata, evidence and second-slot holds remain active. No TikTok mutation or automatic reply was
  made. No confidence or result label changed.
- Repeat: keep research and production-ready briefs alive, and keep the 19:30 baseline as the
  intended cadence once integrity clears. Modify: reconcile the token, native metadata, exact brief
  mapping and single-writer path. Pause: uploads, schedules, edits, deletes, re-uploads and any
  second-slot test.

**Research and community**

- The official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  remains the research route for Inspiration, Top Ads and Trends. The signed-out GB Top Ads surface
  returned no public results, so no new account-specific pattern was promoted.
- The official [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains contextual list evidence, not BookQuotes performance evidence. No readable comments,
  messages or audience language were exposed; no replies were made.

**Next actions**

- Automatic: read back the 21 September Facebook publication next run and keep extending the queue
  from the verified scheduled edge.
- Automatic: keep the TikTok reconnect path active, but do not mutate TikTok until the integrity
  holds clear. Preserve unavailable metrics as `null` in `GrowthEvidence.json`.

### 20 September 2026, 08:01 Europe/London

**Platforms checked:** Meta Graph identity and Page read, TikTok account and Zernio inventory, token
health, current TikTok Creative Centre/Top Ads and UK BookTok research. Instagram did not receive a
fresh read after the Meta Page timeout.

**Observation**

- Meta operator identity and permissions were partially readable, but the configured Facebook Page
  read timed out. Current Page identity, scheduled rows, publication state, comments and post-level
  metrics are therefore unverified. No Facebook or Instagram write was attempted. The last verified
  Facebook state remains seven scheduled rows for 18-24 September, with the 16 and 17 September
  prompts published once.
- TikTok/Zernio read succeeded with active `@bookquotes.app`, 24 public rows, 7 followers and
  analytics access. Latest sync is `2026-09-20T07:20:38.341Z`. No new public row appeared. Gladwell
  `7684689312486591766` remains at 3 views / 3 reach / 1 save; business non-fiction
  `7684560503737437443` now reads 1 view / 0 reach / 1 save; Freak!
  `7683942886928436502` remains at 252 views / 225 reach. Token health reports
  `reconnect_required` with expiry `2026-09-20T08:39:56.697Z`; defer the planned 09:05 reconnect
  path. The failed draft remains at the five-pending-drafts cap.
- No TikTok upload, schedule, edit, delete, re-upload or automatic reply was made.

**Research update**

- The official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  remains the route for Inspiration, Top Ads and Trends. The signed-out GB Top Ads view returned no
  public results, so no new account-specific style signal was added.
- The official [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence.

**Community and learning**

- No readable Facebook or Instagram comment/message text was exposed in this run. TikTok inventory
  exposed counts but not audience language or searches. No replies were made.
- The business row's move from 0 to 1 view and 1 save is too small and remains metadata-unresolved;
  no hypothesis confidence or result label changed. Keep all TikTok mutation holds active.

**Next actions**

- Automatic: retry the Meta Page scheduled-edge read; if it is readable, confirm the 18-24 queue and
  schedule only a verified 25 September replacement if needed, with no duplicate recovery.
- Automatic: let the planned TikTok reconnect path handle token recovery; keep `cr-03`, `cr-04` and
  Distribution Reset briefs production-ready but unscheduled.

### 19 September 2026, 08:07 Europe/London

**Platforms checked:** Meta Graph identity, Facebook Page feed and scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research.

**Observation**

- Meta Graph and Zernio account reads failed with DNS error `Errno 8` in the local environment. A
  second escalated identity read was not completed before the external permission-review deadline.
  The last verified state is the 18 September audit; the current Facebook queue and publication
  state cannot be refreshed safely from this run.
- No Facebook, Instagram or TikTok mutation was attempted. No automatic replies were made.
- The last verified Facebook state remains seven scheduled rows for 18-24 September, with the 16 and
  17 September prompts published once. The last verified Instagram state remains the 19-row/latest-
  30-August read conflicting with the earlier 21-row/latest-1-September read. The last verified
  TikTok state remains 24 public rows, 7 followers, Gladwell at 3 views / 3 reach / 1 save, business
  non-fiction at zero and Freak! at 252 views / 225 reach.

**Research update**

- The official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  continues to identify Inspiration, Top Ads and Trends as research surfaces. The signed-out GB Top
  Ads view returned no public results, so no new account-specific style signal was added.
- The official [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence.

**Community and learning**

- No readable comment, message, search or audience-language data was available in this run. No
  confidence or result label changed.
- Do not schedule a Facebook 25 September extension or touch TikTok while account identity and queue
  state are unreadable. Keep TikTok single-writer, duplicate, metadata, evidence and second-slot holds
  active.

**Next actions**

- Automatic: retry the read path on the next run; if the scheduled edge is readable, confirm whether
  18 September published and maintain the seven-day queue without duplicate recovery.
- Automatic preparation: keep `cr-03`, `cr-04` and Distribution Reset briefs production-ready only;
  no TikTok mutation until the holds clear.

### 18 September 2026, 10:55 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Facebook
comments and post-insights edges, Instagram media and comment edges, TikTok account and Zernio
inventory, token health, current TikTok Creative Centre/Top Ads and UK BookTok research.

**Observation**

- Facebook identity `BookQuotes` / Page `1246405755221229` is verified. The 16 September reader
  prompt `122113080813415831` published once at 13:00 Europe/London and the 17 September prompt
  `122113224375415831` published once at 13:01. Seven future scheduled rows are confirmed for 18-24
  September at 13:00 Europe/London. The 22 September row `122114003505415831` was resolved by a
  later scheduled-edge read after the earlier publish timeout; the 23 September row
  `122114343375415831` and 24 September row `122114343459415831` were scheduled and read back.
- Facebook post-level insights returned HTTP 400 for the requested metric set. The latest Facebook
  comments request returned HTTP 400 because `pages_read_user_content` or Page Public Content Access
  is unavailable. These measures stay Not available, not zero.
- Instagram identity `BookQuotes.app` / `bookquotes.app` remains verified. The current read exposes
  19 media rows/latest 30 August, conflicting with the earlier 21-row/latest 1 September read. No
  Instagram write or deletion was made. The top five readable media comment edges each returned zero;
  no messages were exposed.
- TikTok account `@bookquotes.app` is active with 24 public rows, 7 followers and analytics access.
  Latest sync is `2026-09-18T10:17:56.196Z`; token health is okay through
  `2026-09-19T08:16:39.290Z`. `Gladwell` `7684689312486591766` reads 3 views / 3 reach / 0 likes /
  0 comments / 1 save; business non-fiction `7684560503737437443` reads 0 / 0 / 0 / 0 / 0; `Freak!`
  `7683942886928436502` reads 252 views / 225 reach / 0 likes / 0 comments. Older September rows
  have distribution, but their attribution and native packaging are not clean enough for a creative
  conclusion. The failed draft `6aa4f018662ee2d345bceb39` remains at the five-pending-drafts cap.

**Research update**

- The official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  remains the current route for Inspiration, Top Ads and Trends. The signed-out GB Top Ads surface
  returned no public results, so no new account-specific style signal was added.
- The official [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  combines retail data with TikTok engagement and remains reader-discovery context only, not evidence
  of BookQuotes lift. Direct creator sampling remains blocked by robots.

**Community and learning**

- No readable Facebook comment text, TikTok comments, messages, searches or audience-language signals
  were exposed. No routine or sensitive replies were made.
- No hypothesis confidence or result label changed. The TikTok rows remain integrity observations and
  are excluded from clean creative comparison. Keep the single-writer, duplicate, metadata, evidence
  and second-slot holds active.

**Next actions**

- Automatic: maintain the seven-day Facebook queue, confirm the next live item and append its URL and
  available metrics; retain nulls where Meta does not expose them.
- Automatic preparation: keep `cr-03`, `cr-04` and Distribution Reset briefs production-ready, but do
  not upload, schedule, edit, delete or re-upload TikTok content until the holds clear.

### 16 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 15 September reader prompt published once at 13:00 Europe/London as
  `122112925131415831`, with live URL
  `https://www.facebook.com/122107379391415831/posts/122112925131415831`. Six future rows remain
  confirmed for 16-21 September at 13:00 Europe/London. The approved 22 September extension passed
  preflight but the write timed out during read-back and returned `executed:false` /
  `facebook_publish_failed`; the follow-up scheduled-edge read was blocked by a permission-review
  timeout. Do not retry until the edge read establishes whether a row exists.
- Instagram's connected `bookquotes.app` identity remains verified, but the current read exposes 19
  media rows with latest 30 August (`18102461696608755`), conflicting with the earlier 21-row read
  whose latest was 1 September (`18125822551699434`). No deletion or Instagram write was observed.
- TikTok reports active `@bookquotes.app`, analytics access, 24 public rows and 7 followers. No new
  public row appeared. `Gladwell` `7684689312486591766` remains at 3 views / 0 likes / 0 comments /
  1 save / 3 reach; `Some great business non fiction` `7684560503737437443` remains at 0 / 0 / 0 / 0;
  `Freak!` `7683942886928436502` remains at 252 views / 0 likes / 0 comments / 225 reach. The
  failed Creator Inbox request `6aa4f018662ee2d345bceb39` remains blocked at the five-pending-drafts
  cap. The token is healthy through `2026-09-17T08:03:49.535Z`.

**Research update**

- The current official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  identifies Inspiration, Top Ads and Trends as public research surfaces. The live GB Top Ads view
  returned no public results without a signed-in session. The official [UK BookTok Bestsellers
  update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence. Direct creator-profile sampling
  remains blocked by robots.

**Community**

- No readable Facebook, Instagram or TikTok comment or message text was exposed.
- No routine replies were made and no reply requires approval from this audit.

**Learning update**

- No hypothesis confidence or result label changed. The `Gladwell` one-save signal remains too small
  and metadata-unresolved to classify; the current TikTok holds remain active.
- Keep the TikTok preparation queue through verified `cr-03`, `cr-04` and the Distribution Reset
  briefs in research/production-ready state, not scheduled.

**Next actions**

- Automatic: read back the Facebook scheduled edge before any 22 September recovery; continue
  recording available metrics without converting unavailable values to zero.
- Requires native recovery: reconcile TikTok pending drafts and native metadata, then re-run the
  validation gate before any TikTok upload or schedule.

### 15 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 14 September reader prompt published once at 13:00 Europe/London as
  `122112699669415831`, with live URL
  `https://www.facebook.com/122107379391415831/posts/122112699669415831`. The direct
  `scheduled_posts` read now contains seven future rows for 15-21 September at 13:00 Europe/London;
  the new 21 September row is `122113811121415831`. The Page insights request still returns HTTP
  400, so post-level views, reach, clicks, comments and shares are Not available.
- Instagram's connected `bookquotes.app` identity and permissions remain verified. The current read
  exposes 19 media rows, latest timestamp 30 August (`18102461696608755`), conflicting with the
  earlier 21-row read whose latest was the 1 September still `18125822551699434`. No deletion or
  Instagram write was observed; this remains a read-surface discrepancy, not evidence of a new
  publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, 24 public rows and 7
  followers. No new public row appeared. `Gladwell` `7684689312486591766` remains at 3 views / 0
  likes / 0 comments / 1 save / 3 reach, while `Some great business non fiction`
  `7684560503737437443` remains at 0 / 0 / 0 / 0. The native cover, audio, audience, rights basis
  and exact brief attribution remain unreconciled, so neither row is clean creative evidence.
- Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed at the five-pending-drafts cap and
  created no public TikTok content ID. The latest detailed sync is `2026-09-15T06:54:05.106Z`; the
  token is healthy through `2026-09-16T06:54:02.127Z`, with reconnect no longer required.

**Research update**

- The current official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  still identifies Inspiration, Top Ads and Trends as public research surfaces. The live GB Top Ads
  view returned no public results without a signed-in session. The official [UK BookTok Bestsellers
  update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence. Direct creator-profile sampling
  remains blocked by robots.

**Community**

- No readable Facebook, Instagram or TikTok comment or message text was exposed.
- No routine replies were made and no reply requires approval from this audit.

**Learning update**

- No hypothesis confidence or result label changed. The Gladwell one-save signal remains too small
  and metadata-unresolved to classify; both 12 September rows remain excluded from clean creative
  comparison. Token recovery is stable, but it does not clear the publishing-integrity holds.
- Maintain the current TikTok preparation queue through verified `cr-03`, `cr-04` and the
  Distribution Reset briefs, but keep them research/production-ready rather than scheduled while
  the integrity holds remain active.

**Next actions**

- Automatic: keep the Facebook queue at seven future rows, record the next available metrics without
  converting unavailable values to zero, and continue read-only TikTok reconciliation.
- Requires native recovery: reconcile pending drafts and native metadata, then re-run the validation
  gate before any TikTok upload or schedule.

### 14 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 13 September reader prompt published once at 13:00 Europe/London as
  `122112699639415831`, with live URL
  `https://www.facebook.com/122107379391415831/posts/122112699639415831`. The direct
  `scheduled_posts` read now contains seven future rows for 14-20 September at 13:00 Europe/London;
  the new 20 September row is `122113678365415831`. The Page insights request still returns HTTP
  400, so post-level views, reach, clicks, comments and shares are Not available.
- Instagram's connected `bookquotes.app` identity and permissions remain verified. The current read
  exposes 19 media rows, latest timestamp 30 August (`18102461696608755`), conflicting with the
  earlier 21-row read whose latest was the 1 September still `18125822551699434`. No deletion or
  Instagram write was observed; this remains a read-surface discrepancy, not evidence of a new
  publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, 24 public rows and 7
  followers. The `Gladwell` row `7684689312486591766` now reads 3 views / 0 likes / 0 comments / 1
  save, while `Some great business non fiction` `7684560503737437443` remains 0 / 0 / 0 / 0. The
  native cover, audio, audience, rights basis and exact brief attribution remain unreconciled, so
  neither row is clean creative evidence. `Freak!` `7683942886928436502` remains 252 / 0 / 0.
- Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed at the five-pending-drafts cap and
  created no public TikTok content ID. The latest detailed sync is `2026-09-14T07:44:40.122Z`; the
  token is now healthy through `2026-09-15T05:50:00.520Z`, with reconnect no longer required.

**Research update**

- The current official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  still identifies Inspiration, Top Ads and Trends as public research surfaces. The live GB Top Ads
  view returned no public results without a signed-in session. The official [UK BookTok Bestsellers
  update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence. Direct creator-profile sampling
  remains blocked by robots.

**Community**

- No readable Facebook, Instagram or TikTok comment or message text was exposed.
- No routine replies were made and no reply requires approval from this audit.

**Learning update**

- No hypothesis confidence or result label changed. The one-save Gladwell signal is too small and
  metadata-unresolved to classify; both 12 September rows remain excluded from clean creative
  comparison. Reconnect recovery clears an access blocker but does not clear the publishing-integrity
  holds.
- Maintain the current TikTok preparation queue through verified `cr-03`, `cr-04` and the
  Distribution Reset briefs, but keep them research/production-ready rather than scheduled while
  the integrity holds remain active.

**Next actions**

- Automatic: keep the Facebook queue at seven future rows, record the next available metrics without
  converting unavailable values to zero, and continue read-only TikTok reconciliation.
- Requires native recovery: reconcile pending drafts and native metadata, then re-run the validation
  gate before any TikTok upload or schedule.

### 13 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 12 September reader prompt published once at 13:00 Europe/London as
  `122112699609415831`, with live URL
  `https://www.facebook.com/122107379391415831/posts/122112699609415831`. The direct
  `scheduled_posts` read now contains seven future rows for 13-19 September at 13:00 Europe/London;
  the new 19 September row is `122113548387415831`. The Page insights request still returns HTTP
  400, so post-level views, reach, clicks, comments and shares are Not available.
- Instagram's connected `bookquotes.app` identity and permissions remain verified. The current read
  exposes 19 media rows, latest timestamp 30 August (`18102461696608755`), conflicting with the
  earlier 21-row read whose latest was the 1 September still `18125822551699434`. No deletion or
  Instagram write was observed; this remains a read-surface discrepancy, not evidence of a new
  publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, 24 public rows and 7
  followers. The 12 September rows `7684560503737437443` (`Some great business non fiction`) and
  `7684689312486591766` (`Gladwell`) both read 0 views / 0 likes / 0 comments. They partially match
  local September Creator Inbox themes, but native caption, cover, audio, audience, rights and exact
  brief attribution were not reconciled, so they are integrity observations rather than creative
  results. `Freak!` `7683942886928436502` reads 252 views / 0 likes / 0 comments and remains
  excluded from creative comparison.
- Creator Inbox request `6aa4f018662ee2d345bceb39` remains failed at the five-pending-drafts cap and
  created no public TikTok content ID. The latest detailed sync is `2026-09-13T08:01:35.328Z`; the
  token expires at `2026-09-13T09:52:20.228Z`, with `expiring_soon` and `reconnect_required=true`.
  No verified reconnect completion is recorded.

**Research update**

- The current official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  still identifies Top Ads, Trends and Inspiration as public research surfaces. The live GB Top Ads
  view returned no public results without a signed-in session. The official [UK BookTok Bestsellers
  update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence. Direct creator-profile sampling
  remains blocked by robots.

**Community**

- No readable Facebook, Instagram or TikTok comment or message text was exposed.
- No routine replies were made and no reply requires approval from this audit.

**Learning update**

- No hypothesis confidence or result label changed. The two new TikTok rows are excluded from clean
  creative comparison until native packaging and brief attribution are reconciled; `Freak!` remains
  an integrity observation. The draft-cap failure and expiring token reinforce the need for a
  single-writer queue and explicit reconnect/pending-draft checks.
- Maintain the current TikTok preparation queue through verified `cr-03`, `cr-04` and the
  Distribution Reset briefs, but keep them research/production-ready rather than scheduled while
  the integrity holds remain active.

**Next actions**

- Automatic: keep the Facebook queue at seven future rows, record the next available metrics without
  converting unavailable values to zero, and continue read-only TikTok reconciliation.
- Requires native recovery: complete TikTok OAuth, reconcile pending drafts and native metadata, then
  re-run the validation gate before any TikTok upload or schedule.

### 12 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Top Ads and
UK BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 11 September reader prompt published once at 13:02 Europe/London as
  `122112699579415831`, with live URL
  `https://www.facebook.com/122107379391415831/posts/122112699579415831`. The direct
  `scheduled_posts` read showed six future rows for 12-17 September before the queue was extended;
  the new 18 September row is `122113388187415831` at 13:00 Europe/London. The Page insights request
  still returns HTTP 400, so post-level views, reach, clicks, comments and shares are Not available.
- Instagram's connected `bookquotes.app` identity and permissions remain verified. The current read
  exposes 19 media rows, latest timestamp 30 August (`18102461696608755`), conflicting with the
  earlier 21-row read whose latest was the 1 September still `18125822551699434`. No deletion or
  Instagram write was observed; this is a read-surface discrepancy, not evidence of a new
  publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, 22 public rows and 7
  followers. The latest public `Freak!` row `7683942886928436502` now reads 251 views / 0 likes /
  0 comments. Reach, watch completion, saves, shares, profile visits, follows and link taps remain
  Not available on this path, and the row has no matching current brief, source or Evidence Ledger
  record.
- Creator Inbox request `6aa4f018662ee2d345bceb39` was created at
  `2026-09-12T06:24:24.755Z` for the Empire of Pain and Bad Blood Reel and failed at the
  five-pending-drafts cap. No public TikTok content ID or analytics row was created; do not retry
  until pending drafts are reconciled. The token expires at `2026-09-12T08:50:53.157Z`, and the
  reconnect flow was opened again, but completion is not verified.
- The current official [TikTok Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  still identifies Top Ads, Trends and Inspiration as public research surfaces. The live GB Top Ads
  view returned no public results without a signed-in session. The official [UK BookTok Bestsellers
  update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  remains platform context only, not BookQuotes performance evidence. Direct creator-profile sampling
  remains blocked by robots.

**Community**

- No readable Facebook, Instagram or TikTok comment or message text was exposed.
- No routine replies were made and no reply requires approval from this audit.

**Learning update**

- No hypothesis confidence or result label changed. The `Freak!` row remains excluded from creative
  comparison, and the draft-cap failure reinforces the need for a single-writer queue with explicit
  pending-draft reconciliation.
- Maintain the current TikTok preparation queue through verified `cr-03`, `cr-04` and the
  Distribution Reset briefs, but keep them research/production-ready rather than scheduled while
  the integrity holds remain active.

**Next actions**

- Automatic: verify the 12 September Facebook item publishes once, keep the direct queue at seven
  future days, and record the next available metrics without converting unavailable values to zero.
- Requires native recovery: complete TikTok OAuth in the opened browser, reconcile pending drafts and
  native metadata, then re-run the validation gate before any TikTok upload or schedule.

### 11 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, current TikTok Creative Centre/Next and UK
BookTok research, and the current publishing runbooks.

**Observation**

- Facebook's 10 September reader prompt published once at
  `https://www.facebook.com/122107379391415831/posts/122112699537415831`, at 13:00 Europe/London.
  Direct `scheduled_posts` read-back now contains seven future rows for 11-17 September at 13:00;
  the new 17 September row is `122113224375415831`. The Page insights request still returns HTTP
  400, so post-level views, reach, clicks, comments and shares are Not available rather than zero.
- Instagram's connected `bookquotes.app` identity remains verified. The current read still exposes
  19 media rows with latest timestamp 30 August (`18102461696608755`), conflicting with the earlier
  21-row read whose latest was the 1 September still `18125822551699434`. No deletion or Instagram
  write was observed; this is a read-surface discrepancy, not evidence of a new publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, sync at
  `2026-09-11T07:54:17.284Z`, 22 public rows, 7 followers and no failed-post records. The new
  `Freak!` row `7683942886928436502` reads 250 views / 0 likes / 0 comments. It has no matching
  current brief, source or Evidence Ledger record, so it is an integrity observation rather than a
  creative result. Reach, watch completion, saves, shares, profile visits, follows and link taps
  remain Not available on this path.
- The token expires at `2026-09-11T08:56:09.515Z`; the scheduled reconnect opened the OAuth flow and
  returned `expiring_soon`, but completion is not yet verified. No TikTok upload, schedule, edit,
  delete or re-upload was made by this automation.
- No comments or messages were exposed as readable text. App Store and install outcomes remain Not
  available in this social audit.

**Research update**

- TikTok's [Creative Centre guidance](https://ads.tiktok.com/resources/help/article/creative-center?lang=en-GB)
  confirms that the public Trends and Inspiration surfaces are for current trend, keyword and
  creative-pattern discovery. The live GB Top Ads page returned no public result without a signed-in
  session, and direct TikTok creator-profile sampling was blocked by robots, so no new 15-20-account
  creator sample was treated as evidence.
- TikTok's [UK BookTok Bestsellers update](https://newsroom.tiktok.com/tiktok-reveals-july-2026s-booktok-bestsellers-uk?lang=en-GB)
  is a platform-level signal: it describes a list combining retail data with TikTok engagement and
  reports broad UK BookTok discovery activity. It supports using timely list context as a discovery
  prompt, not a claim about BookQuotes performance or a substitute for evidence-led title checks.
- `EXT-013` was added to the style catalogue for specific reader-fit prompts with a genuine “what
  would you add?” follow-up. No hypothesis confidence changed.

**Learning update**

- Treat the 10 September Facebook publication and 11-17 September queue as successful delivery
  state. Do not retry or duplicate the live prompt.
- Treat `Freak!` as a publishing-integrity audit. Its raw 250 views do not justify changing the
  content mix, timing, cadence or second-slot decision. Keep the TikTok single-writer, duplicate,
  metadata and second-slot holds active until the reconnect and native packaging are reconciled.
- No routine replies were made. No hypothesis confidence or result label changed.

### 10 September 2026, 08:05 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, official TikTok Next 2026 signal and the
current publishing runbooks.

**Observation**

- Facebook's 9 September reader prompt published once at
  `https://www.facebook.com/122107379391415831/posts/122112699507415831`, at 13:00 Europe/London.
  The direct scheduled-post read now contains seven future rows for 10-16 September at 13:00; the
  new 16 September row is `122113080813415831`. The Page insights request still returns HTTP 400
  (`The value must be a valid insights metric`), so post-level views, reach, clicks, comments and
  shares are Not available rather than zero.
- Instagram's connected `bookquotes.app` identity remains verified. The current read exposes 19
  media rows with latest timestamp 30 August (`18102461696608755`), conflicting with the earlier
  21-row read whose latest was the 1 September still `18125822551699434`. No deletion or Instagram
  write was observed; this is a read-surface discrepancy, not evidence of a new publication.
- TikTok read-back reports active `@bookquotes.app`, analytics access, sync at
  `2026-09-10T08:56:10.286Z`, 21 public rows, 6 followers, no failed-post records and token health
  through `2026-09-11T08:56:09.515Z`. Three new 9 September rows are visible: `BAD BLOOD` at
  246 views / 1 like / 0 comments, an empty-caption row at 677 / 4 / 2, and `SPACE` at 234 / 2 / 0.
  The 8 September rows are now at 24 hours: Carlo Rovelli 697 / 6 / 0 and Outliers 237 / 1 / 0.
  Reach, watch completion, saves, shares, profile visits, follows and link taps remain Not
  available on this read; the two comments on the empty-caption row are not exposed as text.
- No comments or messages were exposed as readable text. App Store and install outcomes remain Not
  available in this social audit.

**Learning update**

- Treat the 9 September Facebook publication as a successful delivery check and keep the seven-row
  10-16 September queue. Do not retry or duplicate the published prompt.
- Treat all five TikTok rows read across 8-9 September as publishing-integrity observations, not
  clean creative results. Outliers matches a local footage brief but lacks a complete native
  metadata read; Carlo Rovelli has no current source or Evidence Ledger entry; `BAD BLOOD` and
  `SPACE` have no reconciled current brief/evidence; and the empty-caption row lacks a source/rights
  basis. Keep automatic TikTok publishing and the second daily slot paused until the single-writer,
  duplicate, metadata and evidence holds are cleared.
- Official TikTok Next 2026 research supports a hypothesis around grounded reader situations,
  curiosity/search detours and substantive comment follow-ups. It is a platform forecast, not
  BookQuotes account evidence; it was added as `EXT-012` with no confidence change.
- No routine replies were made. No hypothesis confidence or result label changed.

### 9 September 2026, 08:01 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, and the current publishing runbooks.

**Observation**

- Facebook's first recovery prompt published once: ID `122112699483415831`, live at
  `https://www.facebook.com/122107379391415831/posts/122112699483415831`, created at 13:00:24
  Europe/London on 8 September. The direct scheduled-post read now contains seven future rows for
  9-15 September at 13:00; the 15 September extension is `122112925131415831`. The Page insights
  request still returns HTTP 400 for the requested metric set, so post-level views, reach, clicks,
  comments and shares are Not available rather than zero.
- Instagram remains at 21 readable media rows, with the 1 September still
  `18125822551699434` as the latest media and the 25 August Reel `17972676695932383` at 14 views /
  15 reach / 0 interactions. No newer media was exposed and no Instagram write occurred in this
  run.
- TikTok now reports 18 public rows, 4 followers, analytics access, sync at
  `2026-09-09T07:28:24.190Z` and no failed-post records. Two new 8 September rows are visible:
  `7683146385834708246` (`The incredible Carlo Rovelli books`) at 697 views / 6 likes / 0 comments,
  and `7683196200740244758` (`Those that are Outliers`) at 237 / 1 / 0. The token is expiring at
  09:09 Europe/London. The Outliers topic matches a local September footage brief; the Carlo
  Rovelli item has no matching current evidence-ledger/source record.
- No comments or messages were exposed. App Store and install outcomes remain Not available in
  this social audit.

**Learning update**

- Treat Facebook's 8 September transition as a successful delivery check and keep the seven-row
  9-15 September queue. Do not retry or duplicate the published prompt. Continue to report Page
  insights as unavailable until the Graph metric request is corrected.
- Treat the two TikTok rows as publishing-integrity audits, not creative results. Ordinary captions
  are a better signal than the earlier `#Zernio` fallback, but the Carlo Rovelli evidence/rights
  basis and the Outliers native metadata are not verified. Keep TikTok uploads and the second daily
  slot paused; let the 09:05 reconnect path renew the expiring token.
- No hypothesis confidence changed. No routine replies were made.

### 8 September 2026, 08:00 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and direct scheduled-posts edge, Instagram
media, TikTok account and Zernio inventory, token health, and the current operating runbooks.

**Observation**

- Facebook's recovered queue remains intact with seven rows scheduled for 8-14 September at 13:00
  Europe/London. Today's row `122112699483415831` is present and clearly scheduled, not published,
  at the 08:00 check. The latest verified Page publication remains 2 September. No retry or
  duplicate was warranted.
- Instagram remains connected and readable with 21 media rows. The latest is the 1 September still
  `18125822551699434`; no newer media was exposed. The separate due path remains responsible for
  any 13:00 Instagram publication.
- TikTok synced at `2026-09-08T08:01:45Z`, with 16 public rows, 3 followers and analytics access.
  The token expires at 10:12 Europe/London and the current read marks reconnection required. The
  latest public rows still have `#Zernio` or an empty caption, so they remain excluded from creative
  learning and the publishing hold remains active.
- No comments or messages were exposed. App Store and install outcomes remain Not available in this
  social audit.

**Learning update**

- Keep the Facebook queue unchanged and check the 13:00 publication before considering any retry.
- Allow the scheduled 09:05 TikTok reconnect job to handle token renewal; do not publish while the
  metadata hold is active.
- Keep Instagram on its separate due path; no creative or timing conclusion is justified from the
  delivery gap.
- No hypothesis confidence changed. No new GrowthEvidence checkpoint was due because no item moved
  state and no valid new creative measurement appeared.

### 7 September 2026, 19:26 Europe/London

**Platforms checked:** Meta identity, Facebook Page feed and scheduled rows, Instagram media and
lifetime insights, TikTok account and Zernio inventory, and the official TikTok Trends and Creative
Codes references.

**Observation**

- Facebook had three verified published Page items in the 31 August–6 September review window:
  31 August, 1 September and 2 September. The current Page feed is readable, but the per-post
  insights path rejects the requested metric set with HTTP 400, so views, reach, clicks, comments,
  shares and saves are Not available rather than zero. The future queue was empty at audit time and
  was restored to seven scheduled original text prompts for 8–14 September at 13:00 London.
- Instagram had two bank stills in the review window, 31 August and 1 September, both measured at
  0 views / 0 reach / 0 interactions. There has been no newer Instagram media since 1 September;
  the latest Reel remains the 25 August pairing Reel at 14 views / 15 reach / 0 likes / 0 comments.
  The sample is delivery-starved and does not establish a creative failure.
- TikTok had two public rows in the review window: 2 September at 202 views / 1 like / 0 comments
  and 31 August at 203 / 1 / 0. Both read back as `#Zernio`, so neither is a valid creative
  comparison. The 27 August shelf job is recorded as failed. The account is active with 16 public
  rows, 3 followers and analytics access; its token is currently healthy but will need reconnection
  attention before the next morning run.
- No comments or messages were exposed. App Store and install outcomes were Not available in this
  social audit.

**Monday review: 31 August–6 September**

No creative winner, loser or cadence conclusion is justified. The Facebook read confirms delivery
through 2 September and the queue recovery protects continuity, but invalid insights prevent a
downstream comparison. Instagram needs a separate due-agent or connection follow-up. TikTok's
recent rows must be excluded from creative learning until caption, cover, audience and content ID
are atomically verified.

**Learning update**

- Repeat practical, reader-led prompts after clean delivery, with the 13:00 Facebook baseline
  retained for now.
- Modify the TikTok publishing path so caption, cover, audience and final public content ID are
  checked together immediately after publication.
- Hold TikTok uploads and the second daily slot; do not treat the recent `#Zernio` rows as evidence
  for changing content or timing.
- No hypothesis confidence changed. The available data describes delivery and metadata quality,
  not creative performance.

### 26 August 2026, 09:01 Europe/London

**Platforms checked:** Graph identity, Facebook `scheduled_posts`, Instagram
media plus lifetime insights, TikTok Zernio posts and token health, and the
current official TikTok Trends and Creative Codes guidance.

**Observation**

- Facebook's current queue contains 8 future Page rows from 26 August through
  2 September at 13:00 Europe/London. The Page feed read is still blocked by
  Meta's `pages_read_engagement` / Page Public Content Access response, so
  publication-level reach, views, clicks and engagement remain Not available.
- Instagram's 25 August pairing Reel reads 14 views / 15 reach / 0 likes /
  0 comments / 0 saves / 0 shares. The 25 August still reads 0 views / 0
  reach / 0 interactions. These are small or zero-delivery observations, not
  a creative verdict.
- TikTok's latest actual public row is `7678034754557529376` with 231 views,
  0 likes and 0 comments. It is a `#Zernio` metadata row, not a trustworthy
  read of the intended two-front-doors pairing. The intended Inbox ID
  `7677955167269996566` is absent; the Tinker draft ID
  `7677958495261493270` is also absent from live analytics. Token health is
  currently okay through 27 August at approximately 06:02 Europe/London,
  with 13 public rows and 1 follower.

**Interpretation and decision**

- The current evidence is still about delivery and metadata integrity rather
  than creative superiority. No hypothesis confidence changed and no TikTok
  result label was assigned.
- Keep Facebook's existing queue, treat Instagram as early low-volume evidence,
  and keep TikTok publishing paused until one controlled path produces the
  intended caption, cover, audience and a single attributable content ID.
- Do not use the 231 TikTok views or the Instagram 14 views to justify a
  second daily slot or a new creative cadence.

**Community and next actions**

- No comments or messages required action; no replies were made.
- Continue read-only reconciliation at the next scheduled run. Do not
  delete, edit, re-upload or schedule a TikTok copy while the hold is active.

### 25 August 2026, 09:02 Europe/London

**Platforms checked:** Graph identity, Facebook `scheduled_posts`, Instagram
media plus lifetime insights, TikTok Zernio posts and token health, and the
current official TikTok Trends and Creative Codes guidance.

**Observation**

- Facebook's Sunday reread card is the latest verified publication. The 13:00
  queue remains healthy at 9 future rows through 2 September, including
  today's reservation. The current Page feed read is blocked by Meta's
  `pages_read_engagement` / Page Public Content Access response; post-level
  metrics therefore remain Not available.
- Instagram's latest *Stoner* Reel is at 16 views / 15 reach / 0 likes / 0
  comments / 0 saves / 0 shares. *Four Thousand Weeks* is at 44 / 42 / 1
  like, and the 23 August still is at 0 / 0 / 0. No Instagram sample is large
  enough for a packaging verdict.
- TikTok's current live rows include Commonplace 859 views / 2 likes, Player
  of Games intended 690 / 1, the duplicate 239 / 1, Team of Rivals 684 / 0,
  *Four Thousand Weeks* 236 / 0, the `#Zernio` Foster row 224 / 1 and the
  `#Zernio` Stoner row 247 / 1. Comments remain 0 and the account has 1
  follower. Reach, completion, saves, shares and profile visits are Not
  available.
- The Stoner direct submit failed on capacity. Its Inbox fallback is public
  under content ID `7677590432297127200` with caption `#Zernio`, while the
  intended job ID `7677574869307672598` is absent from the analytics inventory.
  Do not score this as a Stoner creative result or post another copy.

**Seven-day review: 18 to 24 August, recorded 25 August**

- Facebook maintained one primary daily card and has recovered a queue above
  the seven-day target, but the missing Page insights mean strongest and
  weakest downstream content cannot be ranked.
- Instagram's highest current downstream signal is *Four Thousand Weeks* at
  one like from 44 views; *Stoner* is too new to compare. The still-card at
  0 / 0 is a delivery observation, not a creative verdict.
- TikTok's valid reader-first signals are Commonplace at 2.33 likes per 1,000
  views and intended Player of Games at 1.45 per 1,000. The duplicate, Foster
  and Stoner `#Zernio` rows are excluded from creative comparison because
  publishing identity or metadata is not trustworthy. No meaningful comments
  were recorded and follower growth is only 1.
- Repeat: practical reader rituals and specific reader-fit recommendations.
  Modify: make caption, cover, audience and final content ID an atomic
  post-publication check. Pause: further TikTok uploads, deletion or reposting,
  and the second daily slot until the metadata path is repaired.
- Proposed post-hold 70/20/10 TikTok portfolio: 70 percent reader-fit
  recommendations, 20 percent reading culture and practical rituals, and 10
  percent product proof. This is a proposal only; the active hold and current
  60/20/15/5 establishment baseline are unchanged.

**Interpretation and decision**

- The strongest evidence is currently about delivery and publishing integrity,
  not creative superiority. No hypothesis confidence changed.
- Treat the Stoner and Foster `#Zernio` rows as metadata failures. Do not use
  their likes or views to justify a new cadence.
- No new comments, messages, recurring audience language or App Store outcome
  metrics were available.

**Next actions**

- Allow today's Facebook card to publish at 13:00 Europe/London.
- Keep Instagram on its normal due path and monitor the current low-volume
  Reels without adding an untested second slot.
- Reconcile the TikTok Inbox fallback against the intended job and public
  caption before any further upload; deletion or account remediation requires
  explicit user review.

### 24 August 2026, 05:03 Europe/London

**Platforms checked:** TikTok Zernio analytics and token health,
Instagram media plus lifetime insights, Facebook published feed and
`scheduled_posts`, Instagram due dry-run.

**Observation**

- TikTok *Four Thousand Weeks* is unchanged overnight: 236 views, 0 likes
  in Zernio. Account still 1 follower. Other live rows are flat versus
  17:26. Comments remain 0. Reach, watch, saves, shares and profile
  visits stay Not available.
- Same file on Instagram: 42 views / 40 reach / 1 like / 2.3s average
  (from 39 / 38 last evening). Sunday still `bq14-05` unread (0/0).
- Token health is `expiring_soon` (`2026-08-24T06:31:57Z`). The 09:05
  reconnect job fires after expiry.
- Facebook Sunday card published. Ten future Page rows remain, including
  today's 13:00 reservation card. Page insights remain Not available.

**Interpretation and decision**

- Overnight TikTok distribution stopped at yesterday's same-day bump.
  That is still far ahead of Instagram on the same file. On Instagram,
  *Four Thousand Weeks* is the strongest illustrated Reel so far (42/40
  and the only like in 20 hours; Commonplace is 44/41 after nine days).
  No hypothesis change. Do not treat the plateau as a fail, and do not
  add a second daily Reel.

**Next actions**

- Finish TikTok OAuth before 07:31 Europe/London.
- Let `bq14-06` take the 13:00 Instagram due path. Facebook is already
  queued.
- *Stoner* (`cr-06`) is today's dated cut after muted review. Do not
  re-upload Four Thousand Weeks.

### 23 August 2026, 17:26 Europe/London

**Platforms checked:** TikTok Zernio analytics after the 16:21 UTC sync,
Instagram media plus lifetime insights.

**Observation**

- Owner reported TikTok traction: more views than Instagram, likes, and a
  follower. API read-back: account still 1 follower. *Four Thousand Weeks*
  is now in inventory as
  `https://www.tiktok.com/@bookquotes.app/video/7677130725304503575` —
  236 views, 0 likes, 0 comments. Native likes can sit ahead of Zernio.
  Same-file Instagram: 39 views / 38 reach / 1 like / 2.3s average watch.
- Other TikTok rows since morning: Commonplace 859 / 2, intended Player of
  Games 690 / 1, Team of Rivals 684 / 0, Foster `#Zernio` 224 / 1, PoG
  duplicate 239 / 1. Comments remain 0. Reach, watch, saves, shares and
  profile visits stay Not available.
- Instagram 13:00 still `bq14-05` published and unread (0/0). Foster Reel
  still 1/2. Bank stills remain 0/0.

**Interpretation and decision**

- Same illustrated file: TikTok 236 vs Instagram 39. That matches the
  earlier not-like-for-like read. Treat TikTok as the distribution surface
  for these Reels; do not copy the Instagram skip pattern onto TikTok.
- One follower and a same-day view bump are not enough to raise hypothesis
  confidence or add a second daily Reel. Keep the dated week. Do not
  re-upload this MP4.

**Next actions**

- Leave *Four Thousand Weeks* alone. Next unused illustrated cut is
  Monday `cr-06` *Stoner*, after muted review.
- Reconnect TikTok before `2026-08-24T06:31:57Z` if the 09:05 job does
  not fire.

### 23 August 2026, 09:28 Europe/London

**Platforms checked:** TikTok Zernio analytics, Instagram media plus
lifetime insights, Facebook published feed.

**Observation**

- Instagram *Four Thousand Weeks* moved in 25 minutes: 3 views / 0 reach at
  09:03 to 19 views / 4 reach at 09:28. Average watch 0.57s. Likes, comments,
  saves and shares remain 0.
- TikTok inventory is unchanged from the 07:07 UTC sync. Four Thousand Weeks
  is still absent from analytics. Older rows are flat versus 08:46.
- Facebook post-level insights remain Not available
  (`pages_read_user_content` missing).

**Interpretation and decision**

- The Instagram bump is delivery, not engagement. Average watch is still a
  bounce. Too small for a content judgement. No hypothesis change.

### 23 August 2026, 09:03 Europe/London

**Platforms checked:** Graph identity, Facebook published feed and
`scheduled_posts`, Instagram media plus insights, TikTok Zernio posts and
token health, and the official TikTok Trends and Creative Codes guidance.

**Observation**

- Facebook is publishing normally: the 22 August TBR knockout is live at
  13:00 Europe/London and 11 future Page rows are queued through 2 September.
  Page post-level views, reach, clicks, reactions, comments and shares remain
  Not available through the current Graph read path.
- Instagram's 23 August *Four Thousand Weeks* Reel is live at
  `https://www.instagram.com/reel/DcX_ZYQCGja/`. Current lifetime insights are
  3 views, 0 reach, 0 likes, 0 comments, 0 saves and 0 shares. This is too
  little volume for a content judgement.
- TikTok has 1 follower and token health is `ok` through
  `2026-08-24T06:31:57Z`. The 72-hour read for the 18 August items is valid:
  intended Player of Games 689 views / 1 like, the duplicate 239 / 1, and
  Team of Rivals 684 / 0. Comments remain 0; retention, reach, saves, shares,
  profile visits and follows are Not available.
- The direct Four Thousand Weeks TikTok submit `7677130482354587670` reports
  published in the job path, but it is not yet present in the synced analytics
  inventory and has no read-back permalink. No second upload was attempted.
- No new comments, messages, recurring audience language or App Store outcome
  metrics were available.

**Interpretation and decision**

- The TikTok 72-hour numbers confirm distribution for the two intended 18
  August extras, but the Player duplicate and Team of Rivals extra still make
  them unsuitable for a clean creative comparison. No hypothesis confidence
  changed.
- Instagram has a live Reel but not enough delivery to judge its packaging.
  Facebook queue health is a publishing success, not evidence of downstream
  performance while Page insights remain unavailable.
- Keep the TikTok single-writer and duplicate hold. Do not use the new post's
  missing analytics row as zero, and do not upload a second copy.

**Next actions**

- Let the queued Facebook card publish at 13:00 Europe/London.
- Re-read TikTok after analytics finalisation and reconcile the new content ID
  before advancing `cr-06` or enabling a second daily slot.
- Continue the normal Instagram due path; the current content volume does not
  justify changing the creative direction.

### 21 August 2026, 08:55 Europe/London

**Platforms checked:** Graph identity, Facebook published feed and
`scheduled_posts`, Instagram media plus insights, TikTok Zernio posts and
token health, Instagram due dry-run.

**Observation**

- TikTok numbers are identical to last night: Commonplace 859 / 2, Player of
  Games 687 / 1, Team of Rivals 684 / 0, duplicate 239 / 1. Followers 0.
  Comments 0. Token `ok` through `2026-08-22T06:45:09Z`.
- Instagram Reels are unchanged (ToR 2 / 100% skip, PoG 4 / 100% skip).
  Last night's `bq14-02` still is live and unread: 0 views, 0 reach, 0 saves
  after about 15 hours.
- Facebook website hop remains published. Clicks and comments are still
  **Not available** on this token. Thirteen scheduled Page posts are
  readable; today's 13:00 item is `bq14-03`.
- Instagram due dry-run selects `bq14-03` and is ready. No new replies.

**Interpretation and decision**

- Overnight TikTok plateau continues. That is still a For You test that did
  not compound, not a collapse. Do not change the illustrated format on
  this signal.
- The evening still has not been distributed. One zero-reach card is not a
  creative verdict.
- No hypothesis confidence changed.

**Next actions**

- Keep the Mac awake for 12:50 / 13:00 Instagram `bq14-03`.
- Let Facebook publish `bq14-03` at 13:00. Do not add a second Facebook post.
- Review `03-foster.mp4` muted before 19:30. Do not `--approve` until then.
  Do not use the rejected Remotion `category-reels/` file.

### 20 August 2026, 18:10 Europe/London

**Platforms checked:** Instagram due path, live media list, Facebook already-published hop.

**Observation**

- Instagram `bq14-02` is now live: `17893658793394131`,
  `https://www.instagram.com/p/DcRRJ61iI6X/`.
- The 13:00 due job did run on 19 and 20 August. Both stopped on
  `instagram_png_unsupported`. This was not a Mac-asleep miss.
- Facebook website hop remains the only Facebook post today. TikTok was not used.

**Interpretation and decision**

- The still-card due path needs a JPEG conversion before Graph, same as Reel covers.
  That is an automation defect, not a content verdict.
- No hypothesis confidence changed.

**Next actions**

- Leave tomorrow's 13:00 due to publish `bq14-03` through the fixed JPEG path.
- Keep *Foster* on 21 August 19:30 after a muted review. Do not re-upload cr-02.

### 20 August 2026, 09:04 Europe/London

**Platforms checked:** BookQuotes Graph identity, Facebook and Instagram published-media lists,
read-only Instagram due selection, TikTok Zernio analytics and token health.

**Observation**

- Facebook's latest API-readable published card is `bq14-01` (`122108483445415831`), created
  19 August at 13:00 Europe/London. Post-level reach, views, interactions, comments, shares,
  saves, link clicks and follows are **Not available** from this token/read path.
- The logged Facebook website-hop object (`122108977917415831`) could not be read: Graph returned
  a deprecated singular-status error. The current list endpoint does not expose the scheduled
  queue, and the last native Scheduled read showed no scheduled posts. The queue is therefore
  unresolved, not confirmed empty or confirmed full. No duplicate scheduling attempt was made.
- Instagram has no 19 August `bq14-01` item in the current media list. The read-only due check
  selected `bq14-02` for 13:00, but no publish occurred in this audit. Latest listed Instagram
  media remains the 18 August Team of Rivals Reel.
- TikTok's latest analytics sync is `2026-08-20T07:39:12Z`: Team of Rivals 683 views / 0 likes,
  Player of Games intended 687 / 1, same-caption duplicate 239 / 1, and Commonplace Ritual
  859 / 2. Comments are 0, followers are 0, and reach, watch completion, saves, shares,
  profile visits, link clicks and follows are **Not available** in this read.
- TikTok account access is active and analytics-enabled. Token health is **ok** through
  `2026-08-21T06:07:17Z`; the reconnect problem is cleared.

**Interpretation and decision**

- Token recovery removes an operational access blocker, but it does not repair the publishing
  integrity incident. The duplicate Player upload remains an exclusion from creative comparison.
- The four TikTok posts have plateaued relative to the prior audit; this is not enough evidence to
  change the reader-fit or illustrated-format priors. No hypothesis confidence changed.
- The Facebook queue source conflict is still a measurement and scheduling-integrity issue, not a
  reason to create another copy. Instagram's missed 19 August card remains an automation/awake
  path issue rather than a content verdict.

**Next actions**

- Keep the TikTok single-writer hold and second-slot hold. Reconcile writer, duplicate guard and
  native/Zernio state before `cr-03` Foster is eligible.
- Do not schedule another Facebook copy while the Graph/native queue disagreement remains.
- Keep the Mac awake for the approved Instagram due path, but do not run the due command manually
  during this audit. No routine or sensitive replies are awaiting action.

### 20 August 2026, 07:10 Europe/London

**Platforms checked:** Graph identity, Facebook posts and `scheduled_posts`, Instagram
media plus Reel insights, TikTok Zernio posts and token health.

**Observation**

- TikTok illustrated cuts have stopped adding meaningful views overnight: ToR 683,
  PoG 687 plus duplicate 239, Commonplace 859. Likes 0–2. Comments 0. Followers 0.
- Instagram illustrated stills remain 2–4 views and 100% 3-second skip. The 19 August
  `bq14-01` still is missing from Instagram media; Facebook published that card.
- Today's Facebook 13:00 website hop is still scheduled and unpublished
  (`122108977917415831`). Instagram due is ready for `bq14-02`.
- TikTok token `expiring_soon` at 08:04 UTC. Reconnect browser opened.

**Interpretation and decision**

- Overnight plateau on TikTok is consistent with a For You test that did not
  compound, not with a collapse. Do not change format on that signal alone.
- Instagram still has not distributed the illustrated cuts. Yesterday's missed still
  is an operator/Mac-awake failure, not a creative result.
- No hypothesis confidence changed.

**Next actions**

- Finish TikTok OAuth before 09:04.
- Keep the Mac awake for 12:50/13:00 Instagram `bq14-02`.
- Let the Facebook website hop publish at 13:00. Do not re-upload cr-02 tonight.
- Review `03-foster.mp4` before Friday 19:30.

### 19 August 2026, 09:05 Europe/London

**Platforms checked:** BookQuotes Graph identity, Facebook posts and `scheduled_posts`,
Instagram media plus Reel insights, TikTok Zernio posts and token health.

**Observation**

- TikTok illustrated cuts now have overnight distribution. *Player of Games*
  `7675397759196957954` 681 views / 1 like; duplicate `7675398121542929667` 235 / 1;
  *Team of Rivals* `7675422232285433110` 514 / 0. Commonplace remains 859 / 2. All
  comments 0. Followers still 0.
- The same illustrated files on Instagram have 2–4 views and a 100% 3-second skip.
  That is a distribution gap, not a format verdict.
- Facebook 18 August text posts published on time. The 19 August–1 September 13:00
  bank is now on Graph (14 rows). Today's card is `bq14-01`.
- TikTok token `expiring_soon` at 08:45 UTC. Reconnect browser opened. Instagram
  comments empty. Facebook comment edge not granted. App Store outcomes still null.

**Interpretation and decision**

- The illustrated stills-plus-type grammar is the first BookQuotes recommendation
  format with same-day TikTok distribution. Do not treat 681 vs 514 as a book
  winner; both are extras, one title was posted twice, and watch-through is not in
  Zernio.
- Keep the dated 13:00 bank. Do not re-upload `cr-01` at 19:30. Do not add a
  website-link post onto these Reels.
- No hypothesis confidence changed. Need three comparable illustrated posts and
  Instagram distribution before calling the format supported.

**Next actions**

- Finish the TikTok OAuth reconnect this morning.
- Let `instagram-due` publish `bq14-01` at 13:00 if the Mac is on.
- Review `cr-03` *Foster* before the 21 August 19:30 slot.

### 19 August 2026, 09:08 Europe/London: source reconciliation and duplicate incident

**Platforms checked:** Meta Published and Scheduled Content Library, Graph read-back, Facebook and
Instagram inbox surfaces; TikTok Studio Recent posts, dashboard and Zernio analytics read-back.

**Observation**

- Meta's visible Scheduled tab says `No scheduled posts`, but the Graph/control-plane status block
  records 14 approved Facebook rows from 19 August through 1 September. A live attempt to schedule
  approved `bq14-01` was refused by the publishing guard as `duplicate_copy_refused`, so no new item
  was created. This is a source discrepancy, not proof that the queue is empty or full.
- Facebook's visible Published table confirms the two 18 August 13:00 text posts at reach 0, views
  0 and exposed interaction fields 0. The latest 17 August 13:10 post is reach 1, views 0.
- Instagram's current native Meta table shows the 18 August Player of Games Reel
  `18022991393885494` at 4 views / 4 reach, 8 seconds total watch time and 2 seconds average play
  time; Team of Rivals `18060518723770036` at 2 views / 2 reach, 8 seconds total watch time and 3
  seconds average play time. Both show 0 visible engagement and a 100% three-second skip rate in
  the latest Graph read. These are too small for a format verdict.
- TikTok's latest synced account is active, analytics-enabled and token-healthy through
  20 August 08:04 UTC. The native table shows nine Public posts. The Player of Games caption was
  published twice on 18 August: `7675397759196957954` at 681 views / 1 like and
  `7675398121542929667` at 235 / 1. Team of Rivals `7675422232285433110` is 514 views / 0 likes
  in the latest Zernio sync and 587 / 0 in the native table. Commonplace `7674952452055076118`
  is 859 / 2; older rows remain at 0. All comments are 0 and followers remain 0.
- Facebook comments, Instagram comments/Direct and TikTok latest comments are empty. No routine
  reply was made. App Store outcomes remain unavailable.

**Interpretation and decision**

- The duplicate Player of Games post is a publishing-integrity failure. It invalidates treating the
  two rows as independent tests and does not justify increasing cadence. Team of Rivals was logged
  as an owner-requested extra format test, but it is not the dated 20 August slot.
- Freeze further TikTok uploads until the single-writer path has reconciled native and Zernio state.
  Keep one 19:30 establishment slot as the intended baseline after the hold is cleared, and keep
  the second daily slot disabled until seven comparable, non-duplicated posts have data.
- Do not classify the illustrated format from Instagram's tiny sample or from the two duplicate
  TikTok rows. The useful signal is that reader-led illustrated Reels now receive distribution;
  downstream value remains unproven.

**Next actions**

- Reconcile the Meta UI queue against the Graph queue before any further Facebook scheduling.
- Trace the TikTok single-writer/duplicate guard and preserve both duplicate content IDs for audit;
  do not delete or re-upload automatically.
- Review `cr-03` Foster for the next eligible slot only after the hold is explicitly cleared.

### 18 August 2026, 09:01 Europe/London

**Platforms checked:** Meta Business Suite BookQuotes Published and Scheduled Content Library,
Facebook comments, Instagram comments and Direct; TikTok Studio dashboard, native Recent posts,
Inspiration and Account Check.

**Observation**

- Facebook Published shows the 17 August 13:10 post `122108480163415831` at reach 1, views 0,
  viewers 0, interactions 0, likes 0, comments 0, shares 0, saves 0 and follows 0. Watch time and
  link clicks are Not available. A separate 17 August 13:00 prompt `122108480745415831` is also
  visible with all exposed metrics at zero.
- Facebook Scheduled shows only two Public Facebook-only, unboosted rows, both at 18 August 13:00.
  This conflicts with the older logged 15-item bank queue. The queue was not edited or extended
  while the native state was contradictory.
- Instagram's latest published item is the presidential-biographies Reel
  `17905441377304338`, published 17 August at 11:54. The current native read-back is 32 views,
  26 reach, 38 seconds watch time and 1 second average play time; visible interactions, likes,
  comments, shares and saves are 0. The current row does not expose follows, saves or link clicks.
- TikTok Recent posts shows `7674952452055076118` once as Public at
  `https://www.tiktok.com/@bookquotes.app/video/7674952452055076118`, published 17 August at
  11:55. The row reads 855 views, 2 likes and 0 comments. The five older BookQuotes rows remain at
  0 views, 0 likes and 0 comments. This is the first non-zero attributable native TikTok result.
- The TikTok Account Check URL resolved to the signed-in Studio surface with no visible warning or
  restriction text, but no formal account-health report was exposed. Treat that as a limitation,
  not as a guarantee that no restriction exists.
- Facebook comments, Instagram comments/Direct and TikTok comments were empty. No routine reply
  was made. App Store downloads, activations and sales remain Not available.

**Interpretation and decision**

- The TikTok distribution and attribution blocker has materially eased: one post is Public once and
  has a native addressable analytics entry. That does not yet establish a creative winner; the
  Commonplace Reel has only one meaningful result.
- Activate the TikTok establishment phase at one reader-first post per day at 19:30 Europe/London,
  maintaining the 60/20/15/5 mix. The next eligible prepared item is Category Reel `cr-01` (Player
  of Games) on 19 August. Do not introduce a second daily slot until seven comparable posts have
  data.
- Keep Facebook at one primary item per day, but do not schedule into the contradictory native
  queue until its saved rows are reconciled. Do not infer topic failure from Facebook zeroes or the
  small Instagram Reel sample.
- No hypothesis confidence or result label changed. The next useful comparison is distribution and
  downstream value across the first seven TikTok establishment posts.

**Next actions**

- Reconcile the Facebook Scheduled Library against the bank before adding the missing future days.
- Let the TikTok reconnect job refresh the expiring token, then advance `cr-01` through the full
  evidence, rights and phone-sized preflight gates for the 19 August 19:30 slot.
- Keep all sensitive, billing, privacy, account-health and App Store replies drafted for review;
  none are currently awaiting approval.

### 13 August 2026, Meta write-scope incident

**Platforms checked:** BookQuotes-only Graph CLI against Page `1246405755221229` and Instagram
`17841434821362428`.

**Observation**

- A refreshed user token now grants Facebook and Instagram write names:
  `pages_manage_posts` and `instagram_content_publish`, plus
  `instagram_manage_comments`. Read scopes remain granted. Identity is still
  `api_identity_verified` for BookQuotes / `bookquotes.app`.
- Facebook listing still returns 19 owned posts. Instagram listing still returns 0 published
  media items.
- A probe `update --approve` executed against the live 13 August 13:00 post
  `1246405755221229_122107333143415831` and replaced its caption with `dry-run-only`.
  That was an operator error, not a publishing decision. The original caption is not in the
  repo.

**Interpretation and decision**

- Token auth now covers Facebook and Instagram for the bound BookQuotes assets.
- Facebook and Instagram publication remain review-gated. The runtime policy still has
  `writes_enabled` false. Instagram published-media edit remains unsupported.
- Restore the 13 August caption from Meta Business Suite before any creative read-back of
  that post.

**Next actions**

- Restore post `1246405755221229_122107333143415831` from Business Suite edit history.
- Keep `--approve` off unless a specific, rights-cleared mutation is requested.

### 13 August 2026

**Platforms checked:** Meta Business Suite BookQuotes Page, Published and Scheduled Content
Library, Facebook comments and Inbox; TikTok Studio dashboard, Content and Account Check routes;
Meta Business Suite Instagram asset.

**Observation**

- Facebook's 12 August `Try the 24-hour highlight test` prompt is Published once at 13:00. The
  initial native read-back shows reach 1, visible views, viewers, follows, interactions, likes,
  comments, shares, saves and link clicks at 0, with watch-time fields Not available. The queue is
  reconciled and contains one Public, Facebook-only, unboosted item per day from 13 through 18
  August at 13:00 Europe/London.
- Facebook comments reports `No comments` and Inbox shows no message requiring action. No routine
  reply was made and no approval-required draft is outstanding.
- TikTok Studio was initially readable as `@bookquotes.app` and showed 1 account-level video view
  in the last seven days; profile views, likes, comments and shares were 0. The view is not
  attributable to a content ID. The Content and Account Check routes then returned `Access Denied`.
- The last readable TikTok recent-post surface still showed the 5 August `The Three-Body Problem`
  Reel and the 31 July Culture Reel. No TikTok post has been added since 5 August. Instagram's
  `@bookquotes.app` asset is visible in Meta Business Suite, but profile editing is blocked by
  account verification and no Instagram publication or performance data is verified.

**External signals**

- TikTok's [Creative Center guidance](https://ads.tiktok.com/help/article/creative-center) remains
  the authoritative place to inspect current trends, keywords, creative patterns and best
  practices. The logged-in Inspiration surface was dominated by unrelated news and entertainment
  topics today, so no generic trend was promoted into the BookQuotes queue.
- TikTok's [BookTok 2026 summer reading list](https://newsroom.tiktok.com/the-booktok-communitys-2026-summer-reading-list?lang=en)
  reports more than 80 million global #BookTok posts as of 1 June 2026. This supports the reader
  community as a durable context, not a reason to change BookQuotes cadence without account data.

**Interpretation and decision**

- Facebook is operational: the identity, publication, queue, privacy and no-boost checks agree.
  The one reach signal is too small for a creative or timing decision; continue the existing
  reader-led queue.
- TikTok has moved from literal account-level zero to one un-attributed view, but this is still a
  distribution and measurement blocker. Do not classify any creative, activate routine posting or
  move to two posts per day from this signal.
- Instagram is connected at the Business Suite asset level but not operationally verified for
  profile editing or publishing. Keep Instagram manual and separate from Facebook reporting.
- No hypothesis confidence or experiment result label changed.

**Next actions**

- Keep Facebook's six-day verified queue and collect the 12 August prompt's 24-hour read-back on
  the next run.
- Restore TikTok's native Content and Account Check access, then require one attributable post
  analytics entry before any new upload or cadence increase.
- Complete Meta's Instagram account-verification step manually before profile changes or Instagram
  publishing are attempted.

### 14 August 2026, 08:09 Europe/London

**Platforms checked:** Meta Business Suite BookQuotes Page, Published and Scheduled Content
Library, Facebook comments and Inbox; TikTok Studio dashboard and account-check route; Meta Business
Suite Instagram account settings.

**Observation**

- The 13 August 13:00 Facebook item published once, but the Published table displays the
  placeholder caption `dry-run-only` for content ID `122107333143415831`. Native visible metrics are
  reach 2, views 2 and viewers 2; interactions, likes, comments, shares, saves, follows and link
  clicks are 0, and watch-time fields are Not available. This invalidates creative interpretation
  of that item until its intended caption is restored.
- The Facebook queue remains healthy at five future Public, Facebook-only, unboosted items for 14
  through 18 August at 13:00 Europe/London. No duplicate, comment or message was found.
- TikTok Studio initially read `@bookquotes.app` and showed 1 un-attributed account-level video view
  in the last seven days, with profile views, likes, comments and shares at 0. The account-check
  route redirected to the dashboard and did not provide an account-health result. The visible
  recent-post surface still contains the Three-Body Problem and Player of Games posts; no new
  TikTok post has been verified since 5 August.
- Meta Business Suite settings shows the connected `@bookquotes.app` Instagram asset, but profile
  editing remains verification-gated and no Instagram publication or native performance data is
  verified.

**Interpretation and decision**

- Facebook distribution is measurable at a very small level, but the placeholder caption is a
  content-integrity blocker. Do not use the 2-reach/2-view signal to judge the creative, and do not
  mutate the live post automatically.
- TikTok remains a distribution and measurement blocker, not evidence that the current science-
  fiction creative is bad. Keep publishing and the two-a-day cadence paused.
- Instagram is connected at the asset level but not operationally verified for profile editing or
  publishing. Keep it separate from Facebook reporting.
- No hypothesis confidence or experiment result label changed.

**Next actions**

- Restore the 13 August Facebook caption through an approved Business Suite edit-history action,
  then capture a corrected read-back before using the post in learning comparisons.
- Keep the Facebook queue running while treating the placeholder item as an incident; do not use
  the CLI `--approve` path for testing.
- Restore TikTok Content/Account Check access and require one attributable post analytics entry
  before any upload or cadence increase.
- Complete Meta's Instagram account-verification step manually before profile changes or Instagram
  publishing are attempted.

### 15 August 2026, 09:04 Europe/London

**Platforms checked:** Meta Business Suite BookQuotes Published and Scheduled Content Library,
Facebook and Instagram comments/Inbox, Instagram account settings; TikTok Studio dashboard, recent
posts and account-check route.

**Observation**

- The scheduled Facebook text item for 14 August published once at 13:00 as content ID
  `122107651779415831`. Visible native reach, views, viewers, interactions, likes, comments,
  shares, saves, follows and link clicks are all 0; watch-time fields are Not available.
- An additional Facebook Reel published at 12:47 as `122107649667415831` and also has visible
  metrics at 0. This resulted in two primary Facebook items on 14 August and is logged as an
  extra-slot observation, not as evidence for a higher routine cadence.
- The 13 August Facebook placeholder incident remains live: `dry-run-only`, reach 2, views 2,
  viewers 2, all other visible engagement 0. The caption was not changed. The future queue has
  four Public Facebook-only items for 15 through 18 August at 13:00, below the seven-day target
  but above the three-day alert threshold.
- Meta Published read-back confirms three Instagram Reels. The 14 August 22:15 Commonplace Ritual
  Reel has reach 27 and views 31, with viewers/watch-time Not available and visible engagement 0.
  The 15 August 08:12 intro Reel and the 08:21 library-cover variant each show 0 views so far;
  reach/viewers/watch-time are Not available at this early checkpoint. The two intro variants share
  overlapping core copy and require a duplicate-candidate review before further Instagram posting.
- Facebook and Instagram comments show no comments. No Instagram direct message requiring action
  was visible. No routine reply was made.
- TikTok Studio still shows only two BookQuotes posts, latest 5 August at 22:02. The dashboard
  shows one account-level video view, profile views/likes/comments/shares 0, and no attributable
  content ID. The 14 August adapter attempt failed with `Daily active user quota reached` before
  TikTok created a content ID. The account-check route redirected to the dashboard and returned
  placeholder metrics.

**Interpretation and decision**

- Facebook has functioning native publication, but the extra same-day Reel means the current output
  should not be used to justify a higher cadence. The queue needs rebuilding toward the seven-day
  target without duplicating or silently editing the live placeholder.
- Instagram now has a measurable early signal on the first test Reel, but the two later intro posts
  are too new and not a clean comparison because their copy overlaps. Do not infer a winner or
  automatically delete either post.
- TikTok remains a native distribution and measurement blocker. The adapter quota failure is an
  operational failure, not a creative verdict, and does not satisfy the runbook's native validation
  gate. Keep TikTok posting and the two-a-day cadence paused.
- No hypothesis confidence or experiment result label changed.

**Next actions**

- Restore the 13 August Facebook caption through an approved Business Suite edit-history action.
- Rebuild the Facebook queue beyond 18 August only after checking for concurrent scheduler writes;
  do not create a duplicate 15 August item.
- Treat the 14 August Instagram Reel as the first early baseline, wait for 24-hour read-back on the
  two intro variants, and review the duplicate candidate manually before any further Instagram
  publishing.
- Resolve TikTok's native account/content access and quota state, then require one attributable
  native post analytics entry before retrying or increasing cadence.

### 17 August 2026, 09:03 Europe/London

**Platforms checked:** Meta Business Suite BookQuotes Published and Scheduled Content Library,
Facebook comments and Instagram comments/Direct; TikTok Studio dashboard, native Recent posts and
Account Check.

**Facebook seven-day review**

- The 16 August reading-reset prompt published once at 13:01 as content ID
  `122108191239415831`. At the 24-hour-plus checkpoint, visible reach, views, viewers,
  interactions, comments, shares, saves, link clicks and follows are all 0; watch-time fields are
  Not available.
- The visible seven-day sample remains distribution-starved: the 13 August placeholder is still
  at 2 reach / 2 views / 2 viewers, the 14 August text and extra Reel are at 0, the 15 August
  reading-list prompt is at 0, and the 16 August reading-reset prompt is at 0. Non-follower reach,
  meaningful comments, shares, saves, profile visits, link clicks, follows and App Store signals are
  Not available or zero where the native table exposes them.
- The Scheduled Library contains only two future Public Facebook-only, unboosted items: 17 and 18
  August at 13:00. The queue is therefore shorter than the three-day alert threshold and below the
  seven-day target. No replacement was scheduled while the `dry-run-only` caption incident and
  concurrent publishing path remain unresolved.
- No Facebook comments or Instagram comments/Direct messages were visible. No routine reply was
  made.

**Facebook interpretation and decision**

- There is no defensible strongest or weakest creative by downstream value: every recent item has
  either near-zero distribution or an unresolved publication-integrity confound. Do not classify the
  reading prompt, reset prompt or Reel as a topic or format failure.
- Keep the Facebook cadence at one primary item per day. Do not increase to two daily items until
  the placeholder caption is restored through approved Business Suite edit history and the queue is
  reconciled in the Scheduled Library.

**Instagram supporting read-back**

- Three Reels remain live. The 14 August Commonplace Reel reads 41 reach / 44 views; the 15 August
  08:12 intro reads 12 / 12; and the 08:21 library-cover intro reads 7 / 7. Visible likes,
  comments, shares, saves and follows remain 0, while viewers, completion and full retention are
  Not available. The two intro variants still overlap in copy, so this is not a clean comparison.

**TikTok seven-day review**

- Native Recent posts now lists five Public BookQuotes videos, correcting the earlier incomplete
  inventory: the 28 July marked-page product Reel, two 29 July biography Reels, the 31 July Player
  of Games route, and the 5 August Three-Body Problem route (`7670655931193068823`). There has
  been no new TikTok post since 5 August.
- All five native rows show 0 views, 0 likes and 0 comments. Native reach, viewers, watch time,
  completion, saves, shares, profile visits, follows and link taps are not exposed in the current
  Content view. The dashboard key metrics remain `--`, and the Account Check route now returns
  Access Denied rather than an account-health result. A separate Zernio health read reports synced
  analytics access, but that does not replace the required native account-health and attributable
  read-back gate.
- No post can be ranked as strongest or weakest. The zeros are evidence of absent visible
  distribution, not evidence that the creative topic failed. No confidence or experiment result
  label changed.

**TikTok portfolio and next test**

- Keep the preparation portfolio at 70% reader-fit/use-condition recommendations, 20% adjacent
  history, culture and annotation bridges, and 10% controlled native-photo/slideshow/audio tests.
- Publishing and the proposed two-a-day cadence remain paused until the native account check and
  attributable analytics gate is clear. The 14 August Zernio attempt remains a quota failure with
  no TikTok content ID; it must not be counted as a creative result or duplicated.

**App Store and attribution**

- No new App Store outcome signal is available. The current authorized read path still lacks
  App Analytics, Sales and Finance report access, so downloads, activations, sales and proceeds are
  not inferred from social zeros.

**Next actions**

- Restore the 13 August Facebook caption through an approved Business Suite edit-history action,
  then extend the queue only after the Scheduled Library confirms each saved item.
- Keep the Instagram duplicate candidate for manual review; do not delete or publish another Reel
  automatically.
- Reconnect or verify the TikTok/Zernio account before its reported token expiry, then require one
  attributable native post analytics entry before any retry or cadence increase.

### 16 August 2026, 09:02 Europe/London

**Platforms checked:** Meta Business Suite BookQuotes Published and Scheduled Content Library,
Facebook and Instagram comments/Inbox, Instagram account settings; TikTok Studio dashboard, recent
posts and account-check route.

**Observation**

- The 15 August Facebook reading-list prompt published once at 13:01 as content ID
  `122107908201415831`. Visible reach, views, viewers, interactions, likes, comments, shares,
  saves, follows and link clicks remain 0; watch-time fields are Not available.
- The 13 August `dry-run-only` placeholder remains live at reach/views/viewers 2/2/2, and the 14
  August text plus extra Reel remain at visible zeroes. The future Facebook queue is now three
  Public Facebook-only items for 16 through 18 August at 13:00, below the seven-day target but at
  the three-day threshold. No new schedule item was created while the concurrent publishing path
  and caption incident remain under review.
- Instagram read-back now shows reach/views of 41/44 for the 14 August Commonplace Ritual Reel,
  12/12 for the 15 August 08:12 intro Reel and 7/7 for the 08:21 library-cover variant. Visible
  engagement is 0 across all three. Viewers, completion, saves and full retention details are Not
  available. The two intro variants continue to share overlapping copy and are not a clean A/B test.
- Facebook and Instagram comments are empty, and Instagram Direct shows no messages. No routine reply
  was made.
- TikTok still has only two native BookQuotes posts, latest 5 August. The dashboard remains at one
  unattributed account-level video view and zero profile views, likes, comments and shares. The
  account-check route redirects to the dashboard without account-health evidence. No TikTok upload,
  schedule, edit, deletion or reply was made.

**Interpretation and decision**

- Facebook publication is functioning, but zero engagement across recent items and the unresolved
  placeholder mean there is no basis for increasing the Facebook cadence or judging the creative.
  The queue needs replenishing toward seven days after the concurrent write path is reconciled.
- Instagram has the first measurable reach signal, but no downstream engagement or retention data.
  Treat the 14 August Reel as an early baseline only; do not call the two intro variants a winner or
  delete either automatically.
- TikTok remains an access, distribution and attribution blocker. The two-a-day cadence stays paused.
- No hypothesis confidence or experiment result label changed.

**Next actions**

- Restore the 13 August Facebook caption through an approved Business Suite edit-history action and
  reconcile the scheduler before extending the queue.
- Wait for fuller Instagram retention data and manually decide whether the duplicate intro variant
  should remain live.
- Resolve TikTok account-health and quota state, then require one attributable native post entry
  before retrying publication.

### 12 August 2026

**Platforms checked:** Meta Business Suite BookQuotes Page, Published and Scheduled Content
Library, and Facebook comments; TikTok Studio Content, Analytics, Settings and comments.

**Observation**

- Facebook's 11 August reading-life prompt published once at 13:00. Native visible metrics remain
  0 for reach, views, viewers, follows, interactions, likes, comments, shares, saves and link
  clicks; watch-time fields are Not available. The future queue reads back one Public,
  Facebook-only, unboosted item per day from 12 to 18 August at 13:00.
- TikTok `@bookquotes.app` still has five Public posts, latest 5 August at 22:02. All visible
  post-level counts and the Last-7-days account analytics remain 0; retention, completion, saves,
  profile visits, follows, link taps and attributable post analytics are Not available. Comments
  reports `No comments yet`. Settings confirms the account is public, but the available web Creator
  Tools menu exposes Analytics only and does not expose Account Check.
- Instagram remains disconnected. Facebook comments remains empty.

**Interpretation and decision**

- No Facebook creative conclusion is possible from zeroes at this volume. Continue the verified
  queue and wait for comparable downstream signals.
- TikTok remains a distribution and measurement blocker, not a verdict on the science-fiction or
  biography creative. Do not upload, schedule, or increase to two daily posts until a controlled
  post has attributable views and normal analytics.
- No hypothesis confidence or experiment result label changed.

**Next actions**

- Reconcile the 12 August Facebook publication and collect its 24-hour metrics on the next run.
- Keep TikTok publishing paused; check Account Check from the native mobile/creator surface if the
  user can access it, then retry one controlled post only after analytics attribution is visible.

### 11 August 2026

**Platforms checked:** Meta Business Suite BookQuotes Page, native Scheduled Library and Facebook
Inbox/comments; TikTok Studio Content, Analytics, Settings and comments.

**Observation**

- Facebook native reconciliation caught and corrected a date-placement error. The repaired queue
  now reads back one Public, Facebook-only, unboosted item per day from 11 to 18 August at 13:00
  Europe/London. A duplicate copy of the 13 August margin-notes prompt was deleted; the valid item
  remains once.
- TikTok account `@bookquotes.app` lists five Public posts once. The latest is the
  `The Three-Body Problem` reader-fit Reel, content ID `7670655931193068823`, published 5 August
  at 22:02. Visible post and Last-7-days account metrics are all 0; deeper distribution and
  retention measures are Not available. TikTok comments reports no comments.
- Instagram is still disconnected. Facebook comments reports no comments and Inbox shows no
  message requiring action.

**Interpretation and decision**

- The Facebook issue was operational and is resolved for the current queue; future runs must always
  verify native row date, privacy, identity and duplication after each reschedule or delete.
- TikTok zeroes cannot distinguish failed distribution from an empty account signal because the
  attributable analytics surface is still unavailable. Do not classify the science-fiction topic,
  Reel packaging or cadence as a creative failure and do not start two-a-day publishing yet.
- No hypothesis confidence or experiment result label changed. Instagram has no measurable data.

**Next actions**

- Keep the verified Facebook queue running and collect the first 24-hour reach, views, comments,
  shares, saves, profile visits, link clicks and follows for each published item.
- Resolve TikTok account-health/analytics attribution before another upload or schedule action;
  inspect the native Account Check surface and verify that a new post receives non-zero attributable
  views before increasing cadence.

### 8 August 2026, 08:09 BST

**Platforms checked:** Meta Business Suite BookQuotes Page, Content Library, Scheduled Library and
Inbox; TikTok Studio Content, Analytics, Settings and comments; official TikTok Creative Center
guidance.

**Publishing and measurement**

- Facebook identity is confirmed as BookQuotes. The 7 August `Find the line` Reel is published once
  at 18:30 with content ID `122105782647415831`; visible metrics remain 0. The 8 August reader
  prompt is listed in Published at 13:00 with visible metrics 0. Native Scheduled Library read-back
  confirms three future Public items: 9 August 10:00 book-club carousel, 10 August 13:00 text prompt,
  and 11 August 13:00 text prompt. Facebook Inbox showed no new messages or comments.
- TikTok lists five Public posts once. `7670655931193068823` is approximately 58 hours old with
  0 views, 0 likes and 0 comments. Last-7-days Analytics is 0 for video views, profile views, likes,
  comments and shares; traffic source and search queries have insufficient data. Settings is public
  and comments reports `No comments yet`.
- TikTok's 72-hour checkpoint is due at 22:02 tonight. Deeper retention, completion, saves, profile
  visits, follows, link taps and attributable post analytics remain Not available.

**Learning and decision**

- No hypothesis or result label changed. The zeroes are account evidence, but without attributable
  analytics they remain a distribution/measurement blocker rather than evidence that the Reel,
  science-fiction topic or packaging has failed.
- TikTok native research remains constrained: current official guidance explains that Creative Center
  Trends can be filtered by industry/time and inspected for trendlines, related videos, audience
  insights and regional popularity, but no comparable current UK BookTok sample was accessible in
  this run. No style-catalogue entry was added. Sources: `https://ads.tiktok.com/help/article/how-to-use-trends`
  and `https://ads.tiktok.com/help/article/creative-center`.

**Next actions**

- Read the TikTok 72-hour checkpoint tonight, then keep or change the gate based on attributable
  evidence rather than posting volume.
- Let the Facebook queue run through 11 August and compare downstream actions when non-zero data
  arrives. Instagram remains unconnected and has no verified publishing or measurement state.

### 7 August 2026, 21:45 BST

**Platforms checked:** Meta Business Suite BookQuotes Page, Content and Insights; Google Search
Console `bookquotes.uk` Sitemaps; public domain/SEO endpoints.

**Publishing and measurement**

- Meta is visibly operating as the `BookQuotes` Page, which has 0 followers. Instagram remains
  unconnected.
- The 28-day Insights overview (10 July-6 August) reports 19 views, 3 new viewers and 100% of the
  visible audience as non-followers. The account sample remains too small for format or timing
  conclusions.
- The Content insights table shows the 3 August annotation-debate Reel at reach 1, view 1 and viewer
  1. The 4-7 August items display zero visible reach/views at the inspected checkpoints. The
  7 August `Find the line` Reel is present once as Published after its 18:30 slot.
- Google Search Console already contains `https://bookquotes.uk/sitemap.xml`, submitted and last read
  on 7 August with status `Success`, 15 discovered pages and 0 discovered videos. It was not
  submitted again. Before the approved action, URL Inspection reported the homepage as unknown to
  Google. The homepage indexing request then completed once and Google added it to the priority
  crawl queue; this is a request state, not evidence that indexing has completed. Performance is
  still processing and shows no clicks or impressions.
- The live canonical HTTPS homepage, robots file and all 15 sitemap URLs pass. HTTP currently serves
  200 without a redirect and `www.bookquotes.uk` does not resolve; these are deployment/domain
  defects, not search-content results.
- No Meta post was created, scheduled, edited, deleted or replied to in this audit. The next
  rights-safe Facebook execution is preflighted in `FB001HighlightTest.md` but remains a draft until
  the native Scheduled Library can be read back.

**Learning and decision**

- There is still insufficient distribution to classify any content treatment. Do not raise cadence
  or label a creative winner/loser.
- Search instrumentation is active enough to begin collecting evidence, but no query/page
  performance claim should be made until Search Console exposes it.
- Structured evidence and deterministic scorecard generation now live in `GrowthEvidence.json`,
  `GrowthOperatingSystem.md` and `GrowthScorecard.md`. Narrative logs remain the audit trail.

**Next actions**

- Deploy and verify canonical HTTP/`www` redirects, then rerun the host matrix.
- Schedule FB-001 once only after BookQuotes identity, Planner and Scheduled Library are available
  together; read back the native entry before changing its structured status from `draft`.
- Record the 24-hour and 72-hour `Find the line` checkpoints without treating zero reach as a
  creative verdict.

### 7 August 2026, 08:01 BST

**Platforms checked:** Meta Business Suite BookQuotes Published, Scheduled, Planner and Facebook
Inbox/comments; TikTok Studio Content, Analytics, Settings and comments route; official TikTok
Creative Center sources.

**Publishing and measurement**

- Facebook's 6 August reader prompt is Published once at 13:00 with content ID
  `122105430807415831`. Visible reach, views, viewers, follows, interactions, likes, comments,
  shares, saves and link clicks are all 0; watch-time and other unavailable cells remain Not
  available.
- The confirmed Facebook queue now covers 7 August 18:30 (`Find the line` Reel), 8 August 13:00
  (new text prompt) and 9 August 10:00 (book-club carousel). All three are Public, Facebook-only,
  and visible in the native Scheduled Library. No boost, story share or cross-post is enabled.
- Facebook Inbox and Facebook comments show no comments or messages. No replies were made.
- TikTok's `7670655931193068823` is approximately 34 hours old and remains at 0 views, likes and
  comments. The four older posts remain at visible zeroes. Analytics still shows 0 video views,
  profile views, likes, comments and shares, with no traffic-source or search-query data.
- TikTok Settings confirms the account is public. The TikTok Studio comments route returned Access
  Denied, so comments and messages are Not available rather than zero. No further TikTok publication
  was attempted.

**Learning and decision**

- The new post has now passed the 24-hour-plus checkpoint without attributable distribution. This
  strengthens the account-state or measurement-blocker interpretation, but still does not establish
  that the reader-fit creative failed. No hypothesis confidence or experiment result label changed.
- Official Creative Center material continues to support search-shaped reader questions, useful
  explanations and comment-led participation as the next packaging priors. The indexed `#reading`
  result is region- and time-sensitive and was not treated as current UK performance evidence.

**Next actions**

- Do not publish, schedule, edit or delete another TikTok post until Account Check and attributable
  analytics are available. Recheck the 72-hour checkpoint after 8 August 22:02 BST.
- Monitor the Facebook 7-9 August queue and record live URLs and metrics after publication.

### 6 August 2026, 08:02 BST

**Platforms checked:** Meta Business Suite BookQuotes Planner, Scheduled and Published content,
Inbox and Facebook comments; TikTok Studio Content, Analytics and Settings; official TikTok Creative
Center and TikTok Next 2026 sources.

**Publishing and measurement**

- Facebook's 5 August commonplace carousel is Published with visible reach 0 and views 0. The
  missing 6 August slot was scheduled once as the Public text prompt `A reading habit you abandoned?`
  for 13:00 Europe/London. The 7 August product Reel at 18:30 and 9 August book-club carousel at
  10:00 remain Scheduled and Public. No boost, story share or cross-post was enabled.
- Facebook comments and Inbox show no comments or messages. No replies were made.
- TikTok lists five Public posts once. The 5 August `The Three-Body Problem` post
  (`7670655931193068823`) is approximately 10 hours old and remains at 0 visible views, likes and
  comments. TikTok Analytics remains at 0 for the last seven days, with deeper measures unavailable.
- TikTok Settings confirms the account is public. Account Check, search-query data, retention,
  completion, saves, profile visits, follows, link taps and attributable analytics remain Not
  available. No further TikTok publication was attempted.

**External signals and learning**

- TikTok's official 2026 trend report emphasises unfiltered process and shared experience, search-led
  curiosity journeys, comments as a creative surface and honest reviews that explain why something is
  worth attention. These are useful packaging priors for reader-fit checks, behind-the-scenes capture
  demonstrations and specific book questions, not evidence of BookQuotes performance.
- No hypothesis confidence changed. TikTok's zero distribution remains a measurement or account-state
  blocker, not a creative verdict. Instagram remains unconnected to the BookQuotes Meta portfolio.

**Next actions**

- Recheck TikTok at the actual 24-hour point for `7670655931193068823`; do not compensate for early
  zeroes by creating a second post.
- Keep the Facebook queue under native reconciliation and continue the evidence-led TikTok research
  queue without routine publication until Account Check and attributable analytics are available.

### 5 August 2026, 22:02 BST

**Platforms checked:** TikTok Studio Content after an explicit one-off user request to publish.

**Publishing and measurement**

- The prepared SF-06 `The Three-Body Problem` reader-fit Reel was uploaded once under
  `@bookquotes.app` with content ID `7670655931193068823`.
- Content Check Lite reported no issues. The post entered review as Private, was changed once to
  Public, and TikTok confirmed the privacy update. The Content table lists it once as Public at
  22:02.
- Initial visible metrics are 0 views, 0 likes and 0 comments. Watch time, completion, saves,
  shares, profile visits, follows, link taps and attributable analytics are Not available.

**Learning and decision**

- No experiment confidence changed. The initial zeroes are an immediate post-publication checkpoint,
  not a creative verdict.
- This was an explicit one-off manual publication. Routine two-per-day TikTok scheduling remains
  paused until Account Check and attributable analytics are available.

### 5 August 2026, 08:00 BST

**Platforms checked:** BookQuotes Facebook Content Library, Scheduled tab, Inbox and Facebook
comments; TikTok Studio Content and dashboard.

**Publishing and measurement**

- Facebook is confirmed under the `BookQuotes` identity. The 4 August hand-copied-lines text post
  is Published at visible reach 0 and views 0. The 3 August annotation-debate Reel remains at reach
  1 and views 1, with visible likes, comments, shares, saves and follows at 0; some secondary cells
  were still loading.
- Facebook has three confirmed future Public items: commonplace carousel on 5 August at 18:30,
  `Find the line` product Reel on 7 August at 18:30, and book-club carousel on 9 August at 10:00.
  The queue has gaps on 6 and 8 August and does not yet represent a full rolling daily queue.
- Facebook Inbox shows no messages and Facebook comments shows no comments. No replies were made.
- TikTok still lists four Public posts once. All visible post counts remain 0 views, 0 likes and 0
  comments; the dashboard remains 0 followers, 0 likes and 0 following. Deeper retention and
  attributable analytics are Not available.

**Learning and decision**

- No confidence changed. Facebook has too little downstream signal to distinguish format or timing;
  TikTok's literal zero distribution remains an account-health or measurement blocker rather than a
  creative verdict.
- The current TikTok Inspiration surface is dominated by unrelated news, entertainment and sports.
  No trend was adopted. Continue the reader-first queue only after native Account Check and
  attributable analytics are evidenced.
- No external publishing action was taken on TikTok. Keep the Facebook queue under review and fill
  the 6 and 8 August gaps only with a fully preflighted, rights-cleared item.

### 4 August 2026, 08:00 BST

**Platforms checked:** TikTok Studio Content and dashboard; Meta Business Suite; current TikTok
BookTok search and official Creative Centre.

**Publishing and measurement**

- TikTok Studio Content still lists four BookQuotes posts once, all Public. The newest is *The Player
  of Games*, published 31 July at 11:07. No new BookQuotes post has appeared since then.
- The four visible Content-table rows remain at 0 views, 0 likes and 0 comments. The dashboard reports
  0 likes, 0 followers and 0 following; its seven-day key metrics show 0 video views, 0 profile views,
  0 likes, 0 comments and 0 shares. Latest comments says `No comments yet`.
- Watch time, completion, saves, shares beyond the visible counters, profile visits, follows, link taps,
  Account Check and attributable account analytics: Not available from the accessible web surfaces.
- Meta Business Suite remains active as `ShiftPro, shiftpro.app`, with Facebook and Instagram followers
  displayed as 0. BookQuotes Facebook and Instagram queue, posts, metrics, comments and messages remain
  Not verified.
- No post was uploaded, scheduled, edited, deleted or replied to in this run.

**Learning and decision**

- No hypothesis confidence changed. The zero-count TikTok account is still a distribution or measurement
  blocker, not a creative verdict.
- Current BookTok search examples reinforce specific reader situations, direct questions, recognisable
  recurring series, comfort or humour framing, and creator-owned voice. These are transferable structures,
  not evidence that any one trend or audio should be copied.
- Do not bulk-publish the prepared sci-fi or recommendation queue. Account Check and attributable
  analytics must be evidenced first.
- Facebook automation remains paused until Meta visibly switches to BookQuotes and Planner and Content
  Library reconcile under that identity.

**Next actions**

- Complete TikTok Account Check and Creator Search Insights in the mobile app before the next upload.
- Resolve the Meta identity selector, then recheck the BookQuotes Content Library and Planner.
- Continue research and production planning only; no new social publishing was authorised by the evidence.

### 4 August 2026, Meta identity resolution

**Platforms checked:** Meta Business Suite BookQuotes Content Library and Scheduled tab.

**Identity and publishing**

- Following the user's explicit authorisation, Meta Business Suite was switched from `ShiftPro,
  shiftpro.app` to the `BookQuotes` Facebook Page.
- The BookQuotes Published library is now visible. The latest item is the annotation-debate Reel,
  published 3 August at 19:00, with visible reach 1, view 1 and viewer 1; visible likes, comments,
  shares, saves and follows are 0.
- The Scheduled tab now shows four Public BookQuotes items: 4 August 12:30 text prompt, 5 August
  18:30 commonplace-book photo, 7 August 18:30 product-proof Reel, and 9 August 10:00 book-club
  photo. No duplicate was created during the identity switch.
- BookQuotes Instagram is still not connected to the Meta portfolio. The current queue is Facebook-only.

**Decision**

- The Facebook identity gate is now resolved and the existing queue can be monitored under BookQuotes.
- Keep Instagram publishing paused until a BookQuotes Instagram asset is connected.
- No post was created, edited, rescheduled or published during this verification.

### 3 August 2026, 08:01 BST

**Platforms checked:** TikTok Studio Content and dashboard; Meta Business Suite.

**Publishing and measurement**

- TikTok Studio Content lists four BookQuotes posts once, all Public: the marked-page product proof
  (`7667570006032387350`, 28 Jul), the *Team of Rivals* reading note (`7667846219120626966`, 29 Jul),
  the presidential-biographies Reel (`7667829238065646870`, 29 Jul) and the *Player of Games* reading
  route (`7668631665064938774`, 31 Jul).
- The Content table displays 0 views, 0 likes and 0 comments for all four posts. The account dashboard
  displays 0 followers, 0 likes and 0 following. Watch time, completion, saves, shares, profile visits,
  follows, link taps and attributable account analytics: Not available.
- The dashboard's Recent posts card displays only the two newest items; the full Content table resolves
  all four. The earlier impression that only two posts existed was a dashboard-scope issue, not evidence
  that the other posts had been deleted.
- TikTok shows no comments yet. No replies were made.
- Meta Business Suite now loads, but the active identity is visibly `ShiftPro, shiftpro.app` with Facebook
  and Instagram follower counts of 0. BookQuotes Facebook and Instagram identity, queue, posts, metrics,
  comments and messages remain Not verified.
- No post was uploaded, scheduled, edited, deleted or replied to in this run.

**Learning and decision**

- No hypothesis confidence changed. Four literal zero-count public posts still indicate an account
  distribution or measurement blocker; they are not evidence that the topics or Reels have failed.
- Keep the TikTok Distribution Reset gate active. Do not schedule the prepared queue until Account Check
  and attributable analytics are available.
- Keep Facebook automation paused until Meta visibly switches to BookQuotes and the Planner and Content
  Library agree on the same Page identity.
- TikTok's official Creative Centre remains the correct research surface for UK trends, Top Ads and keyword
  signals, but no unrelated trend was promoted into the BookQuotes queue. See the [Creative Centre guidance](https://ads.tiktok.com/help/article/creative-center?lang=en-GB).

**Next actions**

- Resolve the Meta identity selector and recheck BookQuotes Content Library before any Facebook queue action.
- Obtain TikTok Account Check and an attributable analytics view in Studio or the mobile app.
- Continue research and production planning only; no further TikTok publishing until the gate is closed.

### 2 August 2026, 20:39 BST

**Platforms checked:** TikTok Studio; Meta Business Suite.

**Publishing and measurement**

- TikTok still shows 0 followers, 0 likes and 0 following. The latest public *The Player of Games*
  Reel remains listed once with 0 views, 0 likes and 0 comments. Watch time, completion, saves,
  shares, profile visits, follows, link taps and attributable account analytics: Not available.
- TikTok's currently visible Inspiration surface remains dominated by unrelated news and
  entertainment topics; no UK BookTok signal was adopted from it.
- Meta Business Suite returned `Sorry, something went wrong` after an `Internet connection was
  restored` alert. Facebook and Instagram identity, queue, posts, metrics, comments and messages:
  Not verified.
- No post was uploaded, scheduled, edited, deleted or replied to in this run.

**Learning and decision**

- No hypothesis confidence changed. Literal zero TikTok distribution remains an account-health or
  measurement blocker until Account Check and an attributable analytics entry are evidenced.
- Keep the TikTok Distribution Reset gate active. Do not bulk-publish the prepared sci-fi queue
  while account status and analytics remain unresolved.
- Facebook automation is paused for this run because the active Meta identity and scheduler cannot
  be verified. Retry only after the BookQuotes identity and Content Library are visible together.

### 1 August 2026, 08:01 BST

**Platforms checked:** TikTok Studio; Meta Content Library.

**Publishing and account state**

- TikTok lists the *The Player of Games* Culture reading-route Reel (`7668631665064938774`)
  once as the latest public post, dated 31 July at 11:07. The earlier private-under-review state
  has cleared from the visible recent-post surface.
- TikTok visible account metrics remain 0 views, 0 likes, 0 comments. Watch time, completion,
  saves, shares, profile visits, follows, link taps and attributable account analytics: Not
  available.
- TikTok Inspiration exposed broad current topics, but the visible set was dominated by unrelated
  news and entertainment. No generic trend was adopted as a BookQuotes editorial signal.
- Meta Content Library was showing the ShiftPro identity and ShiftPro posts. BookQuotes Facebook
  publication, queue, metrics, comments and messages: Not verified in this run.

**Community and learning**

- No BookQuotes comments or messages were visible on the checked TikTok surface. No replies were
  made.
- No hypothesis confidence changed. The zero TikTok counts remain an account-distribution or
  measurement issue until an attributable analytics entry and comparable reach exist.

**Next actions**

- Recheck TikTok at the 24-hour and 72-hour checkpoints, recording the first non-zero or still-zero
  evidence without inferring a creative failure prematurely.
- Restore and visibly confirm the BookQuotes Facebook Page identity before reconciling its queue or
  reporting any Meta performance.

### 1 August 2026, 09:50 BST

**Platforms checked:** TikTok Studio; Facebook Content Library; Meta Business Suite; public
Instagram route.

**Account progress**

- TikTok remains at 0 followers, 0 following and 0 likes. The latest public *The Player of Games*
  Reel is listed once; visible account metrics remain 0 views, 0 likes and 0 comments. No comments
  are visible and no reply was made.
- Facebook remains on the ShiftPro identity. The visible content and notifications are ShiftPro
  activity, so they are excluded from BookQuotes reporting. The Meta Business Suite inbox surface
  also returned `Sorry, something went wrong`.
- Instagram's public `bookquotes.app` route reached Meta's UK ads-choice screen before the profile
  could be inspected. No consent option was selected, so Instagram progress remains unverified.

**Learning and next actions**

- There is no new BookQuotes performance signal yet. The immediate blockers are account identity and
  access verification, not evidence that the TikTok creative has failed.
- Restore BookQuotes in Meta before interpreting Facebook data or relying on its queue. Complete the
  Instagram ads choice in the browser if you want the profile and connection status checked; then
  verify Instagram natively rather than inferring it from the public route.

### 29 July 2026, 10:20 BST

**Platforms checked:** TikTok Studio Content; Meta Content Library.

**Publishing**

- TikTok lists the marked-page product proof (`7667570006032387350`, 28 Jul 19:30) and *Team of
  Rivals* (`7667846219120626966`, 29 Jul 08:19) once and as Public. Five presidential biographies
  (`7667829238065646870`) remains scheduled for 19:30 with a Public audience setting.
- The available Meta Content Library was visibly in the ShiftPro identity and contained ShiftPro
  posts. No BookQuotes Facebook publication or queue conclusion can be drawn from that surface.

**Performance and community**

- TikTok Studio Content displays 0 views, 0 likes and 0 comments for the two published Reels.
  Watch time, completion, saves, shares, profile visits, follows, link taps and App Store signals:
  Not available.
- No BookQuotes Facebook metrics, comments or messages were available because the active Meta
  identity did not match the BookQuotes Page. No replies were made.

**Learning update**

- No hypothesis confidence changed. The TikTok posts are too new and the available surface does
  not supply quality or retention metrics.
- Correct Meta Page identity is now a prerequisite for Facebook measurement and automatic queue
  reconciliation. Do not interpret ShiftPro data as BookQuotes performance.

**Next actions**

- Recheck TikTok at the next 24-hour checkpoints, ideally from the analytics surface needed for
  the native-validation gate.
- Switch Meta Business Suite to the BookQuotes Page before the next Facebook publishing action;
  then reconcile Planner and Scheduled Library against the same Page identity.

### 29 July 2026, 10:35 BST

**Platforms checked:** BookQuotes Facebook Content Library.

**Publishing**

- Meta identity was switched from ShiftPro to BookQuotes and the confirmation banner states that
  the account is acting as BookQuotes.
- The 12:30 reader-research prompt, `What happens to your annotations when you finish a book?`,
  is confirmed Published on the BookQuotes Page.
- The BookQuotes Scheduled tab reports `No scheduled posts`. The previously recorded future
  Planner cards are therefore not a reliable queue.

**Performance and community**

- Today's prompt displayed 0 across the immediately visible metrics. No comments or messages
  were visible; no replies were made.

**Next actions**

- Rebuild the seven-day BookQuotes Facebook queue from the approved, rights-cleared content pack,
  starting with the 30 July `One book, one line` Reel after full native preflight.

### 30 July 2026, 08:20 BST

**Platforms checked:** BookQuotes Facebook Content Library and native Reel composer; TikTok
Studio Content.

**Publishing**

- Facebook: `One book, one line` was uploaded to the BookQuotes Page, passed Meta's copyright
  check, then scheduled for 18:30 today. The composer confirmed `Your post is scheduled`.
  Visibility was Public, Boost and AI label were off, and group and Story sharing were not used.
- Facebook: reloading the Scheduled Library immediately afterwards still returned `No scheduled
  posts`. No duplicate retry was made because the scheduler confirmation and library are in
  conflict.
- TikTok: the 28 July marked-page Reel, 29 July *Team of Rivals* Reel and 29 July presidential
  biographies Reel all remain listed once and Public. No further TikTok publishing was attempted
  because the automation-validation analytics entry remains unavailable.

**Performance and community**

- TikTok Content table shows 0 views, 0 likes and 0 comments for each existing post. Watch time,
  completion, saves, shares, profile activity, follows and link taps: Not available.
- Facebook's previously published 29 July annotation prompt was not remeasured in this run. No
  comments or messages were actioned.

**Learning update**

- No performance hypothesis changed. Three TikTok zero-count displays are an account-health and
  measurement concern, not evidence that any particular topic or format failed.
- The recurring Meta scheduling discrepancy is now the immediate operational blocker. It prevents
  confirmation of a rolling queue and needs a direct Planner/Library reconciliation before more
  Facebook uploads are created.

**External research**

- TikTok Creative Center guidance confirmed that UK trend research should use the Trends surface
  with time-frame, industry and hashtag analytics. No current trend was adopted from search
  snippets alone.
- TikTok's July BookTok Late coverage continues to support reader community and shared discovery
  as a durable context, rather than a reason to chase generic trends.

**Next actions**

- Verify whether the 18:30 Facebook Reel publishes exactly once; do not create a replacement
  while its status is uncertain.
- Resolve Meta's scheduler-versus-library discrepancy, then rebuild the seven-day Facebook queue.
- Keep TikTok publishing gated; seek the attributable analytics entry before scheduling again.

### 29 July 2026, 08:25 BST

**Platforms checked:** Facebook Planner and Content Library; TikTok Studio Content.

**Publishing**

- TikTok's 28 July controlled product Reel is Public and displayed once under content ID
  `7667570006032387350`; it is therefore no longer merely scheduled.
- The 29 July 08:19 *Team of Rivals* recommendation Reel is Public under content ID
  `7667846219120626966` after TikTok's immediate content-review state cleared.
- The five-presidential-biographies Reel remains scheduled for 19:30 under content ID
  `7667829238065646870`.
- Facebook Planner shows substantive entries, including today's 12:30 annotation question, but
  the Content Library Scheduled tab reports no scheduled posts. Opening the Planner entry exposed
  an editable post; Meta then reported an offline state before the final scheduler screen. The
  draft was closed unchanged to avoid duplicate publication.

**Performance and community**

- TikTok Studio displayed 0 views, likes and comments for all three entries at this early check.
  Watch time, completion, saves, shares, profile visits, follows, link taps and App Store signals:
  Not available.
- No comments or messages were visible in the checked surfaces. No replies were made.

**Learning update**

- No hypothesis confidence changed. Initial zeroes are too early and no deeper analytics were
  exposed.
- TikTok's native publish-once and public-visibility checks now have evidence, but Business or
  Advanced Access and an attributable analytics view remain unverified. Routine automatic TikTok
  publishing stays gated.
- Facebook's Planner/Library disagreement is an active technical risk. Do not assume Planner
  cards are scheduled until the Scheduled library confirms them.

**Next actions**

- Recheck TikTok at the 24-hour checkpoint for publication, analytics and audience response.
- Recheck Facebook connectivity before 12:30; only schedule a replacement after the Content
  Library and final scheduler agree on the saved item.

### 28 July 2026, 09:00 BST

**Platforms checked:** Facebook; Instagram connection status.

**Publishing**

- The 27 July marked-page product Reel published successfully at 18:30.
- The 28 July annotation reader-roll-call carousel is scheduled for 19:00 with public visibility.
- No publishing failure was found.
- Instagram is not connected to the BookQuotes Meta portfolio.

**Performance**

- Launch Reel: 0 reach, 0 views, 0 interactions, 0 comments, 0 shares, 0 saves, 0 follows and
  0 seconds watch time at the time of the check.
- Non-follower reach, completion, profile visits, link clicks and App Store signals: Not available.

**Community**

- No Facebook comments or messages.
- No routine replies made.
- No replies require approval.

**Learning update**

- No hypothesis confidence changed. The launch Reel has produced no signal yet, and one product
  Reel is not a useful basis for format or timing conclusions.
- The first useful comparison begins after tonight's editorial carousel has had 24 hours to accrue
  saves, comments and profile activity.

**Proposed actions requiring approval**

- Keep tonight's scheduled carousel unchanged.
- After 24 hours, compare its downstream engagement with the launch Reel while treating the
  different format and topic as confounding variables, not proof of causation.

### 28 July 2026, live publishing audit

**Facebook**

- The latest published item is the 22-second `Keep the words. Find them again.` Reel, published
  27 July at 18:31.
- At this audit it showed 1 view, 0 engagement and insufficient retention data.
- The Content Library also showed a 24 July item with 0 views.
- The Planner displayed content at 19:00 on 28 July, 12:30 on 29 July, 18:30 on 30 July and 10:00
  on 1 August.
- The Content Library's Scheduled tab simultaneously reported no scheduled posts.
- Opening the 28 July Planner item confirmed that it contains the annotation reader-roll-call
  caption and attached media, so the Planner entries are substantive rather than empty reminders.

**Process change**

- The user authorised automatic routine publishing.
- Facebook now follows `AutomatedPublishingRunbook.md`.
- Automatic publishing remains disabled for TikTok and Instagram until their native flows are
  verified.
- The Planner/Content Library disagreement must be checked before relying on the queue.
