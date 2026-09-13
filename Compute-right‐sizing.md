# Compute right-sizing

The compute page reports on how well host CPU and memory sizing matches actual usage. Each row is one host. High usage surfaces hosts running hot, candidates to scale up or out; Low usage surfaces hosts barely used, candidates to downsize or consolidate; Normal lists in-scope hosts that tripped no threshold.

## Usage is measured over a window, not a moment

A single CPU reading says little, so usage is summarized across the **measurement window** (14 days by default, set in [[Settings]]) and reported as a distribution: minimum, average, median, P95, and maximum. P95 is the figure most decisions rest on, because it captures busy periods without being thrown off by one spike the way the maximum can be.

Out of the box a host is flagged when its **average or P95** crosses a threshold: CPU average 70% or P95 85% and memory average 75% or P95 85% for High usage; CPU average 30% or P95 40% and memory average 40% or P95 50% for Low usage, above a 64 GB memory floor. Which statistics participate, and whether one or all of them must cross, is configurable in [[Filtering and scope]].

## Columns

CPU and memory are shown as two grouped sections that match the Columns menu. Inside a group, headers drop the redundant group word, so the memory P95 column reads **P95** under the **Memory** header while the Columns menu and CSV export call it **Mem P95 (%)**.

The default layout, identical on all three tabs, is **Host**, **CPU avg**, **CPU P95**, **vCPUs**, **Mem avg (%)**, **Mem P95 (%)**, **Mem allocated**, with **pCPUs** available but hidden.

- **CPU** carries the full spread (minimum, average, median, P95, maximum), of which average and P95 are shown by default. The others are added from the Columns menu.
- **CPU steal** is the share of time the host was ready to run but the hypervisor gave the physical CPU to something else. High steal points to a noisy neighbour or an oversubscribed physical host, so it is treated as a high-usage signal only. It is captured as a single P95 figure, not a spread, and is not part of the layout at all: it is added with **Add column**, choosing **Metric** and then **CPU steal**.
- **vCPUs** are the logical cores the host sees and **pCPUs** the physical cores.
- **Memory** is tracked twice per statistic, once as a percentage of total and once in bytes, so a column such as "Mem avg" exists in both forms. The average and P95 percentages are shown by default; every other percentage, and all the byte figures, are added from the Columns menu. Only the percentage figures can be used as thresholds.
- **Mem allocated** is the host's total memory.

Percentages are rounded to the nearest whole number. `0%` and `100%` appear only for a genuinely idle or genuinely saturated reading; a value that would round to either without reaching it reads `<1%` or `>99%`. A column with no data reads as a dash, which is distinct from a real zero.

## Timeframe versus the measurement window

The timeframe picker above the table decides which hosts are visible: a host must have reported within it to appear, and, while **Match the page timeframe for usage stats** is off, also within the measurement window, whichever is shorter. The measurement window decides how far back the statistics are measured. They are separate on purpose, so a view can be limited to recently active hosts while their sizing is judged on longer behaviour. The switch in [[Settings]] ties the two together; with it off, the default, they stay independent.

A host that has stopped reporting but still falls inside both windows appears subdued, with an **offline** badge and the duration it has been dark; its figures are as old as its last reading. A host dark longer than the page timeframe does not appear at all, even when it did report inside the measurement window.

## A maxed-out host is not guaranteed to appear

A host whose CPU or memory P95 reaches 100% is reported as at capacity, ranks above ordinary high usage, and ignores the any/all match mode, but only if an enabled CPU or memory condition catches it first, and only if the host falls inside the High usage tab's CPU and memory limits. Turning the High usage CPU and memory filters off, or setting a limit the host falls outside of, keeps a saturated host off the list with no trace. This differs from disks, where reaching 100% surfaces regardless of thresholds and limits.

## One host, two metrics

CPU and memory are judged independently and the row takes the more severe of the two outcomes, so a host that is high on CPU and low on memory appears in High usage. The row's title names the more severe reason only. Cell highlighting shows which of the two metrics drove the finding rather than which individual statistic crossed, so every CPU cell on a CPU-driven finding is highlighted. When the match mode is set to **Matches all conditions**, a high finding that only one metric supports is discarded, and a low finding on the other metric can then be what surfaces, so a host with high CPU can legitimately appear in Low usage under that mode.

## Examples

For over-provisioned hosts, Low usage already flags hosts whose CPU and memory sit low. Switching the match mode to **Matches all conditions** requires both CPU and memory to be under threshold, which narrows the list to the safest downsizing candidates. Adding a vCPU limit drops small hosts where the saving is not worth the change.

For noisy-neighbour problems, adding the **CPU steal** column and sorting by it surfaces hosts waiting on CPU they cannot get. That usually indicates the underlying physical host is oversubscribed rather than the workload being too large, which is a placement issue rather than a sizing one.