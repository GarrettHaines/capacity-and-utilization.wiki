# Frequently asked questions

**Does changing a filter affect the whole team?**
No. Filters, thresholds, column layouts, and settings are personal to each user. The only actions that affect other people are **Save current setup as team default** and **Reset saved team default**, both of which appear only for users with permission. See [[Settings]].

**Why did personal settings not carry over to another computer?**
Personal overrides are stored in the browser, so they do not follow a user to another browser, profile, or machine, and clearing site data returns that browser to the team default. Only the team default is stored in Dynatrace and shared.

**Why is a disk or host missing from the results?**
Usually one of a few reasons: it reported nothing inside the selected timeframe (a host offline longer than the timeframe drops out); an active filter excludes it; or, for disks, it is a pseudo or platform-managed filesystem, which the app hides by default. Widening the timeframe, reviewing the Filters menu, and turning on **Include non-provisioned filesystems** address those cases in turn. On the compute page, a host must also have reported inside the measurement window when that window is shorter than the timeframe.

**Why is there no dropdown for management zones?**
The scope dropdown is hidden by default, so reports cover all hosts. **Show the scope dropdown** in [[Settings]] adds it to the toolbar.

**What does a dash in a cell mean?**
That there is no data for that value, as opposed to a real zero. A disk that never reported IOPS shows a dash; `0` is reserved for a disk that is genuinely idle.

**Why does a value show `<1%` or `>99%` instead of `0%` or `100%`?**
This applies to every percentage in the tables: disk fill, CPU, and memory. `0%` is reserved for a genuinely empty or idle reading and `100%` for a genuinely full or saturated one. A value that would round to either without reaching it reads `<1%` or `>99%` instead: 0.3% reads `<1%` and 99.6% reads `>99%`, so a near-extreme is never mistaken for the real thing. Values that round to an ordinary figure show it directly, so 0.5% reads `1%` and 99.4% reads `99%`. The details dialog carries one decimal place, so the same readings appear there as `0.3%` and `99.6%`, and its near-extreme forms are `<0.1%` and `>99.9%`.

**Why does "Full in" say `99y+`?**
Because there is no meaningful fill date. Either the disk is flat or shrinking, or its projected runway is longer than the 99-year cap the column uses. A brand-new disk with too little history to fit a trend reads the same way. A disk already at 100% shows `0d` instead.

**Changing the timeframe did not move the "Full in" values. Why?**
By design. The growth projection uses the measurement window (14 days by default), not the page timeframe, so the estimate stays stable. The window is set in [[Settings]].

**What is the difference between the timeframe and the measurement window?**
The timeframe decides which hosts and disks are recent enough to appear. The measurement window decides how far back their statistics (CPU and memory percentiles, IOPS, and the disk fill trend) are measured. They are separate so a view can be limited to recently active resources while still judging them on longer behaviour. **Match the page timeframe for usage stats** ties them together for the usage statistics, though never for the fill trend. See [[Settings]].

**Why is a row subdued in the table?**
Most often because the host has not reported for more than fifteen minutes. The finding still shows and still counts; the subdued styling and the **offline** badge flag that the host is dark, and its figures are as old as its last reading. The styling is not configurable; **Hide hosts that are currently offline** in [[Settings]] removes such hosts entirely. Rows are also subdued for the at-capacity disks a size limit holds out, which carry a **size limit** badge instead.

**A disk is at 100%, or a host is maxed out. Where does it appear?**
In the High usage tab, alongside everything else overutilized. A full disk (100% used, reading `0d` under **Full in**) always appears, whatever the thresholds say. A maxed-out host is not guaranteed: it surfaces only when an enabled CPU or memory condition catches it and the host falls inside the High usage tab's limits, so turning those filters off can leave it out with no trace. Both still have to be in scope: a resource excluded by the tag, operating system, deployment, Kubernetes, or name filters is left out here too, and for disks the **Exclude disks that are no longer growing** option removes even a disk at 100%. The Overview counts at-capacity records separately, so the number that has already run out is visible.

**Why do the High usage, Low usage, and Normal counts add up to less than the in-scope figure?**
Because of disks at 100% that the High usage tab's size limit excludes. They are shown in High usage for context, subdued and badged **size limit**, but are left out of every count except the in-scope population. On the Overview they get their own **At capacity (size limit)** bar.

**What does "Normal" mean?**
Everything in scope that produced no finding: usage sits within range, neither high nor low. The Normal tab lists those records, and the Overview shows them as a bar. Normal has no thresholds of its own; it is everything the High usage and Low usage configurations both left alone. Selecting it does not re-query, so its list reflects the last set of results the page loaded.

**Why do the Overview tiles read "as of 3d ago", and how are they refreshed?**
Tiles paint from the most recent stored snapshot, and the timestamp reports when those counts were recorded. The Overview refreshes itself when it opens if any tile's snapshot is older than five minutes, and immediately whenever scope, timeframe, filters, or thresholds change. There is no manual refresh button on that screen; opening a page recomputes it. When a tile's high and low halves were computed at different times, the label reports the older of the two. See [[Overview]].

**Why are Kubernetes and Scaling unavailable?**
They are placeholders for future work, so their navigation entries do not open. Only Compute and Disk are active.

**How can the data go into a spreadsheet?**
**Export** in the table footer writes a CSV mirroring the current tab, columns, order, and search. Arranging and filtering the table first shapes the file. See [[Columns]].

**How is a statistic that is not in the table shown, such as median CPU or write IOPS?**
Add it as a custom metric column from the Columns menu. It reuses a value the app has already computed, so it costs no extra query. See [[Columns]].

**How is the host or disk opened in Dynatrace itself?**
Host names link to the Dynatrace host view, and on the disk page a mount path links to that disk's detail drawer when the disk entity is known.