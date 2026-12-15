# LabQuiet · offline portfolio edition

[Try the demo](https://estona815.github.io/labquiet/) or download index.html and open it locally. No install or account is needed.

**Which hour should a class of 23 try?** Select Friday at 09:00. The six-week synthetic example estimates 25.8 open seats and shows a cautious estimate of 23. That is a planning estimate, without a reservation or live occupancy feed.

On 60 synthetic held-out observations, mean absolute errors were 3.27 seats for an hour-only mean, 1.79 for LabQuiet and 1.48 for a plain weekday/hour mean. I would use the simpler weekday/hour model as a baseline before any campus pilot. No field validation is claimed.

Use anonymous aggregate counts only. Apply updates the in-memory dataset. Closing the editor discards uncommitted edits. Use demo resets the dataset. To avoid contacting the hosting provider, open the downloaded file offline.

This is a separate portfolio edition of [the Devpost project](https://devpost.com/software/labquiet). It adds the stronger comparison, packages the app into one file and clears the editor on close. The forecast algorithm is unchanged. OpenAI Codex assisted with code, analysis, testing and documentation.
