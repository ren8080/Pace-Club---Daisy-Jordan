
# Business Requirements

All five floor requirements are Must requirements.

| ID | Requirement | Priority | Workflow Step | Business Rule / Acceptance Condition |
|---|---|---|---|---|
| BR-01 | A new user can register and log in. | Must | Register / Log in | A club is optional. A user without a club can still record runs and view personal run history and personal bests. |
| BR-02 | A club admin can create and publish a challenge. | Must | Give challenge | Each challenge has a name, activity, goal, start and end dates, level, and entry method. |
| BR-03 | An athlete can join an existing club. | Must | Join club | A user may join many clubs, with only one membership per club. Club members can access that club's challenges and feed. |
| BR-04 | An athlete can join a challenge when its entry conditions are met. | Must | Join challenge | Beginner challenges are open. Intermediate challenges require points. Advanced challenges require a qualifying time. Charity challenges use a pledge-only entry method; no payment processing is required by this requirement. |
| BR-05 | An athlete can select run, walk, hike, or cycle before recording. | Must | Pick activity; Set sensors by sport | The selected activity determines which sensors are enabled. The step counter is disabled for cycling; unavailable sensors may be skipped. |
| BR-06 | The app requests location and motion permissions, checks for risky weather, and can share the athlete's live location. | Must | Permissions; Permission allowed?; Recording blocked; Check weather; Live location | Recording is blocked if required location or motion permission is denied. Weather warnings do not automatically prevent starting. Live-location sharing is optional and can be stopped by the athlete. |
| BR-07 | The app records data from the selected sensors and displays live statistics with audio cues. | Must | All selected sensors record; Sensor fusion; Live stats + audio cues | All selected and available sensors record concurrently. The app combines sensor readings to calculate route, pace, distance, and other live statistics. Audio pace cues are provided at each kilometre, including when the screen is off or the app is offline. |
| BR-08 | Recording continues during weak signal or loss of internet connectivity. | Must | No internet while running | Run data is saved on the phone. GPS gaps may be estimated using available motion and heading data. Live statistics and audio cues continue offline; map imagery and live-location sharing may be unavailable until connectivity returns. |
| BR-09 | The app automatically pauses and resumes a run based on movement. | Must | Paused; stop moving: pause; move again: resume | When the athlete stops moving, the app pauses. When movement resumes, recording resumes. Paused time and distance are excluded from the run totals. |
| BR-10 | The app provides a desk simulation mode for testing. | Must | Desk simulation mode; Simulated?; END: test run only | Simulation uses fake GPS and sensor readings and is marked as Simulated. Simulated runs are excluded from the feed, leaderboard, and personal-best records. |
| BR-11 | The app attempts to use backup sensors when a selected sensor fails. | Must | Sensor error; Try recovery; Fallback to backup sensors; Continue with remaining sensors | The app attempts recovery first. If recovery fails, it uses available backup sensors and continues with the remaining working sensors. Missing or estimated data is identified in the run record. |
| BR-12 | The app protects an active run if the battery is low or the app closes unexpectedly. | Must | Low battery; Reopen app; Run discarded | The app warns and saves run data on the phone. When the athlete reopens the app, they can resume, submit, or discard the saved run. A discarded run is not counted. |
| BR-13 | The app announces when a challenge goal has been reached and allows the athlete to stop the run and view its summary. | Must | Challenge complete; Completed: stop the run | Reaching the challenge goal does not automatically stop recording. Recording continues until the athlete taps Stop. The summary includes the recorded route and run statistics. |
| BR-14 | An athlete must attach a photo to submit a run. | Must | Submit with photo | The athlete can take a photo or choose one from the gallery. Submission remains locked until a photo is attached. |
| BR-15 | A run recorded without internet is uploaded when connectivity returns. | Must | Save on phone (pending); Upload failed: retry | The run is saved locally as pending and uploads automatically when possible. Failed uploads are retried using the same run ID so a retry does not create a duplicate. |
| BR-16 | The app validates each submitted run and informs the athlete when it is verified. | Must | Validate; Verified; Finish | Validation cross-checks available GPS and sensor data. Suspicious runs are flagged for review; runs that pass validation are marked verified and the athlete is notified. |
| BR-17 | A club member can report a posted run and select a reason. | Must | Report activity; member reports; remove while in review | A reported run is removed from the leaderboard while it is under review. The report does not by itself determine whether the run is invalid. |
| BR-18 | A moderator can review a flagged run using the available evidence. | Must | Review flag; Rejected; Restore to leaderboard | The review view provides relevant evidence, such as the route/map, speed graph, and failed validation check. A moderator cannot review their own run or a report they submitted. |
| BR-19 | An athlete can appeal a rejected run within 72 hours of the rejection. | Must | Appeal; Final; Restore to leaderboard | Only one appeal is allowed per rejected run. A different moderator reviews the appeal. The decision is final: if the rejection is upheld, the run stays rejected; if overturned, the run is restored to the leaderboard without being posted to the feed a second time. |
| BR-20 | The leaderboard updates when eligible runs are verified and includes a Most Improved board. | Must | Ranking rules; Live leaderboard; Most Improved board | Only verified runs from athletes participating in the relevant club or challenge count. Ranking follows the applicable challenge or club rule, such as distance, time-trial result, or consistency. The Most Improved board compares an athlete's progress with their own previous performance. |
| BR-21 | Verified runs with attached photos appear in the feed for relevant club or challenge participants. | Must | Feed; In a club or challenge? | A run is shown only to athletes who share the relevant club or challenge. An athlete who is not participating in a club or challenge keeps the run in private history rather than the club/challenge feed. |
| BR-22 | Club members can give kudos and comment on posted runs. | Must | Kudos + comments | Kudos and comments are available to members of the relevant club only. |
| BR-23 | An athlete can view pace, distance, personal bests, and streak information. | Must | Analytics (after sync); Stats + personal bests; Streak with rest days | Analytics are updated after run data is synced. Rest days do not break an athlete's streak. |
| BR-24 | An athlete can import a GPX file through the web application. | Must | GPX import; check first | The GPX file is checked before it is accepted. Once the imported activity is verified, it is added to the athlete's run history. |
| BR-25 | An athlete can view run history and club statistics on the web. | Should | Run history; Club stats | Run history lists verified runs only. Club statistics include club-level totals and rankings over time. |

## Five Floor Requirements (all Must)

- Live GPS recording that continues on a weak signal.
- Feed with run photos, kudos, and comments.
- Clubs, challenges, and a live leaderboard.
- Run flagging and an appeal process.
- Analytics for pace, distance, and personal bests.
