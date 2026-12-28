# Pace Club

Based on the latest Pace Club Business Requirements, approved workflow, mobile sensors state diagram, and ERD. Items marked **(proposed)** are suggestions that need the team's confirmation because they are not fully specified in the requirements or diagrams.

## 1. User Stories

### Must Requirements (BR-01 to BR-23)

| ID | Who does it | What the app does | What can go wrong |
|---|---|---|---|
| M1 (BR-01) | New user | Registers and logs in. A club is optional. Solo athletes can record activities and view their personal history and personal bests. | Email already exists; incorrect login credentials; registration fails due to unavailable internet. |
| M2 (BR-02, BR-03) | Club admin/coach; athlete | Allows a club admin or coach to create and publish challenges. Athletes can join existing clubs or continue as solo users. An athlete may join multiple clubs but only once per club. | Unauthorized challenge creation; duplicate membership; inaccessible club feed. |
| M3 (BR-04) | Athlete | Allows an athlete to join a challenge after meeting its entry conditions: beginner (open), intermediate (points), advanced (qualifying time), or optional charity pledge per kilometre. | Entry requirements are not met; challenge has ended; incorrect challenge settings. |
| M4 (BR-05, BR-06) | Athlete | Allows the athlete to select run, walk, hike, or cycle. Requests location and motion permissions, checks weather, and warns about heat or rain. Live-location sharing is optional. | Required permission denied; unavailable sensor; weather warning misunderstood; recording starts without required permission. |
| M5 (BR-07) | Athlete; system | Records available GPS and motion sensor data together. Uses sensor fusion to calculate route, distance, pace, and statistics. Provides audio cues every kilometre, even offline or with the screen off, and allows lap recording. | Incorrect sensor readings; missing sensor data; audio cue does not play; inaccurate distance or pace. |
| M6 (BR-08) | Athlete; system | Continues recording during weak GPS or offline conditions. Saves activity data locally and estimates GPS gaps using available steps, motion, and heading data. | Lost recording data; inaccurate estimated route; unavailable map imagery or live sharing. |
| M7 (BR-09, BR-11) | Athlete; system | Automatically pauses when the athlete stops moving and resumes when movement is detected. Attempts to recover failed sensors and uses available backup sensors if recovery fails. Identifies missing sensor data. | Incorrect movement detection; sensor recovery fails; missing data is not identified. |
| M8 (BR-12) | Athlete; system | Warns the athlete when the battery is low and automatically saves active run data. After reopening the app, the athlete can resume, submit, or discard the saved activity. | Saved activity cannot be recovered; accidental discard; incomplete data after unexpected closure. |
| M9 (BR-13, BR-14, BR-15) | Athlete; system | Allows the athlete to stop the activity, view its summary, attach a required photo, and submit. Saves offline activities locally and uploads them automatically when internet returns using the same run ID. | Missing photo; failed upload; duplicate upload; activity lost before synchronization. |
| M10 (BR-10) | Tester | Provides desk simulation using fake GPS and sensor readings. Marks simulated activities as Simulated and excludes them from feeds, leaderboards, and personal bests. | Simulated activity is mistakenly treated as a real activity. |
| M11 (BR-16) | System | Validates activities by comparing GPS speed with steps, compass and gyroscope with route heading, and barometer with GPS height. Checks pace range and GPS jumps or gaps. Marks activities Verified or Flagged. | Honest activity is flagged; suspicious activity passes; a validation check cannot run because sensor data is missing. |
| M12 (BR-17, BR-18) | Club member; moderator | Allows a relevant club member to report a posted run and select a reason. A moderator reviews the run using its map, speed graph, highlighted issue, failed check, and report reason. The moderator can restore or reject it. | False report; biased review; moderator reviews their own run or a report they submitted; report remains unreviewed. |
| M13 (BR-19) | Athlete; moderator | Allows an athlete to appeal a rejected activity once within 72 hours by providing an explanation and proof. A different moderator decides the appeal. An overturned activity is restored to the leaderboard without being reposted to the feed. | Appeal submitted late; second appeal attempted; no different moderator available; incorrect appeal decision. |
| M14 (BR-20) | Athlete; system | Updates leaderboards using eligible verified activities. Supports distance, time trial, consistency, and Most Improved rankings. Ties are decided by activity time, based on who reached the result first rather than upload time. | Pending, flagged, rejected, or simulated activity is counted; incorrect ranking; upload time is used instead of activity time. |
| M15 (BR-21, BR-22) | Club or challenge participant | Displays verified, non-simulated activities of relevant club or challenge members in the appropriate feed, including photo, route, and statistics. Allows relevant members to give kudos and comment. | Private activity becomes visible; non-member accesses a restricted feed; inappropriate comments; duplicate kudos. |
| M16 (BR-23) | Athlete; system | Displays personal analytics, including pace, distance, personal bests, trends, first-half versus second-half performance, moving and stopped time, challenge progress, points, club totals, and streaks with rest days. Updates analytics after synchronization. | Incorrect analytics; rejected or simulated activity affects personal bests; rest day incorrectly breaks a streak. |

