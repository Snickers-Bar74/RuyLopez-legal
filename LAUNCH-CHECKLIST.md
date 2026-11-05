# Ruy Lopez legal launch checklist

Updated 4 November 2026. Local materials are prepared; release approval is open.
See [the shared checklist](../LAUNCH-CHECKLIST.md).

## Prepared

- Existing repository moved to `D:\Prosjekter\Legal\RuyLopez-legal`; history/remotes and public base URL preserved.
- Public policy synchronized with the 26 October app policy, including public profiles.
- Existing account-deletion page retained; support and draft terms added.
- 3 November: local app/document/companion policies, listing worksheet and draft
  terms reconciled with the prepared Android one-time opening unlock, signed
  30-day offline access and intended 16+ audience. Correction 4 November: these
  were pushed with `1575355` and are live on GitHub Pages (privacy dated
  2026-11-03; support and draft terms return 200), ahead of any build with purchases.
- 4 November: [legal-basis, rights, transfer and retention draft](drafts/privacy-legal-basis-and-rights.md)
  prepared for owner review (excluded from the Pages build). Local config shows
  Supabase in AWS eu-west-1, Sentry EU ingest and PostHog EU. The three policy
  copies were compared: document and public page are identical; in-app text
  matches in substance and omits only the Open source section (Credits covers it).

## Data inventory and evidence

| Data | Where / purpose | Source to recheck for the release |
| --- | --- | --- |
| Games, practice, settings and analysis | Local app storage; Android may back up app data | `RuyLopez/docs/PRIVACY.md` |
| Anonymous session, chosen nickname, rated results/PGN and public-profile statistics | Online leaderboard and profile functions | `lib/features/online/player_profile.dart`, app privacy policy |
| Tip/name reports | Moderation and explanation corrections | App policy and report code |
| Optional usage counts | PostHog EU, off until opt-in | App policy and analytics implementation |
| Crash reports | Sentry when configured | App policy and release configuration |
| Purchase token, installation ID and signed access lease | Stateless Supabase verifier checks Google Play; signed lease stays locally | `RuyLopez/docs/PURCHASES.md`; production setup and real transactions remain unaccepted |

## Resolve before launch

- [ ] Confirm operator identity/contact address and complete applicable privacy rights/complaints information.
- [ ] Confirm lawful bases for online play, reports, diagnostics, support and optional usage counts. Proposed table and rights/complaint text are in the draft above; the owner decides crash reports' basis.
- [ ] Verify provider contracts, data locations and international-transfer safeguards. Regions found locally (draft above); DPAs and transfer mechanisms still need the accounts.
- [ ] Verify the stated one-year analytics and 90-day crash retention in provider settings; define backup/log/support retention too.
- [ ] Test account deletion online, offline/error handling, name-report de-identification, queued uploads and Android backup restoration. Confirm deleted data does not silently return.
  5 November, from source (not tried on a device): **it can return.** Restoring a backup made before deletion signs in as a new anonymous user, re-claims the old nickname and re-sends the profile and any queued results. Details and three options are in RuyLopez `docs/DATA_MODEL.md` › *When an Android backup comes back* (`be40eee`). The owner chooses the fix, or the policy wording. Chosen the same day: the app asks before putting the name back, and *Keep it off* drops the name and what was queued for it (RuyLopez `87519cf`, host tests only). The policy's backup paragraph stays accurate. Still to try on a device with a real backup restore.
- [ ] Test the external deletion request, including ownership verification for a nickname-only account.
- [ ] Check public-profile opt-out, leaderboard uploads, report text and analytics opt-in in the release. Keep `docs/PRIVACY.md`, public policy and in-app strings consistent.
- [x] Complete the public-profile disclosure in all three policy copies: `supabase/migrations/0009_public_profiles.sql` and `lib/features/online/player_profile.dart` also expose joined month and recent-game timestamps. The current synchronized policies omit those fields; source review found this existing gap. Done 28 October: the app strings, `docs/PRIVACY.md` (RuyLopez `0c9f866`) and `privacy/index.md` name both.
- [ ] Confirm target ages, child-directed/families positioning and content rating. Public nicknames require careful audience review.
- [ ] Configure/accept the one-time Play unlock and verifier, purchase/restore/refund/deletion behavior and disclosed 30-day offline refresh; reconcile provider logs/retention and exact-build Data safety. Code is already prepared in RuyLopez; do not reimplement it.
- [ ] Confirm GPL-3.0 corresponding source and Stockfish/other notices are supplied as required when distributing the APK; verify the promised public-source launch plan. 4 November: `package_source.py --check` failed at every commit since the purchase verifier (a PEM-header false positive); fixed in RuyLopez `0501e28`, and the check passes again. Credits lists Stockfish/chessground/dartchess as GPL-3.0 with the licence page and a Source code link.
- [ ] Review draft terms, set an effective date and publish approved pages.
- [ ] Verify public HTTPS links and store disclosures against the signed release, then complete the shared checklist.

## Release record

Not yet launched or reviewed. Record app version, legal commit, URLs, date and reviewer here.
