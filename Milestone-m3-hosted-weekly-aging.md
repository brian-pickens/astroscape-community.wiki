# Weekly delivery and active work aging in development

**Availability:** hosted-development

The hosted development gadget now shows weekly delivery evidence and current active-work aging alongside the primary delivery card. A small synthetic Jira ledger was checked in the running gadget; this is development availability, not a production release.

## Checks

- Current completion coverage is 1 of 2 (50%); median and P85 display below 0.1 days. The refreshed backend report confirms both are 445 milliseconds.
- Monday-based UTC weekly evidence contains only the qualifying synthetic completion in its included and P85 sets; the other completion is excluded for missing active entry. Earlier current-window weeks show unavailable statistics, not zero. Small-sample and low-coverage warnings are visible.
- The prior window retains 2 of 3 included completions. Coverage, current, prior and weekly evidence were opened and inspected.
- Current active-episode aging contains only the still-active synthetic item at 40.0 days, with a strictly-over-30-day review cue rather than a failure label. Backend age equals report time minus recorded active entry exactly.
- Report refresh and full dashboard reload retain the scope, primary result, weekly view, aging view and recorded-history caveat without configuration changes.
- At a 390-pixel browser viewport neither host document nor gadget document had horizontal overflow; Jira allocated only about 115 pixels to the gadget, so this is an embedding smoke check rather than a standalone mobile-layout claim.
- Three fresh gadget-only captures were visually inspected. Project header and dashboard chrome are cropped out; gray masks redact numeric report-scope fields and numeric issue/type identifiers only. Metric values, warnings and exclusion reasons are unchanged.

## Limitations

- Small synthetic ledger only: not supported large-workload, two-viewer permission, or complete MVP acceptance proof.
- Browser checks used the explicitly accepted inherited Node 26 environment; supported Node 24 reproducibility is not established.
- Jira-recorded history cannot verify pre-import or otherwise unrecorded transitions. Short synthetic completion intervals demonstrate calculation and evidence plumbing, not representative team delivery performance.
- No application-specific console failures were observed. Jira host preference requests returned 404 and host scripts emitted analytics, deprecation and IndexedDB warnings; these did not prevent the checked gadget results.
- Hosted development only, not a production release.

## Screenshots

![Hosted development delivery card showing below 0.1 days, 50 percent coverage and a low-coverage warning; numeric scope fields redacted.](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m3/m3-summary.png)
![Current UTC week with one included of two completions, small-sample and coverage warnings, and synthetic missing-active-entry exclusion evidence; numeric identifiers redacted.](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m3/m3-weekly-evidence.png)
![Synthetic active-work aging at 40.0 days with a strictly-over-30-day review cue, not failure; numeric identifiers redacted.](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m3/m3-aging.png)

[All milestones](Milestones)
