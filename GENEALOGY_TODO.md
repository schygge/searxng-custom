
## CRITICAL TODO 47: MOBILE-BOTTOM-PANEL-BUTTON-FEEDBACK-20261218

Reported by Johannes 2026-12-18 ~10:44 CET via Fo. Priority: CRITICAL (mobile UX blocker).

Problem
- On mobile, in map view and in tree view, pressing a bottom panel button gives no visible feedback, so it is unclear what the button did.

Requirement
- Every bottom panel button press on mobile must trigger a short text saying what happened when the button was pushed. Applies in both map view and tree view.

Verification
- Mobile viewport: press each bottom panel button in map view and tree view; each press shows its own confirmation text naming the action taken.

## CRITICAL TODO 48: MAP-MARKER-COVERAGE-LEADS-ON-MAP-20261218

Reported by Johannes 2026-12-18 ~10:44 CET via Fo. Priority: CRITICAL.

Problem
- Out of all karlulrik's nodes, staged or otherwise, only about 6 appear on the map.

Requirement
- Leads must appear on the map as well as the default node markers, on by default.
- The lead markers can be turned off in the bottom panel if the user wants.

Verification
- For karlulrik's tree, count nodes plus staged leads against markers rendered on the map: all nodes and all leads must appear by default, and the bottom panel toggle removes lead markers without touching node markers.
