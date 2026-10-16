# Weekly delivery trends and active-work aging

**Availability:** local-preview

A local synthetic preview shows weekly delivery times, the issues behind each result, and the age of currently active work. Missing evidence is made explicit.

## Checks

- Five Monday-based UTC buckets cover March 3 noon to April 2 noon, 2026. The first and last are partial weeks; empty week 2 shows unavailable results, not zero.
- Weekly scale is 25 days, separate from the primary 70-day scale. The headline shows median 7 days, P85 20 days, and 6 of 7 completed issues included.
- Week 3 shows median and P85 of 8 days. Included evidence contains W3a, W3b and W3c; P85 evidence retains both tied issues W3b and W3c. Keyboard opening and closing restores focus.
- The Monday boundary puts only W4 (20 days) in week 4. Week 5 includes W5 (6 days) and excludes WX for missing active entry. Reopened W1 retains its original 2-day completion in week 1.
- Four aging rows show exact-30-day work without a review cue, 30 days plus 1 millisecond with a cue, unknown age without a recorded active crossing, and reopened W1 with a new 2-day active episode.
- Open weekly evidence causes no document overflow at 320px and 390px viewport widths.
- The incomplete-evidence scenario hides weekly statistics, counts, coverage and scale. Its four known aging rows are labeled as a partial population, without claiming an empty population.

## Limitations

- Local synthetic preview only; not deployed or released. These checks do not establish the full Jira MVP.
- Checks used expressly authorized Node 26.5.0 and project-pinned Playwright 1.63.0; Node 24 was not verified.
- Ages are rounded for display: exact 30 days and 30 days plus 1 millisecond both read 30.0 days, but only the latter has a review cue. Boundary timestamps are defined in the synthetic fixture.
- Small weekly samples and week 5's low coverage are visibly qualified.

## Screenshots

![Synthetic weekly delivery results with partial weeks, an empty week and a shared weekly scale](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m2/weekly-trend.png)
![Week 3 evidence retaining both synthetic issues tied at P85](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m2/weekly-tied-evidence.png)
![Four synthetic active-work aging rows with boundary, unknown and reopened cases](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m2/active-aging.png)
![Open weekly evidence cropped to the app section at a 390px viewport](https://raw.githubusercontent.com/wiki/brian-pickens/astroscape-community/images/m2/narrow-weekly-evidence.png)

[All milestones](Milestones)
