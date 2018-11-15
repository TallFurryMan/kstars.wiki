If the scheduler job to modify was created previously, double-click its line in the job table to enter edit mode. If the job is being created, the constraint can be set immediately.

Enable the "Minimum Altitude" constraint and specify a minimum altitude the target should be visible at from the KStars geographic location before starting the observation. The constraint is enabled by default with a value of 15 degrees.

Targets will be then scheduled in the interval between the moment they rise higher than the minimum altitude, to the moment they set lower that the minimum altitude plus 3 degrees. The altitude cutoff is there to avoid the situation where a scheduler job execution is started and aborted after a few minutes because its preparation steps delayed the imaging.

**Known bug:** You can set any altitude in [15,90] in the UI. If you disable the constraint, the minimum value of 0 degrees is enforced. Although the code managing the constraint will only enforce the numerical limit when its value is higher than -90 degrees, the UI will not allow an minimum altitude lower than 15 degrees, and the scheduler code will not allow a target to be lower than 0 degrees for observation.

**Known bug:** The altitude cutoff value considered when the target sets cannot be customized.