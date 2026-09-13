# Disk usage and capacity

The disk page reports on disks worth attention: those about to fill, those sitting nearly empty, and those already at 100%. Each row is a single disk on a single host.

## High, low, and normal

A **High usage / Low usage / Normal** toggle sits at the left of the toolbar above the table. High usage lists disks that are full or filling toward it, Low usage lists disks that are underused and could be reclaimed or shrunk, and Normal lists in-scope disks that tripped no threshold at all. Each tab keeps its own column layout. High usage and Low usage keep independent thresholds and can be tuned separately; Normal has no thresholds of its own, since it is simply what neither the high nor the low thresholds caught.

A disk already at 100% that the High usage tab's size limit excludes still appears in High usage, subdued and badged **size limit**. It is shown for context only and is left out of the tab count and the flagged totals, so the three tabs can add up to less than the in-scope population. On the Overview it gets its own **At capacity (size limit)** bar.

## Columns

The default layout is **Host**, **Disk**, **Filesystem**, **Used %**, **Used**, **Allocated**, **Avg IOPS**, **Daily Δ%**, **Full in**, with **Daily Δ** available but hidden. Adding, hiding, and reordering are described in [[Columns]].

- **Filesystem**: the filesystem type the disk is formatted with, such as `ext4`, `xfs`, or `NTFS`, read from the disk entity rather than from a metric. Older OneAgents do not report it, so a dash here means the type is unknown rather than absent.
- **Used %**: the current fill level, from the most recent reading inside the page timeframe. Values are rounded to the nearest whole number, with `0%` and `100%` reserved for genuinely empty and genuinely full disks: a disk holding a trace of data reads `<1%`, and a disk just short of full reads `>99%`.
- **Used**: space consumed.
- **Allocated**: the disk's total size. When the monitored data does not report available space, this figure is estimated from the used bytes and the fill percentage; it reads as a dash when it cannot be derived at all.
- **Avg IOPS**: the average of read plus write operations per second, measured over the measurement window rather than the page timeframe, unless **Match the page timeframe for usage stats** is turned on in [[Settings]], which makes it follow the timeframe instead.
- **Daily Δ%**: percentage points of fill added per day, taken from a trend line fitted over the measurement window. Positive values are growing, negative values shrinking. A disk with too little history to fit a trend also reads `0.00%`, so a flat reading means either "not moving" or "not enough data yet".
- **Full in**: the projected time until 100%. A disk already there reads `0d`, and the rest read `<1d`, a day count such as `37d`, or a year count such as `3y`. **`99y+`** means there is no meaningful fill date, either because the disk is flat or shrinking or because the projection runs past a 99-year cap.
- **Daily Δ** (hidden by default): the same growth trend expressed in bytes per day.

## How "Full in" is calculated

The projection uses the **measurement window** set in [[Settings]] (14 days by default), not the page timeframe. Sizes are read from the timeframe, but the slope comes from the fixed window, so a two-hour view cannot let one noisy sample swing the estimate. The figure is the remaining headroom divided by the daily growth rate. Changing the timeframe picker therefore does not move **Full in**; changing the measurement window does. The one exception is a disk the trend measurement missed, whose slope falls back to the samples inside the timeframe.

A longer window lets slow but real growth register instead of reading `99y+`. A shorter window lets recent bursts dominate and makes more disks read as flat.

## Excluding disks that are no longer growing

**Exclude disks that are no longer growing**, under **Other filters** in the Filters menu, drops any disk whose fill trend over the measurement window is flat or declining, regardless of how full it currently is. It removes those disks from scope entirely (from High usage, Low usage, and Normal alike, and from the in-scope count), and it is the one setting that can suppress a disk sitting at 100%.

The common case is a disk that is full on purpose and holds steady, such as a backup or archive volume that is no longer written to. Left alone it reports as at capacity even though it is behaving as intended. Turning this on removes disks like that while keeping disks that have recently filled or are actively filling. Because it tests the trend rather than the level, it is not limited to disks at exactly 100%. A brand-new disk with too little history to fit a trend is treated as unknown, not stagnant, so it is kept.

## IOPS detail

Fifteen IOPS statistics are computed for every disk: minimum, average, median, P95, and maximum, each for reads, writes, and the two combined. Only **Avg IOPS** (combined) is shown by default; the rest are added as metric columns from the Columns menu.

Adding the column is also what makes a statistic available as a threshold. The Thresholds menu offers an IOPS field per IOPS column present in the layout, so filtering on P95 write IOPS means adding that column first.

## What is excluded automatically

Some disks never reach the table:

- **OneAgent bind mounts** whose path ends in `oneagent-bin/mount` are always dropped. They mirror storage already listed elsewhere and there is no opt-in.
- **Pseudo and platform-managed filesystems** are hidden unless **Include non-provisioned filesystems** is turned on in the Filters menu. The paths dropped are `/dbfs`, anything ending in `oneagent-bin`, anything under `/var/lib/kubelet/`, `/var/lib/docker/`, `/var/lib/containers/`, or `/snap/`, and any path containing `kubernetes.io~`. These are container, Kubernetes, and packaging mounts rather than provisioned storage anyone sizes.
- **Disks with no reading inside the page timeframe.** A host that has been offline longer than the timeframe does not appear at all.
- Anything caught by the **disk name rules** or **host name rules** in the Filters menu.

A host that has stopped reporting but still has a reading inside the timeframe does appear, subdued, with an **offline** badge and the duration it has been dark. Its figures are as old as its last reading.

## Examples

**By time till full** is already on for High usage at 120 days. Lowering it to 30 days adds disks whose trend puts them at 100% within a month; seeing only those means turning **By % used** off or switching the tab to **Matches all conditions**, since the default combines the two with **Matches any condition**. Sorting by **Full in** descending, the direction that lists `0d` first, brings the most urgent to the top. Filter and threshold details are in [[Filtering and scope]].

Out of the box, Low usage reports disks at or below 50% used **and** with a projected runway of ten years or more, limited to disks of at least 250 GB. Raising that size floor (to 500 GB, say) turns the list into large disks barely in use, which is where reclaiming space pays off.