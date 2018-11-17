If an observation target is currently edited, exit the edition mode by clicking on the "check" icon.

Open the Ekos option, and disable option "Sort Jobs per Altitude and Priority" in the Scheduler tab.

Select an observation target by clicking on its line in the job table. That line is highlighted as a result, and the state of icons "up" and "down" above the job table comply with the following rules:
- If the selected job is the first of the list, the "up" icon is disabled.
- If the selected job is the last of the list, the "down" icon is disabled.
- If the selected job is the only one in the list, the "up" and "down" icons are disabled.
- In other situations both "up" and "down" icons are enabled.

Clicking the enabled "up" button will swap the selected job with its previous sibling. Clicking the enabled "down" button will swap the selected job with its following sibling.

The schedule of the observation targets following and including the swapped jobs will re-evaluate automatically after the operation.

**Known bug:** The selection highlight in the job table sometimes disappears, and from the point of view of the end-user, the "up" and "down" are affecting an indeterminate observation target. Explicitly selecting the observation target before using the movement icons works around this issue, but is not user-friendly.