### Should Requirements (BR-24 to BR-25)

| ID | Who does it | What the app does | What can go wrong |
|---|---|---|---|
| S1 (BR-24) | Athlete | Allows an athlete to import a GPX file through the web application. The file is checked first, and verified imported activities are added to run history. | Invalid or corrupted GPX file; imported activity fails verification; photo and challenge eligibility rules remain undecided. |
| S2 (BR-25) | Athlete; club member | Provides web access to verified activity history and club statistics, including activity date, route, pace, distance, total club distance, active members, and rankings over time. | Incorrect activity history; inaccurate club totals or rankings; unauthorized access to records. |

## 2. Who can see or do what

**Owner** means the athlete whose data it is. A club admin or moderator is also an athlete and has athlete rights for their own data. All access rules must be enforced on the server, not only hidden in the app. Rules marked **(proposed)** need team confirmation.

| Data or action | Owner | Club member | Club admin/coach | Moderator |
|---|---|---|---|---|
| Profile name and points | See; edit name | See | See | See |
| Email and birth date | See; edit | No | No | No |
| Record, submit, or discard own activity | Yes | No | No | No |
| View own private activity history | Yes | No | No | Only if under review |
| View posted activity: stats, route, and photo | See own | See if relevant participant | See if relevant participant | See (proposed) |
| View raw track points and validation details | See own | No | No | Only if under review |
| Join a club or challenge | Yes | Yes | Yes | Yes |
| Create and publish a challenge | No | No | Yes, for their club | No |
| View relevant club or challenge feed | If participant | If participant | If participant | (Proposed) |
| Give kudos and comment on posted activities | If relevant member | If relevant member | If relevant member | (Proposed) |
| Report a posted activity | If relevant club member | If relevant club member | If relevant club member | (Proposed) |
| Review a flagged or reported activity | No | No | No | Yes, except own activity or submitted report |
| Restore or reject a reviewed activity | No | No | No | Yes |
| File an appeal | Yes, for own rejected activity | No | No | No |
| Decide an appeal | No | No | No | Yes, by a different moderator |
| View leaderboard and analytics | Own data and relevant rankings | Relevant club data | Relevant club data | (Proposed) |
| Import GPX and view web history | Own records | No | No | Only when authorized (proposed) |

**Access rules:**

- An athlete without a club can still record activities and view personal history and personal bests.
- An athlete may join multiple clubs but can have only one membership per club.
- Club and challenge feeds are limited to relevant participants.
- Only eligible verified activities should affect the applicable leaderboard.
- Pending offline activities must not affect the leaderboard.
- A moderator cannot review their own activity or a report they submitted.
- Only a different moderator can decide an appeal.
- The system, not ordinary users, controls verification results, points, badges, personal bests, and leaderboard calculations.
- A signed-out visitor can only access registration and login.

## 3. Data to store

The following are suggested database tables and their main fields. The final structure should be checked against the team's ERD.

