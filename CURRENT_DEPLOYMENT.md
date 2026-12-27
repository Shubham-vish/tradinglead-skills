# TradingLead skills distribution

## Pending: Pine Script and workflow naming

Source now uses `tl-indicators`, `tl-pine` and
`tl-backtesting-optimization`, with compatibility routers for the old skill
names. UI text uses Pine Script; language IDs and command names stay unchanged.
Bundle revision 13 is prepared locally, not published. Existing immutable
bundles are retained. Installed app-managed loaders keep their released
names until an authorized compatible bundle release; the frontend also
requires its normal deployment. No commit, push or deployment is implied.

## Pending: scheduled Scanner review (2026-12-26 IST)

Source only. The command snapshot and `tl-screening` reference describe
`screening.schedules`; activation and stop stay in the Scanner UI. Confirm
compact catalog discovery and backend support before use.

Pushing source does not update installed skills. For distribution, follow
the compatible app-managed release steps in README.md: increment the revision,
validate, generate the immutable bundle and publish it together with the index.
Keep older compatible bundles. No bundle was published in this change.
