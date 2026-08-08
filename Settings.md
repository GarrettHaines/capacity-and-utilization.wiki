# Settings

The **Settings** dialog holds the app-wide options that are not tied to a filter or a threshold. It opens from the gear button in the table footer on any page, or from below the tiles on the [[Overview]].

## Personal versus shared settings

Almost everything configurable (filters, thresholds, column layouts, and the options below) is stored as a personal override tied to the signed-in user and changes only that person's view. Two people can look at the same disks with entirely different thresholds without affecting each other.

Beneath the personal layer sits a team default, a shared baseline everyone inherits. A new user starts from it. Any field left untouched keeps tracking it, so a later change to the team default flows through for fields a user has not customized, while anything a user has set stays theirs. Setting a field back to its team-default value drops it from the personal overrides automatically, so overrides do not accumulate.

Two details are worth knowing:

- **Lists are stored whole.** Editing one entry in a list, such as a host or disk name rule, a tag selection, or a column order, stores the entire list as a personal override, which detaches it from later team-default changes to that same list, including entries never touched.
- **Personal overrides live in the browser.** They are not carried to another browser, profile, or machine, and clearing site data returns that browser to the team default. The team default itself is stored in Dynatrace and is shared.

### Publishing a team default

For users with permission to write this app's settings objects at environment scope, the dialog shows **Save current setup as team default**, which makes the current scope, timeframe, host filter, columns, thresholds, and settings the shared baseline everyone inherits. It also clears the publisher's own personal overrides, since their view becomes the new baseline. A matching **Reset saved team default** puts the team back on the app's built-in defaults; it asks for a second click to confirm. These two are the only actions in the app that change what other people inherit.

Where the environment refuses the write, the dialog says so. The published configuration is kept for the publisher alone, teammates stay on the previous baseline, and a message appears under the buttons. Reset failures are reported the same way.

Both buttons appear only for users with that permission; everyone else sees a note that the team default is managed by admins. A regular user can still change every part of their own view. When a team default exists, the dialog names who set it and when.

## The settings

**Measurement window → Days.** How far back the numbers are measured, for both the disk fill trend (**Full in** and **Daily Δ%**) and the usage statistics (CPU, memory, and disk IOPS). The default is 14 days. The page timeframe still decides which hosts are visible; this decides how far back their numbers are measured. A longer window suits slow-moving disks, where a two-week trend reads as noise. The field accepts anything while it is being typed and is corrected on **Save**: a fraction is rounded, a figure outside 1 to 365 is clamped into that range, and a blank, zero, or negative entry reverts to 14.

**Match the page timeframe for usage stats.** Off by default. When on, the usage statistics cover exactly the page timeframe instead of the fixed number of days above. The disk fill trend is unaffected and always uses the measurement window, since a projection needs a stable baseline.

**Host names.** **Display name**, the Dynatrace entity name, or **Detected name**, the name the OneAgent detected on the host. The default is **Display name**. This also decides which name host name rules match against.

**Filter scope.** How widely the Filters menu applies: **All pages** uses one filter everywhere and adds a Filters button to the Overview; **Per page**, the default, shares one filter across a page's High, Low, and Normal tabs while keeping pages independent; **Per tab** gives the High and Low tabs a filter each, with Normal reusing whichever of the two was last selected. This setting also preselects the reach offered when a tag column is added, and decides how far a shared tag-column name reaches. Changing it means the Overview reports personal rather than shared numbers.

**Data resolution.** **Balanced** by default, with **High** and **Fast** alternatives. This trades accuracy for speed on live queries: a lower resolution samples each window into fewer, coarser buckets, so a refresh scans less data and returns faster. The cost is peak fidelity: since each bucket is an average, P95 and maximum read lower and brief spikes can be missed, which matters most on the High tab. **Fast** helps most in large environments where refreshes feel slow. This affects live refreshes only, not results already stored.

**Show fields of hidden columns in the filter.** Off by default, meaning hiding a column on a tab also hides its threshold field on that tab, so the Thresholds menu shows only what is on screen. Turning it on shows a field for every column regardless of layout.

**Show the scope dropdown.** Off by default, so every report covers all hosts. Turning it on adds the toolbar dropdown that narrows findings to a management zone or segment.

**Hide hosts that are currently offline.** Off by default: a host that is not currently reporting still appears, subdued and badged **offline** with how long it has been dark. Turning it on removes offline hosts from the tables entirely. A host counts as offline after fifteen minutes without data. The subdued styling itself is not configurable.

The eight options above are draft state and take effect on **Save**.

## Resets

Two reset buttons sit at the bottom of the dialog. **Reset settings to defaults** clears just the options above and returns them to the team default. **Reset all to defaults** clears every personal override across the app (filters, thresholds, columns, and settings) and returns scope, timeframe, and the host filter to the team default; it asks for a second click to confirm and then closes the dialog.

Both resets apply immediately rather than on **Save**, and **Cancel** does not undo them.

Narrower resets exist where only one thing should change: the Columns menu resets one page's column layouts, and the Thresholds menu resets one page's thresholds. Both are described in [[Columns]] and [[Filtering and scope]].