| Item (table) | Main fields |
|---|---|
| users | user_id, full_name, email (unique), password_hash, birth_date, points, is_moderator, created_at |
| clubs | club_id, name, description, created_by, created_at |
| club_members | club_id, user_id, role, joined_at |
| challenges | challenge_id, club_id, created_by, name, sport, level, goal_type, goal_value, entry_rule, entry_value, start_date, end_date |
| challenge_participants | challenge_id, user_id, progress, points, pledge_per_km, joined_at, completed_at |
| challenge_activities | challenge_id, activity_id |
| activities | activity_id, user_id, sport, source, status, is_simulated, distance_m, moving_time_s, elapsed_time_s, elevation_gain_m, started_at, ended_at, synced_at, posted_at |
| track_points | track_point_id, activity_id, recorded_at, latitude, longitude, gps_altitude_m, baro_altitude_m, gps_accuracy_m, speed_mps, heading_deg, cadence_spm, is_paused, is_estimated |
| activity_splits | split_id, activity_id, split_type, split_no, distance_m, duration_s |
| activity_photos | photo_id, activity_id (one per activity), storage_path, uploaded_at |
| validation_checks | validation_check_id, activity_id, check_type, passed, details, checked_at |
| flags | flag_id, activity_id, reporter_id, validation_check_id, reviewer_id, source, reason, decision, created_at, reviewed_at |
| appeals | appeal_id, activity_id, reviewer_id, explanation, proof_path, decision, filed_at, decided_at |
| kudos | activity_id, user_id, created_at |
| comments | comment_id, activity_id, user_id, body, created_at |
| personal_bests | user_id, sport, distance_m, activity_id, time_s |
| badges | badge_id, name, description |
| user_badges | user_id, badge_id, activity_id, earned_at |

**Additional tables (proposed):**

- `gpx_imports` – stores uploaded GPX file details, checking status, and verification result.
- `live_location_shares` – stores optional live-location sharing sessions, trusted contact reference, and sharing status.
- `leaderboard_entries` – stores or tracks leaderboard category, position, and calculation date (proposed, depending on whether the leaderboard is calculated dynamically).

**Suggested activity statuses (proposed):** Pending, Verified, Flagged, Rejected.

A run waiting for upload should remain saved locally on the athlete's phone until it can be synchronized. Pending activities should not affect leaderboards until successfully uploaded and verified.

## 4. Top five risks

The suggested tests and pass conditions below are **proposed testing targets**, not additional business requirements.

| # | Risk | How to check early | Suggested pass condition |
|---|---|---|---|
| 1 | GPS and sensor readings produce inaccurate activity data or incorrectly flag honest activities. | Test GPS and at least two motion sensors on a real phone using a measured route. Include activities with weak GPS and missing sensor data. | Route and statistics are recorded consistently; missing data is identified; validation results are recorded correctly. |
| 2 | Recording stops when the screen is off or the internet is disconnected. | Record an activity with the screen off and repeat while offline. Test audio cues during both conditions. | Recording and kilometre audio cues continue; activity data is saved locally. |
| 3 | Sensor recovery and backup switching fail. | Simulate a sensor error and test recovery, recalibration, and fallback to available backup sensors. | The app attempts recovery, uses available backup sensors, and identifies missing data while remaining sensors continue working. |
| 4 | Offline activities are lost or uploaded more than once. | Record offline, close and reopen the app, reconnect, and retry an interrupted upload. | The saved activity uploads successfully using the same run ID without creating duplicates. |
| 5 | Private activity data is exposed or moderation restrictions are not followed. | Test feed visibility using different accounts. Test moderator review restrictions and appeal decisions using separate moderator accounts. | Only authorized users can access restricted records; moderators cannot review their own activity or reports they submitted; appeals are decided by a different moderator. |

## 5. Open questions

These points need team or stakeholder confirmation before implementation:

1. Who is allowed to create a club, and who assigns moderator roles?
2. How are points earned and calculated, especially for intermediate challenge entry?
3. What exact rules determine eligibility for the Most Improved leaderboard?
4. For GPX imports, is a photo required, and can imported activities count toward challenges and leaderboards?
5. How should the system handle GPX activities that do not contain the same sensor data as phone-recorded activities?
6. Should athletes be able to hide their route's starting and ending locations?
7. How will optional live-location sharing identify and manage trusted contacts?
8. What happens if no different moderator is available to review an appeal?
9. Should a challenge be available to all athletes or only members of the club that created it? (Proposed)
10. How should the system calculate streaks when an athlete takes a rest day? (Proposed)
