**tl;dr:** New mod submissions are no longer reviewed in the order they arrive. The most promising ones are reviewed first, so others may wait longer or not get reviewed at all. In Windhawk 2.0 beta 1 and newer, there's an option to show and install unreviewed mods, which makes it easier for users to try mods before they're officially reviewed and merged.

## Background

Since Windhawk was first released in early 2022 and until the end of 2025, the number of new mod submissions was modest and manageable - the most active month was July 2025 with 20 new mods, still less than one mod a day on average. This started changing in 2026, as AI coding tools made it much easier to create mods. As of late 2026 (at the time of writing these lines), the number of new mods merged each month approaches 200. The number of submissions is even larger, around 20-30 new mod submissions a day (not including mod updates). It's no longer feasible to review mods at the rate they're submitted.

## The solution: unreviewed mods in Windhawk, priority-based mod reviews

The solution being tested right now consists of two parts:

1. In Windhawk 2.0 beta 1 and newer, there's an option in the Windhawk settings, "Show external mods", to show and install unreviewed mods. That makes it easier for users to install and try mods before they're officially reviewed and merged. Just like for regular mods, Windhawk tracks how many users each unreviewed mod has, as well as its ratings.

   The unreviewed mods listed in Windhawk are submissions that were handed over to a human reviewer. When the author comments `/ready-for-reviewer`, the mod is listed in Windhawk as it is at that point, and stays listed until the pull request is merged or closed. Later changes reach users only after the author comments `/ready-for-reviewer` again. A pull request that an AI review flagged as potentially misleading or harmful isn't listed.
2. Reviews will focus on top submissions, and other submissions may wait longer or not get reviewed. The best way to pick the top mods isn't clear yet. Perhaps it will be a combination of factors such as the number of users, the submitter's track record, and, in some cases, manual selection.

It's too early to say how effective this solution will be. The goal is to prioritize the submissions that stand out, whether for their quality, user demand or other reasons, and get them merged into the official catalog.

## Improving your submission's chances

Since not every submission gets reviewed, avoid the following, which make a submission much less likely to be reviewed and merged:

* **Overlap with an existing mod.** If a similar mod is already in the catalog, follow [Overlap with existing mods](Overlap-with-existing-mods). Often the better path is to offer your changes to the existing mod's author.
* **Unaddressed AI review findings.** Fix each finding, or add a short note explaining why you didn't. See the [Submission checklist](Submission-checklist#the-pull-request).
* **No screenshot or GIF.** It's the quickest way for reviewers and users to see what the mod does.
* **Blatantly low quality.** For example, a mod that doesn't work, a readme that doesn't explain what the mod does, or AI-generated code that was submitted without being tested.

## Other options that were considered

### Review mods at a fixed or best-effort rate

New mod submissions could be reviewed at a fixed rate, e.g. 10 a day, or on a best-effort basis, as before. Since submissions already outpace what can be reviewed and keep growing, it would take longer and longer for new mod submissions to be reviewed, and at some point, the queue would just become too large.

### Rely on AI reviews only

This option was quickly rejected as too risky. AI reviews remain the first step, but not the only one: they're helpful, but not perfect, and some cases still need human judgment.

### Community or third-party mod catalogs

Support for third-party mod catalogs in Windhawk has been suggested in the past. It's a significant change for Windhawk itself and for its users that requires some planning for things such as architecture, security, and user experience. It's also not clear that third-party catalogs would solve the problem, since they shift it to the catalog maintainers. For now, it's been deemed out of scope.

## Appendix: Windhawk mods over time

Number of mods at the end of each quarter. As of Nov 27, 2026, there are **1,005 mods**, so the last quarter is partial.

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2a78d6"
  xyChart:
    width: 1000
    height: 450
    xAxis:
      labelFontSize: 12
---
xychart-beta
    title "Windhawk mods over time"
    x-axis ["Q1 '22", "Q2 '22", "Q3 '22", "Q4 '22", "Q1 '23", "Q2 '23", "Q3 '23", "Q4 '23", "Q1 '24", "Q2 '24", "Q3 '24", "Q4 '24", "Q1 '25", "Q2 '25", "Q3 '25", "Q4 '25", "Q1 '26", "Q2 '26", "Q3 '26", "Q4 '26"]
    y-axis "Mods" 0 --> 1100
    line [11, 14, 17, 18, 33, 39, 51, 77, 95, 119, 145, 172, 191, 210, 246, 285, 385, 494, 659, 1005]
```

<details>
<summary>Monthly data</summary>

| Month | Mods | Added |
| --- | ---: | ---: |
| Mar 2022 | 11 | 11 |
| Apr 2022 | 13 | 2 |
| May 2022 | 14 | 1 |
| Jun 2022 | 14 | 0 |
| Jul 2022 | 16 | 2 |
| Aug 2022 | 17 | 1 |
| Sep 2022 | 17 | 0 |
| Oct 2022 | 18 | 1 |
| Nov 2022 | 18 | 0 |
| Dec 2022 | 18 | 0 |
| Jan 2023 | 21 | 3 |
| Feb 2023 | 26 | 5 |
| Mar 2023 | 33 | 7 |
| Apr 2023 | 37 | 4 |
| May 2023 | 38 | 1 |
| Jun 2023 | 39 | 1 |
| Jul 2023 | 43 | 4 |
| Aug 2023 | 44 | 1 |
| Sep 2023 | 51 | 7 |
| Oct 2023 | 57 | 6 |
| Nov 2023 | 68 | 11 |
| Dec 2023 | 77 | 9 |
| Jan 2024 | 82 | 5 |
| Feb 2024 | 91 | 9 |
| Mar 2024 | 95 | 4 |
| Apr 2024 | 103 | 8 |
| May 2024 | 110 | 7 |
| Jun 2024 | 119 | 9 |
| Jul 2024 | 126 | 7 |
| Aug 2024 | 136 | 10 |
| Sep 2024 | 145 | 9 |
| Oct 2024 | 159 | 14 |
| Nov 2024 | 164 | 5 |
| Dec 2024 | 172 | 8 |
| Jan 2025 | 176 | 4 |
| Feb 2025 | 184 | 8 |
| Mar 2025 | 191 | 7 |
| Apr 2025 | 195 | 4 |
| May 2025 | 205 | 10 |
| Jun 2025 | 210 | 5 |
| Jul 2025 | 230 | 20 |
| Aug 2025 | 242 | 12 |
| Sep 2025 | 246 | 4 |
| Oct 2025 | 263 | 17 |
| Nov 2025 | 270 | 7 |
| Dec 2025 | 285 | 15 |
| Jan 2026 | 315 | 30 |
| Feb 2026 | 347 | 32 |
| Mar 2026 | 385 | 38 |
| Apr 2026 | 411 | 26 |
| May 2026 | 453 | 42 |
| Jun 2026 | 494 | 41 |
| Jul 2026 | 534 | 40 |
| Aug 2026 | 575 | 41 |
| Sep 2026 | 659 | 84 |
| Oct 2026 | 839 | 180 |
| Nov 2026 (partial) | 1,005 | 166 |

</details>