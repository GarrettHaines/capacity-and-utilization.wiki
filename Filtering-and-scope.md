# Filtering and scope

Narrowing results happens in three places. The toolbar sets which hosts and which period are in play. The **Filters** menu sets what is in scope: the population the app evaluates. The **Thresholds** menu sets what counts as high or low usage within that population. This page covers all three.

One point applies throughout: these controls change one person's own view. A threshold or filter change is saved as a personal override and does not affect what teammates see. The exceptions are the two admin actions that publish or clear the team default, described in [[Settings]].

## The toolbar

Above the table, in order:

- **High usage / Low usage / Normal** selects which tab the table shows. Each tab keeps its own column layout; High usage and Low usage keep independent thresholds.
- **Search findings** narrows the visible rows, and a CSV export, by host name, entity ID, mount path, or finding title. It does not change the count in the footer.
- **Thresholds** opens the threshold dialog for this page, titled after the page, for example `Disk usage and capacity thresholds`.
- **Filters** opens the scope dialog, titled `Filters`.
- The **scope dropdown**, present only when **Show the scope dropdown** is enabled in [[Settings]]. It offers **All hosts** or a specific management zone or segment, matching how scope works elsewhere in Dynatrace. While it is hidden, every report covers all hosts.
- The **timeframe** picker, the standard Dynatrace control, defaulting to the last two hours. The timeframe decides which hosts and disks have reported recently enough to appear. It does not control the measurement window, which is set in [[Settings]].
- A **refresh** button, shown as an icon only, which re-runs the current view.

The footer below the table reports how many records the current tab holds out of the in-scope population, for example `24 of 345 in-scope disks`.

## Filters versus Thresholds

**Filters** decide what is in scope: the population worth evaluating at all. **Thresholds** decide what counts as high or low usage within it, and always apply to the page and tab in front of them.

The practical consequence is that size and CPU/memory limits sit in the Thresholds menu, so a record a limit excludes still counts as in scope; it is simply not flagged. That is why the in-scope figure in the footer is the same on High usage and Low usage even though the two tabs can carry different limits.

How widely a filter reaches is set by **Filter scope** in [[Settings]]. The default, **Per page**, shares one filter across a page's High usage, Low usage, and Normal tabs while keeping pages independent. **All pages** uses one filter everywhere and adds a **Filters** button to the Overview. **Per tab** gives each tab its own filter. Changing high thresholds never affects low thresholds, and vice versa.

The Overview has no Thresholds button, since thresholds belong to a page.

## The Filters menu

Nothing in this dialog takes effect until **Save**. Sections appear in this order, and sections that do not apply are omitted:

A summary line near the top reports how many records the current filters include out of the environment total.

**Columns** appears only when the page shows at least one tag-backed custom column. It offers a value picker per column, labelled by column name, and is the quickest way to narrow on a tag already on display. A column value filter applies wherever its column is shown on that page, on any of its three tabs, and is ignored on pages that hide or drop the column, so one shared filter can narrow one report without touching another. A tag can be filtered here or in **Tags**, not both: selecting the same tag key under Tags claims it, and the column's picker becomes unavailable, with a note, until the tag filter is removed. See [[Columns]].

**Host name rules** and, on the disk page, **Disk name rules** include or exclude records by name. Each rule has an action (**Exclude** or **Include only**), a match mode (**Equals**, **Contains**, **Starts with**, **Ends with**), and a pattern; matching is case-insensitive and an empty pattern never matches. New rules start as **Exclude** / **Contains**. Excludes always win, so anything matching an exclude rule is dropped. If any **Include only** rule exists, a record must match at least one of them to appear. With no rules, everything passes. This supports patterns such as excluding anything containing `test`, or including only hosts starting with `prod-`. Host name rules match the name as displayed, which depends on the **Host names** setting.

**Tags** narrows results by Dynatrace host tags. Tags are added one key at a time, and each key gets a value picker. Within one key the selected values are OR'd, so a record matches if it carries any of them; across different keys they are AND'd, so a record must match every key added. Leaving a key on **All values** does not filter on it. There is no include/exclude switch on a tag; excluding by tag is not available here.

**Operating system** and **Deployment** filter by OS and by where the host runs. Each has an **Include only selected** / **Exclude selected** toggle, set to include by default, and selecting nothing leaves it ungated. Operating system offers Linux, Windows, AIX, Solaris, z/OS, and Other / Unknown. Deployment covers cloud providers and on-premises only: Microsoft Azure, AWS (EC2), Google Cloud, OpenStack, Oracle Cloud, IBM Cloud, and On-prem / Other.

**Kubernetes** is a separate section, because it is detected from the host's software stack rather than its cloud provider. It offers **Include** (no filtering), **Include only**, or **Exclude**.

