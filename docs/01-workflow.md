# Workflow

## What and why
Pace Club is an activity tracker with clubs and challenges. An athlete records a run, walk, hike, or cycle, then submits it with a photo. The system validates each run. A moderator reviews flagged or reported runs, and the athlete can appeal a rejection within 72 hours. Only verified runs count, so the leaderboard stays fair.

## Users
- Athlete: joins clubs and challenges, records, submits, reports, and appeals
- Club admin or coach: gives challenges
- Moderator: reviews flagged runs and appeals

## Diagram
![Pace Club workflow](worflow.drawio.png)

Exception path: a flagged or reported run goes to a moderator. A rejected run can be appealed once, and a different moderator checks it.

No internet: the run is saved on the phone and uploaded later.

## States of the main item (Activity)
| State | Meaning | Next states |
|---|---|---|
| Recording | The run is being recorded | Paused, Completed, Discarded |
| Paused | Auto-paused while not moving | Recording |
| Discarded | Removed by the athlete, not counted | None |
| Completed | Stopped, not yet submitted | Submitted, Pending |
| Pending | Saved on the phone, waiting for internet | Submitted |
| Submitted | Waiting for validation | Verified, Flagged |
| Verified | Counted | Flagged (if reported) |
| Flagged | Waiting for moderator review | Verified, Rejected |
| Rejected | Upheld by the moderator | Appealed, or stays Rejected after 72 hours |
| Appealed | Waiting for a different moderator | Verified, Rejected |

## Sensor state diagram
![Mobile sensor states](Pace_Club_Sensor_State_Diagram_.drawio.png)
