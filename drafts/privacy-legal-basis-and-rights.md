# Draft for owner review — legal bases, rights, transfers and complaints

Prepared 4 November 2026 for the open items in [LAUNCH-CHECKLIST.md](../LAUNCH-CHECKLIST.md).
**Not legal advice and not published.** `drafts/` is excluded from the Pages
build. Once approved, paste the sections into `privacy/index.md`,
`RuyLopez/docs/PRIVACY.md` and `Strings.privacySections`, with the same
date in all three, and run `test/settings/privacy_screen_test.dart`.

## Facts found in local configuration (4 November 2026)

| Provider | Region found | Where it was read | Still to confirm in the account |
| --- | --- | --- | --- |
| Supabase (database, auth, verifier) | AWS `eu-west-1` (Ireland) | `RuyLopez/supabase/.temp/pooler-url` (host only) | Region and plan in the dashboard; DPA accepted; support/sub-processor access outside the EU/EEA |
| Sentry (crash reports) | EU ingest (`*.ingest.de.sentry.io`) | Host of `SENTRY_DSN` in the private `dart-defines.json` (key not read) | Organisation data region is EU; 90-day retention set; DPA |
| PostHog (optional counts) | EU (`eu.i.posthog.com`) | `lib/app/usage_counts.dart` default host | One-year retention set; DPA; "discard IP / no GeoIP" project setting |
| Google Play (purchases) | Google's own | Not configurable by the app | Google acts under its own terms for payments; check its role per the Play agreement |

The private `dart-defines.json` on this PC has no `OPENING_ENTITLEMENT_PUBLIC_KEY`,
so `tool/check_purchase_config.py` will (correctly) refuse a store build until
RL-14's key is provisioned.

## Proposed text: "Why we use it" (legal bases)

Ruy Lopez is operated by **[confirm: Jonathan / Johnny Berentsen]**, Norway,
who is the controller for the data below. Contact: jonathan@nullmening.org.

| Purpose | Data | Proposed legal basis (GDPR art. 6(1)) |
| --- | --- | --- |
| Online account, leaderboard, public profile | Anonymous ID, nickname, rated results and PGN, profile statistics | (b) providing the online features you choose to use; the anonymous session that starts before a nickname: (f) legitimate interest in letting you browse the leaderboard and keep results ready to upload |
| Opening unlock: verify, restore, refund handling | Purchase token, installation ID, signed access record | (b) delivering the purchase you made |
| Tip and name reports, moderation | Position, tip, nickname, comment, reporter's anonymous ID | (f) legitimate interest in correct tips and a respectful leaderboard |
| Crash reports | Error, stack trace, app version, device model, OS | (f) legitimate interest in finding and fixing faults; no nickname, games or account ID |
| Optional usage counts | Events listed in the policy | (a) consent, given by enabling **Share usage counts** and withdrawn by disabling it |
| Support emails and deletion requests | What you write to us, your email address | (f) answering you; (c) where a request concerns your data-protection rights |
| Security and abuse prevention | IP address seen by providers, rate-limit state | (f) legitimate interest in keeping the service working and safe |

Decision for the owner: whether crash reports stay on legitimate interest
(current behaviour: sent whenever a DSN is configured) or move behind consent
like usage counts. Legitimate interest needs a short balancing note kept on
file; Datatilsynet expects one.

## Proposed text: "Where it is processed"

Supabase stores the online data in the EU (Ireland). Crash reports go to
Sentry's EU region and optional counts to PostHog's EU region. These
providers may give support or sub-processor access from outside the EU/EEA;
where they do, they rely on the EU Commission's standard contractual clauses
or the EU–US Data Privacy Framework, as stated in their data processing
agreements. **[Owner: confirm each DPA and transfer mechanism, then remove
any sentence that does not apply.]**

## Proposed text: "Your rights" (replaces the opening of the current section)

You have the right to access, correct and delete your data, to restrict or
object to processing based on legitimate interest, to receive data you gave
us in a portable format, and to withdraw consent at any time without
affecting earlier processing. Most of this is in the app: games and
statistics are on your phone, Public profile and Share usage counts are
switches in Settings, and Settings › Delete my account and data erases the
server record. For anything else write to the contact address; because
accounts have no email or password, we will ask for a way to verify that a
record is yours (for example a code shown in the app) before acting, and we
answer within one month.

You can complain to the Norwegian Data Protection Authority, Datatilsynet
(<https://www.datatilsynet.no>), or to the authority where you live.

## Proposed text: retention additions

- Support and deletion emails: kept **[owner: e.g. 12 months]** after the
  matter is closed, then deleted.
- Supabase backups: daily backups kept **[confirm plan's retention, e.g. 7
  days]**; deleted accounts disappear from backups when those expire.
- Provider logs (Supabase API/auth, function logs): **[confirm in dashboard]**.

## Other inconsistencies to settle before publication

1. Operator name: draft terms say **Jonathan Berentsen**; `RuyLopez/docs/STORE_LISTING.md`
   says display name **Johnny Berentsen**. Use the registered name in the
   policy and terms; the store display name may differ.
2. Draft terms ask "parents and guardians" to help children choose a nickname,
   while the policy states a 16+ audience. Either drop the sentence or say
   "players under 18".
3. The public policy and draft terms already live at
   snickers-bar74.github.io (pushed 3 November, commit `1575355`) describe the
   opening purchase, which no distributed build contains yet. Harmless while
   labelled, but the Android release must not ship without these and the
   in-app copy matching the exact build.
4. The in-app copy has no "Open source" section; the document and public page
   do. The in-app Credits screen and Source code link cover the GPL notice, so
   this is a choice, not a gap.
