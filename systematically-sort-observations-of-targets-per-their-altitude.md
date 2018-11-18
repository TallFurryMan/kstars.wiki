If an observation target is currently edited, exit the edition mode by clicking on the "check" icon.

Open the Ekos option, and enable option "Sort Jobs per Altitude and Priority" in the Scheduler tab. When that option is enabled, evaluation of targets will systematically reorder observations. The algorithm computes the altitudes of all observation targets _at the current simulation time it is executed_, reorders them per their computed altitude, then re-evaluates the schedule of all jobs.

The sort algorithm orders altitude from set to rise:
- If target A is setting and target B is rising, then A will be sorted before B.
- If target A is lower than target B, but is setting, then A will be sorted before B.
- If target A is lower than target B, but is rising, then A will be sorted after B.
