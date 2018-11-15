Open Ekos options, Scheduler tab, enable option "Remember Job Progress".

When the option "Remember Job Progress" is enabled, Scheduler examines each capture sequence of each scheduler job, and enumerates the capture frames stored at the disk location specified by the capture sequence. Scheduler then determines the amount of frames remaining to be captured, and the required imaging time.

**Known bug:** after changing Ekos options, scheduler jobs need to be re-evaluated manually. No UI signal manages this automatically yet.

**Known bug:** Scheduler uses the path of the file the captured frame was stored into, and relies on the automated path generation by the Capture module. Some files in the storage may be mistakenly considered as frames produced by the sequence job if they are located in the folder that sequence job is pointing to. Noticeably, DSS text files will be considered frames.