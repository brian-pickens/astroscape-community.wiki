# Active Delivery Time: a local development preview

**Availability:** local-preview

A synthetic local preview shows typical active delivery duration, the longer-duration tail, comparison context, data coverage, and the contributing issue evidence.

## Checks

- The three screenshots below are the original lead captures from 2026-10-12T15:35:31.594Z; a later independent verification on 2026-10-12 at 18:04 UTC exercised the local synthetic preview in a fresh isolated Playwright context. The original captures are not presented as images of that later run.
- Independent verification displayed a 6.0-day median, 10.0-day P85, and 5 of 6 completed issues included (83% coverage).
- Independent verification opened median evidence containing exactly DEMO-C1, DEMO-C2, DEMO-C3, DEMO-C4 and DEMO-C5, with durations of 2.0, 4.0, 6.0, 8.0 and 10.0 days respectively.
- Independent verification opened P85 tail evidence containing only DEMO-C5 (10.0 days). Coverage evidence contained the five included issues plus DEMO-X1, visibly excluded for missing-active-entry with duration unavailable.
- Closing median, P85 and coverage evidence restored focus to each opening trigger.
- At both 390-pixel and 320-pixel viewport widths, independent verification found no horizontal document overflow in either the baseline or open coverage evidence.

## Limitations

- These screenshots use fixed synthetic data, not live Jira history.
- This check does not establish hosted Jira behavior, full MVP completion, Marketplace availability, or complete accessibility certification.
- The independent local Playwright verification used explicitly approved inherited Node v26.5.0. It does not establish supported Node 24 or Forge-runtime reproducibility.

## Screenshots

![Synthetic desktop Active Delivery Time preview](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m1/desktop.png)
![Five synthetic issues contributing to the median](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m1/issue-evidence.png)
![Synthetic preview at a 390-pixel phone viewport](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m1/phone.png)

[All milestones](Milestones)
