# BookQuotes Automated Social Publishing Runbook

Updated: 2 December 2026, 09:00 Europe/London

## Current Operational Note — 2 December 2026, 09:00 Europe/London

Read-only Meta identity confirms the active BookQuotes Page (`1246405755221229`) and the Page
posts feed confirms the latest returned post, `122122305279415831`, as Published once at 12:30
Europe/London on 11 November. Its [public permalink](https://www.facebook.com/photo.php?fbid=122122305279415831&set=a.122097943803415831&type=3)
is available. Post insights and Meta Planner/Content Library are not exposed in this run; metrics
are Not available, not zero. A read-only GET to `scheduled_posts` returned zero rows, so the live
Facebook queue is empty and below three days.

An evergreen fallback was selected from approved bank item `bq14-06`, “A useful recommendation
includes one honest reservation.” Its original BookQuotes card was visually inspected at
1080×1920: text is legible at phone size and no third-party artwork, extract or watermark is
visible. The recent returned feed contains no exact topic/hook match in the 30-day window. It is a
draft candidate only, intended for 18:45 Europe/London, not a scheduled item: Planner/Content
Library and the native Public, AI-label, location, tag, boost and cross-post controls could not be
reconciled.

The current external runtime policy has `writes_enabled=false`, blocks `social_publish`, and gives
Facebook routine publishing a zero write budget. No schedule, replacement publish, retry, reply,
reconnect or credential change was attempted. A read-only Page comments request failed with Meta
OAuth error 10 because `pages_read_user_content` or Page Public Content Access is missing; current
comments/messages are unknown, not absent.

TikTok `@bookquotes.app` is active with analytics access, but `analytics_last_synced_at` is null and
the latest returned post remains dated 12 September. The controlled ID `7667570006032387350` is
absent from returned analytics. A separate failed-post row surfaced for 12 September
(`6aa4f018662ee2d345bceb39`); its failure reason is not exposed and no retry occurred under the
active TikTok/policy holds. The token is reported to expire at `2026-12-02T17:44:08.353Z`; local
`account_connection` policy blocks reconnection. The preparation queue remains below three viable
items: `cr-03`/`cr-04` need illustrated cuts, `cr-05`–`cr-07` are already published, and TK-012 is
unrendered/unscored with phone-size and native 30-day duplicate checks pending.

Official [UK Creative Center Trends](https://ads.tiktok.com/creative/creativeCenter/trends?deviceType=pc&locale=en&region=GB)
opens to a login shell; official [Trends help](https://ads.tiktok.com/resources/help/article/how-to-use-trends?lang=en-GB)
says detailed trends, related videos and regional/audience insights require login. A bounded
qualitative sample of 18 public post summaries across three account sizes was reviewed via
independent public-profile aggregators, but it is selection-biased metadata/caption evidence, not
native analytics or full-video evaluation. See `TikTokResearchLog.md`; no performance verdict or
confidence change follows from it.

## Current Operational Note — 1 December 2026, 08:59 Europe/London

Read-only Meta identity verifies the BookQuotes Page (`1246405755221229`). The published `/posts`
feed has no returned rows for 24 November–1 December; the newest returned row remains
`122122305279415831` from 11 November at 12:30 Europe/London. A read-only GET to
`scheduled_posts` returned an empty list: the Facebook queue is zero and below the three-day
warning. Planner/Content Library and current post insights remain unavailable. The local policy
still sets `writes_enabled=false`, blocks `social_publish`, requires explicit approval and assigns
Facebook routine publishing a zero write budget. No replacement, retry, schedule, publish, reply,
reconnect or credential change was attempted.

A read-only request for recent Page comments failed with Meta OAuth error 10: the token lacks
`pages_read_user_content` or Page Public Content Access. Therefore comments/messages are
unavailable, not confirmed absent, and no reply was sent.

TikTok `@bookquotes.app` is active and analytics access is reported, but `analytics_last_synced_at`
is null and the latest returned post is 12 September. Controlled ID `7667570006032387350` is not
present in the returned analytics, so once-only publication plus attributable analytics remains
unconfirmed. The token expiry is reported as `2026-12-01T17:26:55.959Z`; the local
`account_connection` hold prevents reconnection. No TikTok mutation or reply was attempted.
Preparation remains below three viable items: `cr-03`/`cr-04` need illustrated cuts and TK-012 is
unrendered/unscored with phone-size and native 30-day duplicate checks pending.

The [UK Creative Center Trends page](https://ads.tiktok.com/creative/creativeCenter/trends?deviceType=pc&locale=en&region=GB)
shows login/navigation, and indexed tags surfaced unrelated gaming/entertainment topics. TikTok's
[official Trends help](https://ads.tiktok.com/resources/help/article/how-to-use-trends?lang=en-GB)
requires login for trendlines, related videos and regional/audience insights. The
[30 November BookTok prompt](https://newsroom.tiktok.com/tiktok-launches-new-booktok-prompt-ahead-of-national-year-of-reading-finale?lang=en-GB)
is recorded as a seasonal editorial cue only, not performance evidence. No representative
15–20-post creator sample or current audience language was accessible. No style, ledger,
confidence or result-label change is warranted.

## Current Operational Note — 30 November 2026, 09:07 Europe/London

Read-only Meta identity verification succeeded for the BookQuotes Page (`1246405755221229`). The
Page posts feed's newest returned published item is `122122305279415831`, dated 11 November at
12:30 Europe/London; the returned feed has no rows for 23–29 November. This CLI reads the Page's
published `/posts` edge, not `scheduled_posts`, insights, Planner or Content Library. A separate
read-only Graph GET to `scheduled_posts` returned an empty list, confirming a zero Facebook queue
and the under-three-days warning. Planner/Content Library UI and current post metrics remain
unavailable. The Inbox is not available through the read-only adapter. No retry, replacement,
schedule, publish or reply was made.

The current local policy still sets `writes_enabled=false`, blocks `social_publish`, requires
explicit approval and assigns Facebook routine publishing a zero write budget. API credentials and
granted Graph permissions do not override that policy. No platform write, reconnect or credential
change was attempted.

TikTok's read-only account/API response is active for `@bookquotes.app` with analytics access, but
the analytics sync timestamp is null and the newest returned post is dated 12 September. Controlled
ID `7667570006032387350` is absent from the returned post analytics; once-only publication plus
attributable analytics remains unconfirmed. The account token reports expiry at 16:04:52 UTC today;
reconnection is not authorized by the local `account_connection` hold. The preparation queue remains
below three viable items: `cr-03`/`cr-04` need illustrated cuts and TK-012 is unrendered/unscored,
with phone-size and native 30-day duplicate checks pending. No TikTok mutation or reply was made.

The UK Creative Center direct page exposes login/navigation. A search-indexed official snapshot
surfaces gaming and entertainment tags, not reading signals; detailed trend lines, related videos
and audience/regional insights require login. No representative 15–20 creator sample, comments,
messages or audience search language was accessible. No style, evidence-ledger or confidence
change is warranted.

## Current Operational Note — 28 November 2026, 09:02 Europe/London

Read-only Meta identity/Facebook posts and TikTok posts CLI requests fail on DNS. The current
browser inventory has no Meta Business Suite, TikTok Studio or TikTok OAuth tab; no native
platform connector is available. Facebook Planner/Library, post status, metrics and Inbox, plus
TikTok inventory, analytics and community state, are unknown, not zero.

The local policy still has `writes_enabled=false`, blocks `social_publish`, requires explicit
approval and assigns Facebook routine publishing a zero write budget. No platform content, retry,
schedule, reply, reconnect or credential change was made. The last confirmed Facebook queue was
zero on 17 November; the current queue is unverified and the under-three-days warning remains
active. The last verified live item remains `122122305279415831` from 11 November at 12:30; no
current metrics can be inferred.

TikTok controlled ID `7667570006032387350` still has no confirmed once-only publication plus
attributable analytics on the last available native evidence. Keep all TikTok mutation holds. The
preparation queue remains below three viable items: `cr-03`/`cr-04` need usable illustrated cuts,
and TK-012 remains unrendered/unscored with phone-size and native 30-day duplicate checks pending.
The current UK Creative Center search snapshot is led by gaming/news-entertainment tags; detailed
Trends remain login-gated. No representative 15-20-post creator sample or BookQuotes audience
language was accessible. The 20 November official discovery report is broad youth-search context,
not current BookTok format or account evidence. No style, evidence-ledger or confidence change is
warranted.

## Current Operational Note — 27 November 2026, 09:03 Europe/London

Read-only Meta identity/Facebook posts and TikTok posts CLI requests fail on DNS. No native
Meta Business Suite or TikTok Studio connector is available. The only TikTok-related browser tab
is a Zernio OAuth login route requesting publishing, comment and message scopes; it was not
advanced and no credentials or permissions were entered. Facebook Planner/Library, post status,
metrics, Inbox, TikTok inventory, analytics and community state are unknown, not zero.

The local policy remains `writes_enabled=false`, blocks `social_publish`, requires explicit
approval and assigns Facebook routine publishing a zero write budget. No replacement, schedule,
retry, publish, reconnect, credential change or reply was attempted. The last confirmed Facebook
queue was zero on 17 November, so the under-three-days warning remains unresolved; this is not a
verified publishing failure. The last verified live post remains `122122305279415831` from 11
November at 12:30 Europe/London; no current metrics can be inferred.

TikTok controlled ID `7667570006032387350` still lacks confirmed once-only publication plus
attributable analytics on the last available native evidence. Keep every TikTok mutation hold.
The preparation queue remains below three viable items: `cr-03`/`cr-04` need usable illustrated
cuts, and TK-012 remains unrendered/unscored with phone-size and native 30-day duplicate checks
pending. Do not count blocked work as ready.

The official UK Creative Center search result shows gaming/news-entertainment hashtags rather than
a relevant reading signal; its direct Trends page exposes navigation/login. Official trend guidance
requires login for trendlines, related videos, audience insights and regional popularity. No
representative 15-20-post creator sample was accessible. TikTok Next 2026's search/community
observations are broad forecast context, not current BookTok performance evidence. No style,
evidence-ledger or confidence change is warranted. Current comments/messages remain unverified;
no reply was sent.

## Current Operational Note — 26 November 2026, 22:06 Europe/London

Delayed seven-day review for 16-22 November: read-only Meta CLI identity and Facebook post reads
fail on DNS, as does the TikTok posts read. No native platform UI connector is available in this
run. Current Facebook Planner/Library, published items, metrics and Inbox are unknown. The last
confirmed queue was zero on 17 November, and current coverage is not verified; keep the under-three-
days warning active. The local policy remains `writes_enabled=false`, blocks `social_publish` and
sets the routine Facebook write budget to zero. Do not schedule a replacement, retry or publish.

The last verified Facebook item remains the 11 November 12:30 post recorded below; no new live time
or metrics can be inferred. TikTok controlled ID `7667570006032387350` remains unresolved from the
last native evidence; this run has no post inventory or attributable analytics. Do not upload,
schedule, edit, delete or publish a TikTok post. The last documented TikTok preparation queue is
below three viable items; do not promote unrendered/unscored work. Official Creative Center shows a
login surface; limited third-party post summaries do not justify a style or cadence change.

## Current Operational Note — 17 November 2026, 10:10 Europe/London

Meta Business Suite is signed in as the active `BookQuotes` Page (`1246405755221229`). Planner
for 15-21 November is empty, and Content Library Scheduled says “No scheduled posts”. The
Published view filtered to 18 October-17 November shows seven rows dated 5-11 November; the latest
photo post `122122305279415831` is Published once at 12:30 on 11 November, with a working [public
permalink](https://www.facebook.com/122107379391415831/posts/122122305279415831). Available values
are 1 view, 1 viewer, zero follows/interactions/likes/comments/shares/saves/three-second views;
reach, link clicks and watch time are not available. The rolling queue is zero and below the
three-day warning. This is a queue gap, not a verified technical publishing failure.

The local publishing policy remains `writes_enabled=false`, blocks `social_publish`, requires
explicit approval and assigns routine Facebook publishing a zero write budget. Do not create,
schedule, retry or publish a replacement until that gate changes, even though the user has
authorized routine Facebook publishing. No replacement was made in this audit. Inbox Comments and
Messenger show no comments or messages.

TikTok Studio is accessible as `@bookquotes.app`, but controlled ID `7667570006032387350` is absent
from the visible 19-post inventory and its public URL says “Video currently unavailable”. The
account-level seven-day 5 views are not post-attributable. Publication-once and analytics activation
remain unconfirmed; keep all TikTok mutation holds. The preparation queue is below three viable
items (`cr-03`/`cr-04` need illustrated cuts; TK-012 is unrendered/unscored and lacks phone-size and
native duplicate checks). No style or confidence change is warranted.

## Current Operational Note — 16 November 2026, 09:05 Europe/London

Monday audit: Meta Planner opens only to a login page; no credentials or cookie choice were
entered. TikTok Studio is unavailable and the current TikTok browser tabs are OAuth/login routes,
not advanced. Read-only Meta identity/posts and TikTok posts CLI reads fail on DNS. Today's
Facebook queue, post status, metrics, preflight and Inbox are unknown. The last native queue
confirmation (11 November) was zero and below three days; no publishing failure is verified. The
external policy still has `writes_enabled=false`, blocks `social_publish`, requires explicit
approval and sets the Facebook routine write budget to zero. No replacement, retry, schedule,
publish, reconnect or reply was attempted.

Separate Monday reviews use only the latest available evidence: Facebook's 5-11 November native
sample had one product-led post among seven; current-week performance is unavailable. TikTok's 11
November account-level dashboard is not attributable to controlled ID `7667570006032387350`, which
still lacks a confirmed publication-plus-analytics pair. The preparation queue is below three
viable items (`cr-03`/`cr-04` illustrated cuts blocked; TK-012 unrendered/unscored). Keep all TikTok
holds. Proposed preparation mix remains 70% reader-fit, 20% reader culture/practice, 10%
reader-first product proof; the live editorial mix remains 60/20/15/5.

Official GB Creative Center search snapshot surfaced broad `#livefest2026`,
`#lewishamiltonchallenge` and `#mymoonmyman`, none relevant to reading. Direct Trends access shows
login/navigation only; TikTok video pages are robot-blocked, so no 15-20 creator sample is
available. The official TikTok Awards BookTok category is currently in a voting period; do not
create or publish a vote/competition post automatically.

## Current Operational Note — 15 November 2026, 13:22 Europe/London

Native-app discovery timed out with no apps. The available TikTok browser tab is an OAuth/login
route and was not advanced; there is no Meta Planner tab. Read-only Meta identity/posts and TikTok
posts CLI calls fail on DNS. Current Facebook queue, post status, metrics, preflight and Inbox state
are unknown. The last native audit on 11 November found queue zero and an empty Scheduled Library,
below three days, but that does not establish today's status or a publishing failure. The external
policy remains `writes_enabled=false`, blocks `social_publish`, requires explicit approval and
sets Facebook's routine write budget to zero. No replacement, retry, schedule, publish, reconnect or
reply was attempted; the August-September ContentBank is stale.

TikTok's last native evidence (11 November) still has no attributable analytics for controlled ID
`7667570006032387350`; its public URL then returned “Video currently unavailable.” Current status
is unknown. Preparation remains below three viable items: `cr-03`/`cr-04` frame decoding is blocked
and `TK-012` remains an unrendered, unscored draft with phone-size and native duplicate checks
pending. No TikTok mutation or reply was made. The official GB Creative Center search snapshot
surfaced only broad seasonal/entertainment tags; direct access exposed navigation/login, and TikTok
video pages were robot-blocked. No representative 15-20-post sample was obtained.

## Current Operational Note — 13 November 2026, 10:32 Europe/London

CUA reports the Mac locked and no native apps available; the current browser inventory has no Meta
Planner or TikTok Studio page. Read-only Meta and TikTok CLI requests fail on DNS. The last native
Facebook reconciliation (11 November) found no real Planner items after 11 November and an empty
Scheduled Library, leaving the last confirmed queue at zero and below three days. Today's status
cannot be confirmed and is not recorded as a publishing failure. The external policy still has
`writes_enabled=false`, blocks `social_publish`, requires explicit approval and sets the Facebook
routine budget to zero. No Facebook replacement, retry, schedule, publish or duplicate was made.
Current metrics, preflight controls and Inbox/Messenger contents were unavailable.

The controlled TikTok post `7667570006032387350` remains unresolved on the last native evidence
(11 November): no attributable analytics row and public URL “Video currently unavailable.” The
current Studio and API state could not be checked. No upload, schedule, edit, delete, reconnect or
reply was made. A draft reader-fit concept `TK-012` is documented from official UK chart and
publisher sources but does not count as a viable item until it passes final quality, duplicate and
asset gates. Creative Center requires login for its full GB Trends view; no representative 15-20
post sample was available.

## Current Operational Note — 12 November 2026, 09:25 Europe/London

The native Meta Planner/Library could not be freshly reconciled because the available Mac surface
reported locked; no Meta Planner tab was available. The last native audit (11 November, 15:32)
found no real Planner item after 11 November and an empty Scheduled Library, so the last confirmed
Facebook queue is zero and below the three-day warning. This does not establish today's current
status or a technical publishing failure. Read-only Graph access still fails on DNS. The external
policy has `writes_enabled=false`, blocks `social_publish`, requires explicit approval and sets the
Facebook routine write budget to zero. No replacement, retry, schedule or duplicate was attempted.
Current post metrics, preflight settings and Inbox/Messenger threads could not be checked.

TikTok Studio and its connected API could not be freshly reconciled (Mac surface reported locked;
the available TikTok-related browser tab is an OAuth/login route and was not advanced; API read
fails on DNS). The 11 November audit remains the last evidence: controlled ID
`7667570006032387350` had no attributable analytics row and its public URL returned “Video
currently unavailable”; preparation was below three viable items. No TikTok mutation or reply was
made. Creative Center UK trends remains login-gated, and no representative 15-20-post sample was
available. See today's `TikTokResearchLog.md` entry for carefully limited official newsroom
context; it is not current format evidence.

## Current Operational Note — 11 November 2026, 15:32 Europe/London

Meta Business Suite is bound to the active BookQuotes Facebook Page (`1246405755221229`). The
10 November text item `122122166019415831` is in Published once at 12:30 Europe/London; its public
permalink is https://www.facebook.com/122107379391415831/posts/122122166019415831. Today's photo
item `122122305279415831` also appears once in Published at 12:30, not boosted, with a public
permalink at https://www.facebook.com/122107379391415831/posts/122122305279415831. The Planner week
of 8-14 November agrees on the 11 November post and has no real item for 12-14 November (12 November
is only a schedule placeholder). Scheduled Library explicitly says there are no scheduled posts;
the rolling native queue is zero.

For the 11 November row the Library reports reach `--` (unavailable), views 0, viewers 0, follows
0, interactions 0, likes/reactions 0, comments 0, shares 0, saves 0, link clicks `--`, watch time
`--`, average play time `--`, and 3-second views 0. The 10 November text row also shows zero for
reported views, viewers, follows, interactions, likes, comments, shares and saves; reach, link
clicks and watch time are unavailable. The last seven daily Published rows (5-11 November) contain
one product-led post, 9 November (`122121867855415831`), so the mix is 1/7 (14.3%); the 11 November
book-pairing prompt is reader-led, not product-led. The visible rows say BookQuotes and not
boosted; the public permalink confirms visibility. Native AI-label, location, tag and cross-post
controls, plus the photo's complete phone-sized visual/cover check, were not exposed in this audit.
The native 30-day duplicate search was not completed retrospectively; do not treat this row audit
as evidence that the duplicate-preflight gate was cleared.

The external marketing policy still has `writes_enabled=false`, `social_publish` blocked, and a
zero routine Facebook write budget. Read-only Graph requests fail on DNS and cannot supplement
the native reconciliation. No post was created, scheduled, retried, edited or duplicated. This is
a queue/policy blocker, not a verified technical publishing failure. Facebook Inbox views did not
expose readable comment or Messenger threads; no reply was sent.

TikTok Studio is readable for `@bookquotes.app` (19 posts, 5 followers, 23 likes, 0 following).
The current Last 7 days account dashboard shows 5 video views (+1, 25%), 0 profile views, 0 likes,
comments `--` (not reported), 0 shares, and $0 estimated rewards. Recent post cards are from
12 September and are not the controlled item. The controlled URL for ID `7667570006032387350`
returns “Video currently unavailable”; it is not present as an attributable current Studio row.
The TikTok API read fails on DNS. Do not reconnect credentials because account/credential changes
are separately blocked. No TikTok post-level checkpoint, duplicate clearance or analytics
attribution is evidenced; keep all TikTok publishing holds active.

The official UK Creative Center landing page is readable but its Trends data requires login. UK
Studio Inspiration returns general trending material, not a representative book/reading/history/
annotation sample. No 15-20-post sample across varied account sizes could be assembled. The
preparation queue remains below three viable items: `cr-03` and `cr-04` still fail frame decoding;
no third evidence-, rights- and quality-cleared brief exists. No style, ledger, experiment or
confidence change is justified. Studio Latest Comments says “No comments yet”; no TikTok reply or
mutation was made.

## Current Operational Note — 9 November 2026, 09:38 Europe/London

Meta Business Suite remains on the BookQuotes Page (`1246405755221229`). The 8 November text
post `122121855219415831` is present once in Published at 12:30 Europe/London; its permalink and
reported metrics are unchanged from the 05:43 audit (true zeroes for views/viewers/follows and
reported interaction fields; reach, link clicks and watch time unavailable). Published covers
2-8 November, with all seven daily text items still showing zero for reported Library metrics.
App-led content is 0/7 in this published window, below the roughly 15% mix target; when policy and
native reconciliation permit, rebalance one future eligible slot with a low-risk app demonstration.

Native Planner for 8-14 November has no item on 9 November, one text item on 10 November at 12:30,
and no scheduled content for 11-14 November. Native Scheduled likewise contains only the 10 November
item, Public and not boosted. The native rolling queue is one item and shorter than three days; the
7-day queue is incomplete. The 9 and 11 November rows described by the 05:43 Graph response remain
unreconciled; the read-only Graph CLI now fails on DNS, so their present status cannot be confirmed.
External policy still has `writes_enabled=false`, `blocked_automation` includes `social_publish`,
and the Facebook routine write budget is zero. No replacement or schedule was created, and no
retry was made while status and policy remain blocked. Native AI-label/location/tag/cross-post
settings were not verified for missing Planner rows. Facebook comments and Messenger still show
none.

TikTok Studio still loads `@bookquotes.app`. Searching the post list for controlled ID
`7667570006032387350` returns “No results found”; no attributable analytics row is exposed. The
dashboard remains the 1-7 November range with 3 account-level video views, 0 profile views, 0 likes,
0 shares, comments `--` (not reported), and $0 rewards. Its search-query card displays `lincoln`
and `outloer` at 50% each; these account-level terms cannot be attributed to the controlled post.
Studio Comments says “No comments yet.” API reads for Meta and TikTok fail on DNS; the TikTok
credential's prior `reconnect_required` state and absent analytics sync remain unresolved. No
TikTok mutation or reply was made.

Current UK Studio Inspiration is led by an AO3/fanfiction outage cluster and unrelated trends; a
single cluster's visible examples are not a representative 15-20-post sample across account sizes.
Official Creative Center search surfaces broad seasonal tags, while the direct page is login-gated.
No BookQuotes style, evidence-led brief, experiment confidence or quality-gate result changed.
TikTok preparation remains below three viable items (`cr-03`/`cr-04` frame-decode blocked; no third
validated brief). Preserve the publishing and evidence holds.

## Current Operational Note — 9 November 2026, 05:43 Europe/London

The BookQuotes Facebook Page (`1246405755221229`) is confirmed active. The 8 November text post
`122121855219415831` published once at 12:30 Europe/London:
https://www.facebook.com/122107379391415831/posts/122121855219415831. Native Content Library
shows 0 views, viewers, follows, interactions, likes/reactions, comments, shares and saves. Reach
is unavailable after Meta's 31 October metric change; link clicks and watch time are unavailable.
Across the seven published posts from 2-8 November, the Library shows zero for those reported
metrics; non-follower reach and profile visits are not exposed in this post table. No App Store
signal is attributable to these text prompts.

At 05:43, Graph `scheduled_posts` returns three Page-authored Public rows for 9-11 November.
Today's `122121867855415831` (`bq14-13`) is scheduled for 12:30 and is Public in Graph, but is
absent from both Planner and native Scheduled. The 11 November photo `122122305279415831` is also
Public in Graph and absent from both native surfaces. The 10 November text item
`122122166019415831` is visible in native Scheduled and Graph, Public and not boosted. Planner's
8-14 November week shows only 10 November. Thus Graph has three dates including today, but the
reconciled native queue exposes only 10 November; future coverage is below three days and the
seven-day queue is incomplete. Do not retry or create a replacement while the native/Graph state is
uncertain; this is not a verified publishing failure. Graph does not expose native AI-label,
location, tag or cross-post controls, and missing native rows prevent verification of those states.
The external Meta policy also currently has `writes_enabled=false` and a zero Facebook routine
write budget; do not bypass it.

Meta Inbox confirms no Facebook comments and no Messenger messages. TikTok Studio is readable for
`@bookquotes.app`; the connected API token expired at `2026-11-09T04:19:28.615Z` and now reports
`reconnect_required`, although Studio itself still loads. The account inventory contains 20 rows,
but not controlled ID `7667570006032387350`; no attributable analytics row or sync timestamp exists.
Studio shows 19 posts, 0 drafts, latest 12 September; its last-seven-day account summary is 3
views, 0 profile views, 0 likes, 0 shares, comments `--` (not reported), and $0 rewards. Latest
comments says “No comments yet”; these are account totals, not target-post results. No TikTok
upload, schedule, edit, deletion or reply was made. Preparation remains below three viable items:
`cr-03` and `cr-04` fail frame decoding and no third validated brief is ready.

The official UK Creative Center search snapshot surfaces broad tags (`#saturween`, `#bonfirenight`,
`#november`), but its direct trends page is login-gated. UK Studio Inspiration surfaces mostly
unrelated topics; the closest fanfiction/reading cluster has only three related posts. A public
`#booktok` search returns “Page not available.” No representative 15-20-post sample across varied
account sizes was accessible. No style, evidence, brief or confidence change is justified.

Monday seven-day reviews: Facebook's reported Library metrics remain zero on seven text posts,
with reach/click/watch and other unexposed fields unavailable; no hypothesis confidence changes.
TikTok has only account-level 3 views with reported likes, profile views and shares at zero and
comments unreported; no controlled-post checkpoint, per-1,000-post comparison or confidence change
is valid. The provisional 70/20/10 planning mix remains core reader discovery / reader culture /
product-proof experiments, while the TikTok publishing mix remains 60/20/15/5 when its holds clear.

## Current Operational Note — 7 November 2026, 09:00 Europe/London

The BookQuotes Facebook Page (`1246405755221229`) is active. The 6 November text post
`122121633429415831` published once at `2026-11-06T13:00:00+0000`:
https://www.facebook.com/122107379391415831/posts/122121633429415831. Native Content Library
showed zero views, follows, likes/reactions, comments, shares and saves; viewers, interactions,
reach, link clicks and watch time were unavailable. Do not convert unavailable fields to zero.

Today's text-only post `122121633693415831` is scheduled for 13:00 Europe/London, Public and not
boosted, and appears in both Graph and native Content Library. The five-row Graph queue covers
7-11 November; native Scheduled shows only 7, 8 and 10, while Planner's 8-14 November week shows
only 8 and 10. Graph's 9 November `bq14-13` and 11 November `bq14-08` photo rows are absent from
native Planner/Library; Graph has no 12 or 13 November row. Confirmed native daily coverage ends
after 8 November, so the Facebook queue is below three consecutive days and below the seven-day
target. App-led share among Graph rows is 1/5 (20%); 7-8 November are consecutive text prompts.
Today's item is present and no technical failure is verified. Do not retry, replace, cancel or
duplicate anything while native and Graph state disagree. Reconcile existing rows before extending
the queue. Native AI-label/location/tag/cross-post controls were not exposed for the missing rows.

Facebook Inbox shows no comments and no Messenger messages. TikTok account `@bookquotes.app` /
`6a7e30f977555aae0187cea3` remains active with 20 connected records, 5 followers, analytics access,
and token `ok` through `2026-11-08T01:46:04.270Z`. The controlled ID `7667570006032387350` is absent
from the current connected inventory and native Studio rows; its direct public URL returned “Page
not available,” with no current attributable analytics entry or sync timestamp. Native Studio
shows 19 posts, 0 drafts, newest 12 September; last-seven-day account metrics are 4 views, 0 profile
views, 0 likes, 0 shares, comments `--` (not reported), and $0 rewards. These are not controlled-
post metrics. No TikTok upload, schedule, edit, deletion, re-upload or reply was made. Existing
publishing-integrity, duplicate, metadata and evidence holds remain active. Preparation is below
three viable items: `cr-03` and `cr-04` fail frame decoding and no third validated brief exists.

Current UK Creative Center results are broad unrelated tags (`#saturween`, `#bonfirenight`,
`#november`). Ten UK Studio Inspiration posts were surfaced, mostly outside BookQuotes' niche; no
representative 15-20-post niche sample was accessible. No style, new brief or confidence change is
justified.

The scorecard generator's null handling was repaired on 7 November: published Facebook totals now
distinguish complete totals, partial reported values and fully unavailable metrics, and missing
reach is no longer classified as insufficient distribution. The generated scorecard was re-run;
regression coverage confirms an explicitly reported zero reach remains a true zero.

## Current Operational Note — 6 November 2026, 09:00 Europe/London

Facebook Page `BookQuotes` (`1246405755221229`) is confirmed in Graph and Meta Business Suite.
Yesterday's post `122121462009415831` published once at `2026-11-05T13:00:03+0000`:
https://www.facebook.com/122107379391415831/posts/122121462009415831. Native Content Library
showed 0 views, 0 viewers, 0 follows, 0 interactions, 0 likes, 0 comments, 0 shares and 0 saves.
Reach is unavailable (Meta says it is no longer available from 31 October and Viewers is primary);
link clicks and watch time are unavailable. Do not convert unavailable metrics to zero.

At 09:00, read-only Graph `scheduled_posts` returned six Page-authored Public rows for 6-11 November.
Today's `122121633429415831` is scheduled for 13:00 Europe/London (13:00 GMT) and is also visible
in native Planner/Content Library. Native Scheduled shows four dates: 6, 7, 8 and 10 November.
Planner's 8-14 November view has blank 9 and 11 November slots; Graph's Public photo rows
`122121867855415831` (`bq14-13`, 9 November) and `122122305279415831` (`bq14-08`, 11 November)
are not present in the native surfaces. Graph has no 12 November row, so the seven-day window is
incomplete. No retry, cancellation, replacement or duplicate was attempted: the native/API state
must be reconciled first. App-led share among the six existing Graph rows is 1/6 (16.7%); the
seventh daily slot is missing. The three text prompts on 6-8 November create a format-variety
weakness. Native AI-label, boost, location, tag and
cross-post controls cannot be verified for the absent rows. No such options were supplied by the
Facebook-only scheduling request.

Meta Inbox and Facebook-comments views did not expose readable thread text; no response or sentiment
inference was made. No Facebook action was taken in this run.

TikTok connected-account access succeeds for active `@bookquotes.app` /
`6a7e30f977555aae0187cea3`: 20 API post records, 5 followers and analytics access. Token status is
`ok`, reconnect is false, expiry `2026-11-06T23:54:44.745Z`. The controlled ID
`7667570006032387350` is absent from connected inventory and native Studio search; no attributable
analytics entry or sync timestamp exists. Native Studio shows 19 posts, 0 drafts, newest post 12
September. Last-seven-day account metrics: 4 video views, 0 profile views, 0 likes, 0 shares,
comments `--` (not reported), and $0 rewards. The latest-comments panel states “No comments yet.”
These account-level figures are not evidence for the controlled ID. No TikTok mutation or reply was
made; preserve all existing publishing and integrity holds.

Preparation remains below three viable items: `cr-03` and `cr-04` MP4 frame sampling fails with
AVFoundation `Cannot Decode`, and no third validated brief is ready. The official UK Creative Center
lists broad unrelated trends (`#saturween`, `#november`, `#halloweekend`). Native Studio Inspiration
is mostly unrelated; a HistoryExtra Roman-recipe clip is adjacent but the feed exposed insufficient
creator/execution detail for a defensible pattern. No representative 15-20-post sample, style change,
brief promotion or confidence change is warranted. Do not manufacture queue items.

## Current Operational Note — 5 November 2026, 09:11 Europe/London

Facebook Page identity is confirmed as BookQuotes (`1246405755221229`) in Graph and Meta Business
Suite. Yesterday's text post `122121333921415831` published once at
`2026-11-04T13:00:08+0000`:
`https://www.facebook.com/122107379391415831/posts/122121333921415831`. Meta Content Library
showed 0 views, 0 viewers, 0 follows, 0 interactions, 0 likes, 0 comments, 0 shares and 0 saves for
that row. Reach is unavailable (Meta's notice says it is no longer available from 31 October and
Viewers is the primary metric); link-click and watch-time fields are also unavailable. Do not
convert unavailable fields to zero. The Graph post/comments reads still fail (`#12`/`#10`) and the
Insights query returns `#100`; use the native Content Library values only where explicitly shown.

At 09:11, read-only Graph `scheduled_posts` showed exactly seven Page-authored Public rows for
5-11 November (`privacy.value=EVERYONE`). Today's `122121462009415831` remains scheduled for 13:00
GMT, not yet due. A prior approved original typography card `bq14-08` was scheduled once for
11 November at 12:30 GMT as `122122305279415831`; Graph read-back shows `is_published=false`, a
photo attachment and Public visibility. The identity and caption match the approved bank item; its
source is the approved original 1080x1920 BookQuotes typography asset and Graph delivered a 720x1280
attachment. Visual review found no watermark, third-party extract or product claim, and no matching
topic/hook in the previous 30 days. However,
Meta Planner's 8-14 November view shows a blank 11 November slot and Content Library Scheduled
lists only five text rows (5-8 and 10 November); searching the new ID returns no row. The 9 November
photo `122121867855415831` is also absent from both native views. Thus Graph's seven-row queue is
not reconciled with Planner/Content Library. Do not retry, cancel or create a duplicate while status
is uncertain. The upcoming window contains one app-led post in seven (14.3%); the new 11 November
card is non-product-led. Four consecutive text prompts (5-8 November) still make the queue's format
mix weak. The previously configured edit path remains disabled; escalate the native discrepancy for
manual reconciliation. Graph does not expose the native AI-label control, and the missing Planner
entry prevents verification of native boost/location/tag/cross-post settings; do not claim those
controls passed. No such options were supplied by the Facebook-only scheduling request.

Meta Inbox opened for the active BookQuotes Page, but the Inbox and Facebook-comments views exposed
no readable thread text. Graph comments access is also unavailable; no response or sentiment
inference was made. TikTok account `@bookquotes.app` / `6a7e30f977555aae0187cea3` returns 20 records,
5 followers and analytics access; token status is `ok`, reconnect flags false, expiry
`2026-11-05T22:10:02.264Z`. Controlled ID `7667570006032387350` remains absent and has no attributable
analytics entry. The latest connected public row remains the 12 September `Gladwell` item (3 views,
reach 3, 1 save, 0 shares/comments), outside the review window. Native Account Check and TikTok
comment/message text remain unavailable; failed Creator Inbox request `6aa4f018662ee2d345bceb39`
is unresolved. No TikTok mutation or reply was made.

TikTok preparation remains below three viable items: `cr-03` and `cr-04` frame sampling still fails
with AVFoundation `Cannot Decode`, and no third validated brief is ready. The official GB Creative
Center exposed only its login/dynamic shell. Four linked creator-profile attempts across roughly
2.3k-19.3k followers yielded no readable posts; a representative 15-20-post sample could not be
completed. Current platform reporting provides broad discovery context only, not creator-execution
evidence. No style, evidence-led content brief or confidence change is justified.

### Previous operational note — 4 November 2026, 09:05 Europe/London

The 3 November Facebook post `122121333891415831` published once at Graph
`created_time=2026-11-03T13:00:31+0000`, at
`https://www.facebook.com/122107379391415831/posts/122121333891415831`. It repeated the
7 October reading-note topic identified in the previous audit. The local edit policy remains
`writes_enabled=false`; no safe correction or cancellation was possible before publication. Today's
4 November post `122121333921415831` remains scheduled for 13:00 GMT. The read-only
`scheduled_posts` edge now confirms seven Page-authored daily rows for 4-10 November, all with
`privacy.value=EVERYONE` (Public). A new original text-only prompt, `122122166019415831`, was
scheduled once for 10 November at 12:30 Europe/London and read back as Public. The 9 November
approved `bq14-13` photo card remains the only app-led/visual item in the seven-day window (14.3%);
the 4-8 November sequence is five consecutive text prompts and still fails the format-variety guard.
The write lock prevents rearranging existing scheduled rows. The new text post has no media or link;
no boost, tag, location or cross-post field was supplied. The schedule API does not expose native
AI-label controls. Facebook metrics remain null: post/comments reads return HTTP 400 (`#12`) and
insights return `#100` invalid metric. The scorecard generator validated the evidence file but
rendered all-null aggregate metrics as zero and labeled unavailable post rows as insufficient
distribution; the generated view was corrected to Not available. The underlying observations remain
null. Preserve this correction until the generator's null handling is fixed.

TikTok account `@bookquotes.app` is active, with 20 returned API records, 5 followers and analytics
access. Token expiry is `2026-11-04T21:10:06.573Z`; reconnect flags are false. Controlled ID
`7667570006032387350` remains absent from the connected inventory and has no attributable analytics,
so the later publishing-integrity, duplicate, native-metadata, evidence and second-slot holds remain
active. No TikTok mutation or reply was made. The newest connected public row remains the 12
September `Gladwell` post (3 views, reach 3, 1 save, 0 shares/comments), outside the review window.
Native Account Check and comment/message text remain unavailable; failed Creator Inbox request
`6aa4f018662ee2d345bceb39` is unresolved.

The TikTok preparation queue remains below three viable items: `cr-03` and `cr-04` frame sampling
still fails with AVFoundation `Cannot Decode`, and no third validated brief is ready. The official GB
Creative Center is login-gated. Three linked creator profiles (approximately 2.3k, 12.6k and 18.2k
followers) failed to return readable posts, so a representative 15-20-post sample remains
unavailable. TikTok's 26 October September-bestsellers report and an October seasonal BookTok report
were logged as context only; no style, evidence-led content brief or confidence change is justified.

### Previous operational note — 3 November 2026, 09:00 Europe/London

The 2 November Facebook item `122121072519415831` is confirmed published once by the BookQuotes
Page at Graph `created_time=2026-11-02T13:00:03+0000`; its permalink is
`https://www.facebook.com/122107379391415831/posts/122121072519415831`. The read-only
`scheduled_posts` reconciliation at approximately 08:55 confirms seven one-per-day Page-authored
items for 3-9 November. Today's `122121333891415831` remains scheduled for 13:00 GMT, but its
reading-note topic overlaps 7 October. The local edit policy still has `writes_enabled=false`; do
not bypass it or create a competing replacement. The row requires manual correction or cancellation
in Meta Planner before publication. The scheduled edge does not expose per-post audience visibility,
so Public status cannot be independently confirmed from this API read. Facebook insights fail with
HTTP 400 (`#100`, invalid metric), post `get` fails with `#12` (deprecated singular statuses API),
and the comments permission/read remains unavailable (`#10`); metrics remain null. The count is seven,
but the 3-8 November rows are six consecutive text-only prompts, with only the approved `bq14-13`
photo card on 9 November (one app-led item in seven, 14.3%). The current queue therefore fails the
consecutive-format variety guard as well as today's duplicate-topic gate; no automated correction
can run while the local write policy is disabled.

TikTok account `@bookquotes.app` is active with 20 returned API records, 5 followers and analytics
access; the token is healthy through `2026-11-03T19:47:26.637Z` and does not require reconnection.
The controlled ID `7667570006032387350` is absent from the current connected inventory. Earlier
native Studio evidence recorded it once as Public, but no attributable analytics entry is available,
so that read does not clear later publishing-integrity holds. The latest connected public row is the
12 September `Gladwell` post (3 views, reach 3, 1 save, 0 shares/comments). Native Account Check and
comment/message text remain unavailable; failed request `6aa4f018662ee2d345bceb39` remains unresolved.
No TikTok publishing, editing, deletion or automatic reply was made.

The TikTok preparation queue remains below three viable items. Frame sampling of the existing
`cr-03` and `cr-04` MP4s failed at every sampled point with AVFoundation `Cannot Decode`; their cover
PNGs can be viewed, but the required muted, frame-level and phone-size checks cannot be completed.
The separate rejected Remotion placeholder cuts remain ineligible. The official UK Creative Center
shows a login shell and its hashtag-list route returns 501; direct creator pages remain inaccessible.
No representative 15-20-post creator sample, style change, new brief or confidence change is
justified. One contextual UK BookTok signal and one seasonal-media signal are logged in
`TikTokResearchLog.md`; neither clears a production or publishing gate.

### Previous operational note — 2 November 2026, 09:49 Europe/London

The 1 November Facebook prompt `122120952153415831` remains confirmed published once at Graph
`created_time=2026-11-01T13:00:10+0000`. Today's `122121072519415831` is still scheduled for
13:00 GMT and is not yet due at this audit. A direct read-only `scheduled_posts` reconciliation
returns exactly eight one-per-day Page-authored rows for 2-9 November, with the BookQuotes identity
confirmed; the API still does not expose an explicit per-post audience field. The 8 November text
prompt and the approved `bq14-13` card on 9 November remain read back once. `bq14-13`'s approved
1080x1920 asset hash still matches `d6d9368f8587894fa875f3ebb1f6258f34178baa011fe1d6faa5e7aae267b99c`.
The 3 November reading-note prompt still overlaps the 7 October topic and requires manual correction
or cancellation because the safe edit/delete path is unavailable. No Facebook mutation was made.
Facebook comments still return `#10` and insights return an invalid-query error; metrics remain null.
The latest Instagram media comments read returns an empty list.

TikTok remains active as `@bookquotes.app` with 20 API post records, 5 followers and analytics access.
Token health is `ok`, reconnect flags are false, and expiry is `2026-11-02T18:32:49.325Z` (about
8.7 hours remaining at the read). No new public row appeared; the latest public row remains the
12 September item with 3 views, 3 reach and 1 save, retained as an integrity observation only. Native
Account Check and comment/message text remain unavailable, the failed Creator Inbox request
`6aa4f018662ee2d345bceb39` remains unresolved, and all publishing-integrity, duplicate, native
metadata, evidence and second-slot holds remain active. The preparation queue remains below three
viable items: `cr-03` and `cr-04` still need full frame-level and phone-size preflight, with no third
validated item. The UK Creative Center page remains login-gated in the available read, so no current
15-20-post sample or new style evidence was added. No TikTok mutation or automatic reply was made.

## Current Operational Note — 2 November 2026, 05:39 Europe/London

The 1 November Facebook prompt `122120952153415831` is confirmed published once at Graph
`created_time=2026-11-01T13:00:10+0000`; its permalink is
`https://www.facebook.com/122107379391415831/posts/122120952153415831`. Today's 2 November prompt
`122121072519415831` remains scheduled for 13:00 GMT and is not yet due at this audit time. The direct
scheduled edge now contains eight one-per-day rows for 2-9 November. The new 8 November text prompt
`122121855219415831` was scheduled for 12:30 GMT and read back. The approved `bq14-13` reader-practice
card was scheduled once for 9 November at 12:30 GMT as a low-risk product-led item to bring the
upcoming mix near 15%; the publish CLI returned no read-back, but the read-only scheduled edge confirms
exactly one Page-authored row `122121867855415831`, `is_published=false`. No duplicate retry was made.
The 3 November reading-note prompt `122121333891415831` still duplicates the 7 October topic and
requires manual correction or cancellation because the safe edit/delete path is unavailable. The
scheduled edge confirms the BookQuotes Page identity but does not return an explicit audience field.
Facebook post insights are unavailable (`#100`, invalid metric); the post `get` edge returns `#12`,
and the comments edge returns `#10` because `pages_read_user_content` or Page Public Content Access
is not granted. Instagram remains at 19 media rows, latest 30 August; latest media comments are empty.

TikTok remains active as `@bookquotes.app` / `6a7e30f977555aae0187cea3`, with 20 API post records,
5 followers and analytics access. Token health is `ok`, both reconnect flags are false, and expiry is
`2026-11-02T18:32:49.325Z` (about 12.9 hours remaining). No new public post appeared in 26 October-1
November. The latest public row remains the 12 September item with 3 views, 3 reach and 1 save; it is
retained as a publishing-integrity observation, not a current creative result. TikTok comments/messages
and native Account Check are not readable through the available API. The failed Creator Inbox request
`6aa4f018662ee2d345bceb39` remains unresolved. Publishing-integrity, duplicate, native metadata,
evidence and second-slot holds remain active; no TikTok mutation or automatic reply was made. The
preparation queue is below three viable items: `cr-03` and `cr-04` are still marked
`needs_illustrated_cut` despite MP4/cover files existing, and require full frame-level and phone-size
preflight; no third validated item is ready. The UK Creative Center route returned a 501 for its
hashtag-list request; direct TikTok creator pages were blocked, so no representative 15-20-post sample
or new style claim was available. No hypothesis confidence changed.

## Current Operational Note — 31 October 2026, 09:07 Europe/London

The 30 October Facebook prompt `122120616441415831` and today's 31 October prompt
`122120791377415831` are confirmed published once. Graph read-back shows `created_time=2026-10-31T12:00:01+0000`
for today's item at `https://www.facebook.com/122107379391415831/posts/122120791377415831`. The rolling
Facebook queue now contains exactly seven future Public, text-only rows for 1-7 November:
`122120952153415831` (1 November), `122121072519415831` (2 November), `122121333891415831`
(3 November), `122121333921415831` (4 November), `122121462009415831` (5 November),
`122121633429415831` (6 November) and `122121633693415831` (7 November). The 6 November and
7 November prompts were each preflighted, approved, scheduled and read back for 13:00 Europe/London.
The 3 November hook still overlaps the 7 October reading-note prompt and requires manual correction or
cancellation before publication; the configured update path remains disabled. Meta identity and
permissions remain verified for Page `1246405755221229` and connected Instagram `bookquotes.app`
(`17841434821362428`). Instagram remains at 19 media rows with latest publication 30 August; no
Instagram write or reply was made. Facebook post insights and latest-post comments remain unavailable
because both Graph reads return HTTP 400 (`#12`, singular statuses API deprecated).

TikTok is active as `@bookquotes.app` with 20 post records returned, 5 followers and analytics access.
Token health reports `status=ok`, `reconnect_required=false`, `needs_reconnection=false`, and expiry
`2026-10-31T17:25:17.352Z` (about 8.3 hours remaining). No new public row or attributable analytics
entry appeared; the latest public row remains the 12 September Gladwell item (3 views, 3 reach, 1 save),
retained as an integrity observation. The failed Creator Inbox request `6aa4f018662ee2d345bceb39`
remains failed. Publishing-integrity, duplicate, native metadata, evidence and second-slot mutation
holds remain active; no TikTok mutation or automatic reply was made. The preparation queue remains below
the required three viable items because `cr-03` and `cr-04` still need illustrated cuts. The official
Creative Centre route remains login-gated and no representative current UK sample was available. No
weak replacement was manufactured.

## Current Operational Note — 30 October 2026, 08:58 Europe/London

The 29 October Facebook prompt `122120437803415831` is confirmed published once; Graph read-back
shows `created_time=2026-10-29T12:00:30+0000` at
`https://www.facebook.com/122107379391415831/posts/122120437803415831`. The rolling Facebook queue
has been extended and read back with exactly seven Public, text-only rows for 30 October-5 November:
`122120616441415831` (30 October), `122120791377415831` (31 October), `122120952153415831`
(1 November), `122121072519415831` (2 November), `122121333891415831` (3 November),
`122121333921415831` (4 November) and `122121462009415831` (5 November). The new 5 November row
was preflighted, approved, scheduled and read back for 13:00 Europe/London. The pre-existing 30-31
October rows are scheduled at 12:00 UTC, which is 12:00 GMT and 30 minutes earlier than the normal
12:30 text slot; no reschedule mutation was attempted because the CLI has no safe edit/delete path.
The 3 November hook overlaps the 7 October reading-note prompt and requires manual correction or
cancellation before publication; the configured update path remains disabled. Meta identity and
permissions remain verified for Page `1246405755221229` and connected Instagram `bookquotes.app`
(`17841434821362428`). Instagram remains at 19 media rows with latest publication 30 August; the
latest media comments read returned an empty list and no Instagram write was made. Facebook post
insights and latest-post comments reads remain unavailable because both Graph reads return HTTP 400
(`#12`, singular statuses API deprecated).

TikTok is active as `@bookquotes.app` with 20 post records returned, 5 followers and analytics
access. Token health now reports `status=ok`, `reconnect_required=false`, `needs_reconnection=false`,
and expiry `2026-10-30T17:26:12.583Z` (about 8.4 hours remaining). No new public row or attributable
analytics entry appeared; the latest public row remains the 12 September Gladwell item (3 views, 3
reach, 1 save), retained as an integrity observation. The failed Creator Inbox request
`6aa4f018662ee2d345bceb39` remains failed. Publishing-integrity, duplicate, native metadata, evidence
and second-slot mutation holds remain active; no TikTok mutation or automatic reply was made. The
TikTok preparation queue remains below the required three viable items: `cr-03` and `cr-04` still
need illustrated cuts, while `cr-01`, `cr-02` and `cr-05`-`cr-07` are already live or held. The
official Creative Centre trends route is login-gated, and public creator-profile pages yielded no
readable posts; no representative 15-20-post sample or new UK style evidence was available. No weak
replacement was manufactured.

## Current Operational Note — 29 October 2026, 09:01 Europe/London

The 28 October Facebook prompt `122120300115415831` is confirmed published once; Graph
read-back shows `created_time=2026-10-28T12:00:02+0000` at
`https://www.facebook.com/122107379391415831/posts/122120300115415831`. The rolling Facebook queue
has been extended and read back with exactly seven Public, text-only rows for 29 October-4 November:
`122120437803415831` (29 October), `122120616441415831` (30 October), `122120791377415831`
(31 October), `122120952153415831` (1 November), `122121072519415831` (2 November),
`122121333891415831` (3 November) and `122121333921415831` (4 November). The two new rows were
approved, scheduled and read back at 13:00 Europe/London. A post-schedule audit found that the 3
November hook overlaps the 7 October reading-note prompt; the configured update path is disabled, so
that row requires manual correction or cancellation before publication. The pre-existing 29-31 October
rows are returned by Graph at 12:00 UTC after the UK clock change; no reschedule mutation was attempted
because the CLI has no safe edit/delete path and duplicate creation would be unsafe. Meta
identity and permissions remain verified for Page `1246405755221229` and connected Instagram
`bookquotes.app` (`17841434821362428`). Instagram remains at 19 media rows with latest publication
30 August; its latest media comments read returned an empty list and no Instagram write was made.
Facebook post insights and latest-post comments reads remain unavailable because both Graph reads return
HTTP 400 (`#12`, singular statuses API deprecated).

TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access. The
account read reports token `expires_at=2026-10-29T14:33:41.900Z`, `reconnect_required=true`,
`needs_reconnection=false`, `status=expiring_soon` and approximately 5.5 hours remaining. An OAuth
reconnect flow was opened in Brave, but authorization is not complete and requires the user to finish
the TikTok authorization in that browser tab. No new public row or attributable analytics entry
appeared. Keep publishing-integrity, duplicate, native metadata, evidence, reconnect and second-slot
mutation holds active; no TikTok mutation or automatic reply was made. The TikTok preparation queue
remains below the required three viable items: `cr-03` and `cr-04` still need illustrated cuts, while
`cr-01`, `cr-02` and `cr-05`-`cr-07` are already live or held and must not be re-uploaded. The
official Creative Centre trends route is login-gated and exposed no usable current UK sample, so no
new style or evidence change was warranted. No weak replacement was manufactured.

## Current Operational Note — 27 October 2026, 09:15 Europe/London

The 26 October Facebook prompt `122119976613415831` is confirmed published once; Graph read-back
shows `created_time=2026-10-26T12:00:06+0000` at
`https://www.facebook.com/122107379391415831/posts/122119976613415831`. The rolling Facebook queue
has been extended and read back for 27 October-2 November; the scheduled edge contains exactly seven
Public, text-only rows with no duplicate copy. The new 2 November row is
`122121072519415831`, read back at
`https://www.facebook.com/122107379391415831/posts/122121072519415831`, scheduled for 13:00
Europe/London. The pre-existing 27-31 October rows are returned by Graph at 12:00 UTC after the UK
clock change; no reschedule mutation was attempted because the CLI has no safe edit/delete path and
duplicate creation would be unsafe. Meta identity and permissions remain verified for Page
`1246405755221229` and connected Instagram `bookquotes.app` (`17841434821362428`). Instagram remains
at 19 media rows with latest publication 30 August; its latest media comments read returned an empty
list. TikTok is active as `@bookquotes.app` with 24 public rows, 5 followers and analytics access; the
account read reports token `expires_at=2026-10-27T11:14:06.569Z`, `reconnect_required=true`,
`needs_reconnection=false`, `status=expiring_soon` and approximately 1.46 hours remaining. No new
public row or attributable analytics entry appeared. TikTok mutation holds remain active because
publishing-integrity, duplicate, native metadata, evidence and reconnect controls are unresolved.
Facebook post-insights and latest-post comments reads return HTTP 400 (`#12`, singular statuses API
deprecated), so those measures remain unavailable. The current Creative Centre trends route is
login-gated and exposed no usable current UK sample, so no new external creative sample was added.
No TikTok mutation or automatic reply was attempted. The TikTok preparation queue remains below the
required three viable items: there is no release-ready future brief; `cr-03` and `cr-04` need
illustrated cuts, and already-live or held rows must not be re-uploaded. No weak replacement was
manufactured.

## Current Operational Note — 26 October 2026, 09:03 Europe/London


The 25 October Facebook prompt `122119828977415831` is confirmed published once; Graph read-back
shows `created_time=2026-10-25T12:00:18+0000` at
`https://www.facebook.com/122107379391415831/posts/122119828977415831`. The rolling Facebook queue
has been extended and read back for 26 October-1 November; the scheduled edge contains exactly seven
Public, text-only rows with no duplicate copy. The new 1 November row is
`122120952153415831`, read back at
`https://www.facebook.com/122107379391415831/posts/122120952153415831`, scheduled for 13:00
Europe/London. The pre-existing 26-31 October rows are returned by Graph at 12:00 UTC after the UK
clock change; no reschedule mutation was attempted because the CLI has no safe edit/delete path and
duplicate creation would be unsafe. Meta identity and permissions remain verified for Page
`1246405755221229` and connected Instagram `bookquotes.app` (`17841434821362428`). Instagram remains
at 19 media rows with latest publication 30 August; its latest media comments read returned an empty
list. TikTok is active as `@bookquotes.app` with 24 public rows and 5 followers; the account read
reports token `expires_at=2026-10-25T10:11:23.478Z`, `reconnect_required=true` and
`status=expiring_soon`, with no new public row or attributable analytics entry. TikTok mutation holds
remain active because publishing-integrity, duplicate, native metadata, evidence and reconnect
controls are unresolved. Facebook post-insights and latest-post comments reads return HTTP 400 (`#12`,
singular statuses API deprecated), so those measures remain unavailable. The current Creative Centre
trends route redirects to a logged-in Creative Centre page, so no new external creative sample was
added. No TikTok mutation or automatic reply was attempted. The TikTok preparation queue remains
below the required three viable items: there is no release-ready future brief; `cr-03` and `cr-04`
need illustrated cuts, and already-live or held rows must not be re-uploaded. No weak replacement was
manufactured.

## Purpose

This runbook defines how BookQuotes maintains a regular organic publishing flow without requiring
approval for every routine Facebook post. The system should behave like a careful editor, not a
blind autoposter.

Facebook is the first automatic channel. Approved bank cards are scheduled on Graph at 13:00
Europe/London. Instagram publishes the same approved bank through a separate 13:00 due agent;
Graph cannot schedule. TikTok activation was recorded for the measured establishment phase on 18
August, but later publishing-integrity holds currently pause TikTok mutations; its cadence and
quality gates live in `TikTokOperatingRunbook.md`.

## Publishing Authority

The daily BookQuotes social automation may create, schedule and publish routine organic Facebook
posts that pass every gate in this document. This standing authority replaces the previous
per-post approval rule for this limited category.

Automatic authority covers:

- verified book recommendations and reading lists;
- reader discussion prompts;
- annotation, reading-journal and commonplace-book practices;
- book-club prompts;
- low-risk BookQuotes workflow demonstrations;
- carousels, photos, text posts and organic Reels;
- routine rescheduling after a clearly identified technical publishing failure.

TikTok routine authority is limited to one reader-first post per day at 19:30 Europe/London during
the establishment phase. The first seven comparable posts use the 60/20/15/5 editorial mix. A
second daily slot remains a later controlled experiment, not a default cadence. That authority is
currently superseded by the active single-writer, duplicate, metadata and evidence holds recorded
in `TikTokOperatingRunbook.md`; research and production planning may continue, but no TikTok
upload, schedule, edit, delete or re-upload may occur automatically until those holds clear.

The 19 August audit found a same-caption Player of Games duplicate in the native TikTok library.
Until the single-writer path and duplicate guard are reconciled, TikTok uploads are held. Keep the
existing 19:30 baseline and do not delete or re-upload the duplicate automatically.

Automatic authority does not cover:

- paid advertisements, boosts, budgets or targeting;
- competitions, giveaways, discounts or financial commitments;
- complaints, negative sentiment or customer-support claims;
- subscriptions, billing, refunds or purchase promises;
- privacy, account deletion, legal or regulatory matters;
- partnerships, sponsorships, endorsements or publisher relationships;
- unverified claims, unclear visual rights or substantial copyrighted extracts;
- deleting published content, except to contain a clear rights, privacy or safety problem.

Those cases must be logged and presented to the user with a recommended action.

## Cadence

Maintain a rolling seven-day Facebook queue with one strong primary post per day.

- Use 13:00 Europe/London for the approved content-bank cards and the current text prompts.
- Use 18:30-19:00 Europe/London only for a distinct visual/Reel slot, not as a second copy of
  the same bank card.
- Do not publish more than one primary post in a day unless account evidence supports it and the
  second item is materially different.
- Keep app-led content near 15% of output. The Page should remain useful to readers who never
  download the app.
- Avoid repeating the same topic, opening hook or format on consecutive days.

## Daily Automation

At 09:00 Europe/London:

1. Read the **Current operating loop** block in `PublishingStatus.md` first. Do not treat older
   dated notes as live queue state. Also read `PerformanceLearningLog.md`, this runbook and
   `ContentBankRunbook.md`.
2. Confirm the previous scheduled Facebook item moved to Published and record its live URL, actual
   time, format and initial metrics.
3. Read Graph `scheduled_posts` for Page `1246405755221229`. Treat the native read-back and the
   current operating-loop block in `PublishingStatus.md` as authoritative; do not infer the live
   queue from an older bank snapshot or describe an unverified queue as full.
4. Check today's Facebook item for correct account, public visibility, date, time, caption, cover,
   media, links and absence of accidental paid promotion.
5. If today's Facebook item is missing and the slot is still more than ten minutes away, select or
   create a replacement that passes the content and rights gates below, then schedule it. Do not
   duplicate an approved bank card already on Graph.
6. Maintain at least seven future Facebook days. Use the approved bank before creating new assets.
   Instagram is not published by this 09:00 job. Name the separate path:
   `uk.bookquotes.instagram-due` at 13:00, with `pre-publish-awake` at 12:50. TikTok reconnect is
   `uk.bookquotes.tiktok-reconnect` at 09:05.
   Once the active TikTok integrity holds are cleared and the native validation gate is recorded as
   clear, the next eligible category Reel may publish at 19:30 under `TikTokOperatingRunbook.md`;
   do not add a same-day second Reel.
7. Inspect comments and messages. Routine acknowledgements and verified factual answers may be
   posted automatically; sensitive or ambiguous replies must be drafted for review.
8. Append the actions and evidence to `PerformanceLearningLog.md`, update `PublishingStatus.md`,
   and write the native checkpoint values to `GrowthEvidence.json`. Preserve unavailable fields as
   `null`; never convert missing data to zero.
9. Run `python3 scripts/growth_scorecard.py Marketing/Social/CommunityPush/GrowthEvidence.json
   --output Marketing/Social/CommunityPush/GrowthScorecard.md` from the repository root. The daily
   marketing control plane ingests this versioned ledger read-only, and the Monday job includes it
   in the cross-product experiment inventory.
10. Report publishing failures, rights concerns, sensitive replies or a queue shorter than three
    days. Routine successful runs need only a concise status.

## Content Gate

Every automatically published item must:

1. Fit the editorial mix and a repeatable series in `TikTokEditorialStrategy.md` or
   `IntensiveCampaign.md`.
2. Identify a useful reader outcome, question or recommendation in the opening frame or sentence.
3. Verify title, author, edition, publication status and factual claims against credible sources.
4. State honestly whether a recommendation is based on direct reading, credible research or
   community interest.
5. Avoid implying sponsorship, publisher approval or personal reading that did not occur.
6. Use restrained hashtags and remain useful without them.
7. Pass a complete phone-sized visual review with no clipped text, blank frames or misplaced
   annotations.

## Rights Gate

Every visual must have a recorded basis for use:

- original BookQuotes artwork, screenshots or photographs;
- a BookQuotes-created Remotion or tldraw-derived composition;
- publisher publicity material used under stated terms or permission;
- a limited book-cover reproduction that is necessary and proportionate to genuine review or
  recommendation commentary;
- typography-led material that does not reproduce protected artwork.

Do not take marketing images from retailer listings. Keep quotations short, attributed and
necessary to commentary. If the source or permission basis is unclear, use a typography-led
replacement or stop for review.

## Preflight

Before scheduling or publishing, verify:

- the BookQuotes Page is the active identity;
- visibility is Public;
- the intended date and Europe/London time are correct;
- the asset opens and contains no platform watermark;
- the cover frame communicates the topic immediately;
- all text fits inside mobile safe areas;
- links open to the intended destination;
- no AI label, location, tag, paid boost or cross-post was enabled accidentally;
- the post is not a duplicate of anything published or queued in the previous 30 days.

## Failure Handling

- If a scheduled item does not publish, retry once after confirming the network, account and
  asset.
- If retrying would miss the intended moment by more than two hours, move it to the next suitable
  slot and use a verified evergreen replacement where available.
- Never publish the same item twice to compensate for uncertain status. Confirm Published first.
- Do not silently delete or hide a live post.
- Log the observed failure, attempted recovery and final state.

## Learning Loop

Measure downstream value rather than raw views:

- saves, shares and meaningful comments;
- non-follower reach;
- Reel watch time and completion;
- profile visits, follows and link clicks;
- recurring reader language;
- App Store signals on product-led posts.

Change one major variable at a time where practical. Require repeated evidence before materially
changing cadence or editorial mix.

## Current Operational Note

As of 2 October 2026, 08:32 Europe/London, Meta identity and the Page scheduled edge are readable.
The `BookQuotes` Page (`1246405755221229`) is the active identity and the 27 September reader
prompt is published once at 13:00 BST. The previously empty queue was rebuilt with seven future
Facebook rows for 2-8 October at 13:00 Europe/London; each new row was preflighted, approved,
scheduled and read back once. No duplicate was created.

The last verified Facebook post-level insights still return HTTP 400, so metrics remain Not
available rather than zero. The Facebook comments request still lacks the required page-comment
permission. Instagram remains connected as `bookquotes.app`; the current read exposes 19 rows with
latest 30 August, so no fresh Instagram publication is claimed and no Instagram write was made.

The TikTok read succeeded: `@bookquotes.app` remains active with 24 public rows, 7 followers and
analytics access; the current inventory has no analytics sync timestamp. Gladwell reads 3 views /
3 reach / 1 save, business non-fiction reads 3 views / 2 reach / 1 save, and Freak! reads 252 views
/ 225 reach. Token health is `expiring_soon` with `reconnect_required=true` and expiry
`2026-10-02T13:24:12.214Z`; keep the reconnect path active. The single-writer, duplicate,
metadata, evidence and second-slot holds still block TikTok mutations. No TikTok upload, schedule,
edit, delete or re-upload was made.
