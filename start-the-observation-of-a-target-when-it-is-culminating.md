If the scheduler job to modify was created previously, double-click its line in the job table to enter edit mode. If the job is being created, the constraint can be set immediately.

Change the startup conditions to the "Culmination" constraint, and specify a positive or negative offset in minutes to the culmination time of the target from the KStars geographic location before starting the observation. The startup constraint is set to "as soon as possible" by default. The date and time is local to the KStars geographic position.

Target will then be scheduled to start at the next culmination date and time, adjusted by the specified offset.

**Known bug:** Because the culmination calculation has a certain level of incertitude, it may happen that the schedule is not stable when evaluated at different date and time values: when re-evaluated later, the job will be found starting after the effective adjusted culmination, and pushed to the next day as jobs cannot be scheduled sooner than they are currently during an evaluation. To resolve this situation, increase the lead time in the Ekos options to relax the precision of the job startup time.