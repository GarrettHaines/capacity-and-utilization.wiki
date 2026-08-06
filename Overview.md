# Overview

The Overview is the app's home screen. It shows one tile per page of the app, each summarizing that page's population by usage. Tiles paint from the stored snapshot described under [Team versus personal numbers](#team-versus-personal-numbers), then update in place once fresh numbers arrive.

## Reading a tile

A tile carries the page name, a one-line description, a set of stacked bars, a footer, and a button into the full table.

The bars break the in-scope population into severities and are ordered by count, largest first, so their on-screen order varies:

- **At capacity**: completely maxed out.
- **High usage**: overutilized.
- **Low usage**: underutilized.
- **Normal**: tripped no threshold.
- **At capacity (size limit)**: appears only when such records exist. These are disks at 100% that the High tab's size limit excludes. They are shown for context and are not counted as findings; hovering the bar explains this.

Within a page, the High tab of the table lists at-capacity and high-usage records together. The tile separates them, so the count that has already run out is visible next to the count that is trending toward it.

Each bar shows its label, its count, and its share of the population. Shares are rounded to the nearest whole number. A share that would round to `0%` while records exist reads `<1%` instead, and a share that would round to `100%` without covering the whole population reads `>99%`. Ordinary shares are then nudged by at most one point each so the displayed figures total 100%; `<1%` and `>99%` shares sit outside that adjustment, so a tile carrying several of them can show figures that do not quite add up.

The footer reports the in-scope population and how fresh the snapshot is, for example `340 disks • as of 12m ago`. In scope means every record that passes the scope selection, the tag, operating-system, deployment, and Kubernetes filters, the host and disk name rules, and (for disks) the non-provisioned and no-longer-growing switches. Size and CPU/memory limits live in the Thresholds menu and do **not** narrow this population, so a record a limit excludes is still counted here. The **View disks** or **View hosts** button opens that page's table.

## Tile states

A tile does not always show bars:

- A spinner with **Loading…** while the tile is being computed for the first time. A tile that already has numbers keeps showing them during a refresh.
- **Not computed yet**, whenever no usable snapshot exists: none stored, only one half of the tile recorded, or nothing in scope. Opening the page computes it. The message also points at a **Refresh all** action, which is not present on this screen.
- **Currently unavailable.** for the Kubernetes and Scaling placeholders.

A failed query leaves the previous numbers in place rather than blanking the tile, so a stale tile is possible after an environment or permission problem.

## Freshness and refreshing

There is no manual refresh control on this screen. Refreshes happen on their own:

- On opening the Overview, when any enabled tile's snapshot is older than five minutes. The check covers Compute and Disk together, so one stale tile recomputes both.
- Immediately on any change to scope, timeframe, filters, or thresholds, regardless of snapshot age.

Other settings that change the numbers (the measurement window, **Match the page timeframe for usage stats**, **Data resolution**, and **Host names**) do not trigger a refresh here, and the existing snapshot still counts as fresh for five minutes. Opening the page in question recomputes it.

The **as of** label reports when the counts were recorded, not the period the data covers. A tile whose high and low halves were computed at different times reports the older of the two.

## Toolbar and Settings

Two controls can appear in the toolbar, both off in a default installation:

- **Filters**: present only when **Filter scope** is set to **All pages** in [[Settings]]. It opens the same app-wide filter dialog the pages use, without the per-column value filters and without the High/Low tabs.
- The **scope dropdown**: present only when **Show the scope dropdown** is enabled in [[Settings]].

Thresholds are not editable here; they belong to a page and are edited from it. A **Settings** button sits below the tiles and opens the dialog described in [[Settings]].

Scope, timeframe, filters, and thresholds are shared app-wide, so whatever is set on the Overview carries into a page opened from a **View** button, and vice versa. Since the Overview has no timeframe picker, the timeframe in force is whichever one was last set on a page, or, for a user who has never set one, the published team default, or failing that the last two hours.

## Team versus personal numbers

Tiles blend the shared team snapshot with each user's own numbers, decided per page and per half of the tile. Where a user is still on the team default, the tile shows the shared snapshot that any teammate keeps refreshed; where a user has their own thresholds or filters, the tile shows their own numbers. The two halves of one tile can come from different sources, such as a shared high tally beside a personal low tally, and the **as of** label then reports the older half. Changing **Filter scope** counts as customization, so the Overview then reports personal numbers throughout.

Once the on-open refresh has run and its queries have succeeded, the tiles show the current user's own live numbers. If the refresh is skipped because the snapshot is under five minutes old, or a query fails, the blended snapshot stays on screen.