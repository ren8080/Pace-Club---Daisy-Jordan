# Workflow

## What and why
Pace Club is an activity tracker with clubs and challenges. An athlete records a run, ride, or walk, then submits it with a photo. The system checks each activity and either verifies or flags it. An athlete can appeal a flagged activity, and a moderator makes the final decision. Only verified activities count in club challenges, so the leaderboard stays fair.

## Users
- Athlete: records, submits, and appeals
- Club admin or coach: creates clubs and challenges
- Moderator: reviews appeals

## Diagram
![Pace Club workflow](worflow.drawio.png)

Exception path: a suspicious activity is flagged. The athlete can appeal, and the moderator accepts or rejects it.

Weak signal: recording continues, and the data stays on the phone until it can sync.

## States of the main item (Activity)
| State | Meaning | Next states |
|---|---|---|
| Recording | The activity is being recorded | Paused, Completed |
| Paused | Recording is on hold | Recording, Completed |
| Completed | Recording ended, not yet submitted | Submitted |
| Submitted | Waiting for the check | Verified, Flagged |
| Verified | Counted in challenges | None |
| Flagged | Marked as suspicious | Appealed, Rejected |
| Appealed | Waiting for the moderator | Verified, Rejected |
| Rejected | Not counted | None |

## Sensor state diagram
![Mobile sensor states](Pace_Club_Sensor_State_Diagram_.drawio.png)
