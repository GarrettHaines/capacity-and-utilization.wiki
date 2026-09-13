# Columns

Each table opens with a default set of columns. They can be reordered, hidden, and supplemented with custom columns from the **Columns** button in the table footer, between **Export** and **Settings**.

## The Columns menu

The dialog is titled **Columns** and opens on the tab currently in view. Its own **High usage / Low usage / Normal** tabs switch which layout is being edited, and switching them also flips the table behind the dialog. Changes are saved with **Save**; switching tabs inside the dialog commits the tab being left.

Rows are dragged by the handle on the left to reorder, and the eye icon at the right of each row hides or shows that column. A hidden row appears subdued in the list.

The layout is per tab. High usage, Low usage, and Normal each keep their own column order, their own hidden set, and their own custom columns, so a change to one leaves the others alone unless a custom column is explicitly copied across.

Built-in columns can be hidden but not removed; only custom columns carry a remove button. **Reset to defaults**, at the bottom of the dialog, restores that page's layout on all three tabs at once (order, hidden columns, and custom columns) and applies immediately without **Save**. Where an administrator has published a team default layout, the reset returns to that rather than to the built-in layout.

On the compute page, CPU and memory columns sit in sections that match the table. A section header drags the whole block; a row inside it reorders within the block. A column cannot be dragged out of its section, and a new CPU or memory column joins the matching one automatically.

## Custom columns

**Add column** opens an inline form. A column draws either on a metric the app has already computed or on a Dynatrace tag value.

### Metric columns

A metric column costs no extra query and no load time, since it displays a value already computed for the finding. This is how statistics that are not shown by default are surfaced, such as median CPU next to P95, or write IOPS specifically.

The disk page offers **IOPS**, **Read IOPS**, and **Write IOPS**; the compute page offers **CPU**, **Memory**, and **CPU steal**. Except for CPU steal, which is a single figure, each is paired with a **Statistic**: **Minimum**, **Average**, **Median**, **95th percentile**, or **Maximum**, preselected at the 95th percentile. Memory adds a **Show as a percentage of total (%)** switch, off by default, so a memory column shows bytes unless the switch is turned on.

### Tag columns

A tag column pulls a Dynatrace tag value onto each row. Its useful feature is a fallback chain: up to six tag keys can be listed in order, and the column shows the first that has a real value. If hosts are tagged `owner` in some teams and `team-owner` in others, listing both resolves each row to whichever it has.

Two further controls refine the result. Each key in the chain has its own optional regular expression, which extracts part of the value. The tag key and its colon are already stripped before the pattern runs, so a pattern matches against the value alone: for a value such as `prod-us-east`, a capture group can pull out just `prod`. The first capture group is used, or the whole match if the pattern has no group; a pattern that does not match moves the chain on to the next key, leaving the cell empty if nothing matches, and an invalid pattern is ignored. **Value case** forces the result to **Uppercase** or **Lowercase** for consistency, or leaves it **As-is**, the default. A tag that is missing, empty, or set to a placeholder such as `null` is skipped and the chain moves on.

### Where a new column lands

A new column always lands on the tab it was added from, and **Add this column to** decides whether it is copied elsewhere: **All pages**, **All tabs on this page**, or **This tab only**. The choice is preselected from the **Filter scope** setting in [[Settings]], so the shipped default preselects **All tabs on this page**. The wider reaches suit tag columns: metrics are page-specific, so a compute metric copied onto the disk page shows a dash on every row.

Any reach wider than the current tab drops an independent copy into each target, so editing or removing one copy later does not affect the others. A target that already has a column on the same source is skipped. The reach control appears only when adding; an existing column cannot be re-broadcast.

Tag columns pointing at the same tag key do share a name: choosing a key auto-fills the label another column already uses for it, and saving pushes the current tab's tag-column names onto the other columns on that key. How far that reaches is also governed by **Filter scope**.

### Editing and removing

The pencil icon on a custom column reopens the same form with everything editable: source, statistic, tag chain, regular expressions, case, and label. The trash icon removes it from that tab. Neither edits nor removals propagate to copies made earlier on other tabs; only tag-column names stay in step.

## Working with the table

Column headers sort. No sort arrow is set when a table opens, so the first click on a header sorts rather than reverses. Disk rows arrive ordered by fill level descending, or by projected time to full when a time-till-full condition is active and no percentage condition is; compute rows arrive in the order the query returned them. Changing the layout restores that arrival order, and so does switching tabs when the two tabs show different columns. With the default layouts they do not, so a sort carries across a tab switch.

The last cell of each row holds an information button that opens a details dialog for that record, titled with the finding's reason. It repeats the host, mount path, operating system, and deployment, and adds the full evidence behind the finding: for compute, the CPU and memory spread with core counts; for disks, the filesystem type, fill percentage, growth rate, projected time to full, and IOPS figures.

Host names link into the Dynatrace host view, and on the disk page a mount path links to that disk's detail drawer when the disk entity is known.

A row for a host that has stopped reporting is subdued and badged **offline**, with how long it has been dark. The finding still counts. The other subdued rows are the at-capacity disks a size limit holds out, badged **size limit**.

The table scrolls rather than paginating, and column widths are fitted to the data rather than being adjustable.

## Empty cells

A dash means there is no data for that value, not zero. A disk that never reported IOPS shows a dash rather than `0`, which keeps "no reading" distinct from "genuinely zero". In metric columns the dash is subdued.

## Export

**Export** in the table footer writes a CSV named for the page, tab, and date, such as `disk-high-2026-08-05.csv`. The file mirrors what is on screen: the current tab's visible rows, including any narrowing by the search box, and the visible columns in their current order, minus anything hidden. Column headings use the full labels from the Columns menu, so a compute export reads `Mem P95 (%)` where the table shows `P95` under the Memory group. Filtering and arranging the table first is what shapes the file.