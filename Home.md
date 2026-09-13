# Capacity & Utilization

Capacity & Utilization is a Dynatrace AppEngine application that reports on disk and host capacity across a Dynatrace-monitored environment. It surfaces disks that are running out of room or sitting nearly empty, and hosts whose CPU or memory usage suggests they are sized incorrectly for their workload.

## Pages

* **Disk usage and capacity** reports on disks projected to fill, disks that are chronically underused, and disks already at 100%. Each row is one disk on one host, listed with its current fill level, growth rate, projected time to full, size, and IOPS activity.
* **Compute right-sizing** reports on hosts that are candidates to downsize, upsize, or move to a different instance family. Each row is one host. Findings rest on a distribution of CPU and memory readings (average, P95, and others) measured over a window of days rather than a single reading.

## High, low, and normal

Each page reports in three tabs. **High usage** lists resources that are overutilized: filling up, running hot, or already maxed out. **Low usage** lists resources that are underutilized: nearly empty or barely worked. **Normal** lists the remaining in-scope resources, the ones that tripped no threshold at all. The thresholds that separate high from low are configurable, so the meaning of "high" and "low" can be set to fit a given environment.

Every record produces at most one finding, so a resource appears in exactly one tab.

## Personal by default

Filters, thresholds, column layouts, and settings are personal to each user and change nothing for anyone else. An administrator can publish the current configuration as the team default that everyone inherits. See [[Settings]].

## Learn more

- [[Installation and deployment]]
- [[Overview]]
- [[Compute right‐sizing]]
- [[Disk usage and capacity]]
- [[Filtering and scope]]
- [[Columns]]
- [[Settings]]
- [[FAQ]]