**Other filters** appears on the disk page and the Overview, and holds two disk scope options: **Include non-provisioned filesystems**, off by default so pseudo and platform-managed mounts stay hidden, and **Exclude disks that are no longer growing**, also off by default, which drops disks whose fill trend over the measurement window is flat or declining from scope entirely, on every tab. Both are described in [[Disk usage and capacity]].

## The Thresholds menu

A **High usage** / **Low usage** toggle at the top of the dialog chooses which tab is being edited; the two are configured independently, and flipping the toggle also flips the table behind the dialog.

### Disk conditions

Four conditions are available per tab: **By % used**, **By time till full**, **By IOPS** (one threshold per visible IOPS column), and **By daily change**. The comparison direction follows the tab: at or above on High usage, at or below on Low usage.

Out of the box:

| Tab | Conditions enabled | Combined by |
| --- | --- | --- |
| High usage | % used at or above `90`, time till full at or under `120 days` | Matches any condition |
| Low usage | % used at or below `50`, time till full at or above `10 years` | Matches all conditions |

IOPS and daily change are off on both tabs. Because the percentage compared against is the rounded whole number, a disk at 89.5% trips a threshold of 90, and a High usage threshold of exactly 100 can never fire, since a disk that full is reported as at capacity instead.

### Compute conditions

Two conditions are available: **CPU** and **Memory**, each with a per-statistic threshold (**Min**, **Avg**, **Median**, **P95**, **Max**). CPU adds **CPU steal at or above (%)** on the High usage tab only; steal is never evaluated on Low usage.

Out of the box, CPU and Memory are both enabled with **Avg** and **P95** thresholds on both tabs, combined with **Matches any condition**: High usage uses CPU 70 / 85 and memory 75 / 85, and Low usage uses CPU 30 / 40 and memory 40 / 50. Min, Median, Max, and steal are off.

### Match modes

When more than one condition block is shown, a toggle offers **Matches any condition** (a finding trips when any one condition is met) or **Matches all conditions** (every enabled condition must be met). The same toggle appears inside the IOPS, CPU, and Memory blocks when a block carries more than one field, and in the compute limits section.

Two behaviours are worth knowing under **Matches all conditions**. A condition with no data to test still counts, so an enabled IOPS threshold can prevent a disk that never reported IOPS from being flagged at all. And on compute, a high finding that only one metric supports is discarded, which can let a low finding on the other metric surface instead.

### At capacity

A disk at 100% used is reported in High usage regardless of these conditions and of the match mode, since running out of space is always worth surfacing. Only **Exclude disks that are no longer growing** can suppress it; the High usage size limit only subdues the row and badges it **size limit**.

A host at 100% P95 also outranks ordinary high usage and ignores the match mode, but it surfaces only when an enabled CPU or memory condition catches it and the host falls inside the High usage tab's limits. Turning those filters off can keep a saturated host off the list entirely.

Either way, a resource outside the scope set by the Filters menu is never reported.

### Size and CPU/memory limits

The bottom of the dialog holds **Size limits** on the disk page and **CPU & memory limits** on compute. These gate which records can be flagged, per tab, so High usage and Low usage are independent. Disks are limited by size; hosts by physical cores, logical cores, and memory. The common use is excluding records too small to matter: only disks above 500 GB, say, or only hosts with 8 or more vCPUs. When more than one compute limit group is shown, an any/all toggle decides whether a host must satisfy all of them or just one; the default is all.

Two limits are on by default: a **250 GB minimum size** on disk Low usage, so a nearly-empty small disk does not count as reclaimable capacity, and a **64 GB minimum memory** on compute Low usage. Limits are compared in the decimal units the tables display, so a 250 GB floor means exactly the 250 GB shown in the **Allocated** column. A record whose size or core count is unknown is never excluded by a limit.

Unlike the Filters menu, a limit narrows only what is flagged, not the in-scope count.

## Which fields appear

The Thresholds menu shows fields only for columns currently visible on that tab. Hiding the CPU maximum column, for example, also removes its threshold field, on the principle that a hidden metric should not be a threshold option. Since Min, Median, Max, and CPU steal are not part of the default compute layout, only the average and P95 fields appear until those columns are added, and because pCPUs is hidden by default, the physical-core limit is absent from **CPU & memory limits** until that column is shown. Filtering on a statistic therefore starts with adding its column.

## Resetting

**Reset to defaults** at the bottom of the Thresholds menu clears this page's threshold and limit overrides on both tabs and returns to the team default. It applies immediately, without **Save**.

App-wide filters are cleared instead from [[Settings]] with **Reset all to defaults**, which clears every personal override across the app.