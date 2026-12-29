# Requirements and Rules (Pace Club)

## 1. Functional requirements

Priority: **Must** = needed for the first release, **Should** = in the workflow but beyond the basics, **Could** = optional.

| ID | The app shall | Priority | Workflow step | Rules |
|---|---|---|---|---|
| FR-01 | Let users register and log in | Must | Register / Log in | R-03 |
| FR-02 | Let athletes join a club and get its challenges and feed | Must | Join a club?, Join club | R-01 to R-03 |
| FR-03 | Let a club admin or coach create challenges | Must | Give challenge | R-04 |
| FR-04 | Let athletes join challenges and track progress | Must | Join challenge, Challenge complete | R-05, R-06 |
| FR-05 | Record walk, run, cycling and hike activities with GPS plus at least two other sensors (accelerometer, barometer or gyroscope), with auto-pause and backup sensors | Must | Pick activity, Permissions, Permission allowed?, Recording blocked, Set sensors by sport, All selected sensors record, Sensor fusion, Paused, Sensor error, Try recovery, Fallback to backup sensors, Continue with remaining sensors | R-07 to R-16 |
| FR-06 | Show live distance, time, pace and splits, with an audio pace cue each km | Must | Live stats + audio cues, Completed: stop the run | R-17 |
| FR-07 | Keep recording on weak GPS signal or without internet, and upload later | Must | No internet while running, Internet?, Save on phone (pending), Upload failed: retry | R-14, R-19 |
| FR-08 | Require a photo when a mobile activity is submitted | Must | Submit with photo | R-18 |
| FR-09 | Check each activity and verify or flag it | Must | Validate, Flagged?, Verified | R-20 |
| FR-10 | Show a club feed with photos, kudos and comments | Must | In a club or challenge?, Feed, Kudos + comments | R-22 |
| FR-11 | Show live club and challenge leaderboards | Must | Ranking rules, Live leaderboard | R-22 to R-24 |
| FR-12 | Let members report a run and moderators review it | Must | Report activity, Review flag, Restore to leaderboard | R-25, R-26 |
| FR-13 | Let athletes appeal a rejected run | Must | Rejected, Appeal, Final | R-27, R-28 |
| FR-14 | Show history, pace, distance, totals and personal bests | Must | Analytics (after sync), Stats + personal bests | R-03, R-22 |
| FR-15 | Provide desk simulation for testing | Must | Desk simulation mode, Simulated? | R-21 |
| FR-16 | Award points for challenge progress and entry | Must | Analytics (after sync), Join challenge | R-05, R-06 |
| FR-17 | Let athletes resume, submit or discard a run after the app closes, and warn on low battery | Should | Low battery, Reopen app, Run discarded |  |
| FR-18 | Award badges | Should | Finish |  |
| FR-19 | Show a most-improved leaderboard | Should | Most Improved board |  |
| FR-20 | Show streaks that allow rest days | Should | Streak with rest days |  |
| FR-21 | Share live location with a trusted contact | Should | Live location (optional) |  |
| FR-22 | Warn about heat or rain before the start | Should | Check weather |  |
| FR-23 | On the web, import GPX files and show run history and club stats | Should | GPX import, Run history, Club stats | R-20 |
| FR-24 | Let participants record a charity pledge per km, with no real payment | Could | Join challenge |  |

## 2. Rules

### Clubs
- **R-01** A user can join clubs.
- **R-02** A user can join more than one club. Club names are unique.
- **R-03** A club is optional. Without one, a user can still record and see history and personal bests.

### Challenges
- **R-04** A challenge belongs to a club and has a name, sport, goal, dates, level and way of entry.
- **R-05** Entry: beginner is open, intermediate needs points, advanced needs a qualifying time.
- **R-06** Only verified runs of the right sport within the challenge dates count **(proposed)**.

### Recording
- **R-07** Recording needs location and motion access.
- **R-08** A movement change must hold for 5 s before it is accepted.
- **R-09** Still means no steps and under 2 km/h. After 10 s the timer pauses. It resumes on steps or at 2 km/h or more.
- **R-10** Slow walk is under 100 steps/min, fast walk is 100 to 139, and running is 140 or more.
- **R-11** With Cycle selected, no steps and 2 km/h or more counts as cycling.
- **R-12** Over 45 km/h for 30 s, or engine vibration with no steps, counts as a vehicle and is not counted.
- **R-13** GPS is strong at 20 m accuracy or better and weak above 20 m. It is lost after 30 s without signal.
- **R-14** When GPS is weak, position is estimated from steps and heading. When it is lost, walking and running estimates continue, and cycling notes the gap.
- **R-15** A sensor with no readings for 5 s is treated as failed and its backup is used.
- **R-16** Height is added only while moving, from changes of 1 m or more over 10 s.
- **R-17** Pace is based on distance and moving time. Paused time is excluded.

### Submitting and checking
- **R-18** Submit stays locked until a photo is added.
- **R-19** Without internet the run waits on the phone. A retry uses the same run ID, so no duplicate is made.
- **R-20** Checks cover speed against steps, heading against route, barometer against GPS height, pace range, and GPS jumps or gaps.
- **R-21** Simulated runs never enter the feed, leaderboard or personal bests.
- **R-22** Only verified, non-simulated runs are posted and ranked.

### Ranking
- **R-23** Distance ranks the most verified km, time trial the fastest time, and consistency the most sessions.
- **R-24** In a tie, whoever reached the result first ranks higher.

### Reports and appeals
- **R-25** A reported run leaves the leaderboard while it is under review.
- **R-26** If the report was wrong, the run is restored.
- **R-27** A rejected athlete is told which check failed and can appeal once, within 72 hours.
- **R-28** A different moderator decides the appeal.
