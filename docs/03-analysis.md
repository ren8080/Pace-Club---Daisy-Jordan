# Analysis

Based on the Pace Club workflow, mobile sensors state diagram and ERD. Items marked **(proposed)** are not settled by those diagrams and need the team's agreement.

## 1. Must requirements

Roles: **Athlete**, **Club admin/coach**, **Moderator**.

### M1. Register and log in (FR-01)
- **Story:** As an athlete, I want an account so that my runs are saved as mine.
- **App does:** Registers and logs in the user. A club is optional.
- **Can go wrong:** Email already used; wrong password; no internet at sign-up.

### M2. Join a club (FR-02)
- **Story:** As an athlete, I want to join a club so that I get its challenges and feed.
- **App does:** Adds me as a club member. Without a club I can still record and see my history and personal bests.
- **Can go wrong:** Joining twice; a non-member seeing club posts.

### M3. Give a challenge (FR-03)
- **Story:** As a club admin or coach, I want to create a challenge so that members have a goal.
- **App does:** Saves name, sport, goal, dates, level and way of entry.
- **Can go wrong:** End date before start date; goal of zero or less; a non-admin creating one.

### M4. Join a challenge (FR-04, FR-16)
- **Story:** As an athlete, I want to join a challenge at my level so that my runs count toward it.
- **App does:** Applies the entry rule (beginner: open; intermediate: points; advanced: qualifying time) and tracks progress.
- **Can go wrong:** Entry rule not met; challenge already ended; a run outside the challenge dates or of another sport being counted.

### M5. Start an activity (FR-05)
- **Story:** As an athlete, I want to pick run, walk, hike or cycle and start recording.
- **App does:** Asks for location and motion access, then turns on the sensors for that sport.
- **Can go wrong:** Access denied (recording is blocked and the app offers phone Settings); a sensor is missing on the phone.

### M6. Record with sensors and backups (FR-05, FR-06)
- **Story:** As an athlete, I want correct distance, time and pace while I move.
- **App does:** Records GPS and motion sensors together, auto-pauses after 10 s of being still, shows live stats and gives an audio pace cue each km.
- **Can go wrong:** GPS weak (accuracy worse than 20 m) or lost (30 s); a sensor stops for 5 s (the app uses a backup); vehicle travel (not counted); low battery.

### M7. Stop and submit, even offline (FR-07, FR-08, FR-17)
- **Story:** As an athlete, I want my run kept safe until it is uploaded.
- **App does:** Requires a photo, saves on the phone if there is no internet, and uploads automatically later using the same run ID.
- **Can go wrong:** App closed or phone shuts off (on reopening: resume, submit or discard); upload fails; duplicate upload; no photo (submit stays locked).

### M8. Check each activity (FR-09)
- **Story:** As a club member, I want runs checked so that the ranking is fair.
- **App does:** Compares GPS speed with steps, compass and gyroscope with route heading, and barometer with GPS height. Also checks pace range and GPS jumps or gaps. Passed runs are Verified; suspicious ones are Flagged.
- **Can go wrong:** An honest run is flagged; a cheat passes; a check cannot run because a sensor was missing.

### M9. Share to the club feed (FR-10)
- **Story:** As a club member, I want to see runs and give kudos and comments.
- **App does:** Posts each verified, non-simulated run of a club or challenge member, with photo, route and stats.
- **Can go wrong:** Route shows where someone lives; rude comment or unsuitable photo; kudos given twice.

### M10. Live leaderboard (FR-11)
- **Story:** As an athlete, I want to see my rank.
- **App does:** Updates when a run is verified. Distance: most verified km. Time trial: fastest. Consistency: most sessions. A tie goes to whoever reached it first.
- **Can go wrong:** A pending, flagged, rejected or simulated run is counted; an offline run synced late changes ranks; "reached first" uses upload time instead of activity time.

### M11. Report and review a run (FR-12)
- **Story:** As a moderator, I want to review flagged and reported runs.
- **App does:** Removes the run from the leaderboard during review and shows map, speed graph, failed check and report reason. The moderator restores or rejects it.
- **Can go wrong:** False reports used to push a rival down; a moderator reviewing their own run; nobody reviews it.

### M12. Appeal a rejection (FR-13)
- **Story:** As an athlete, I want to contest a rejection.
- **App does:** Tells me which check failed and allows one appeal within 72 hours, with an explanation and proof, decided by a different moderator.
- **Can go wrong:** Deadline missed; second appeal attempted; no other moderator available.

### M13. See personal analytics (FR-14)
- **Story:** As an athlete, I want to see how I am improving.
- **App does:** Shows history, splits, trends, personal bests, moving and stopped time, and challenge progress.
- **Can go wrong:** Flagged or simulated runs setting a personal best; a best not removed after a run is rejected.

### M14. Desk simulation (testing) (FR-15)
- **Story:** As a tester, I want to feed in fake readings so that I can test without going out.
- **App does:** Marks the run Simulated and keeps it out of the feed, leaderboard and personal bests.
- **Can go wrong:** A simulated run counted as real.

## 2. Who can see or do what

**Owner** means the athlete whose data it is. A club admin or moderator is also an athlete and has athlete rights for their own data. All rules must be enforced on the server, not only hidden in the app. This whole table is **(proposed)** where the diagrams do not say.

| Data or action | Owner | Club member | Club admin/coach | Moderator |
|---|---|---|---|---|
| Profile name and points | See, edit name | See | See | See |
| Email and birth date | See, edit | No | No | No |
| Record, submit or discard a run | Yes | No | No | No |
| Unposted run and private history | See | No | No | Only if under review |
| Posted run: stats, route, photo | See | See | See | See |
| Raw track points and check details | See | No | No | Only if under review |
| Kudos and comments on posted runs | See, give | See, give | See, give | See |
| Join a club or challenge | Yes | Yes | Yes | Yes |
| Create a challenge | No | No | Yes, own club | No |
| Leaderboard and club stats | See if member | See | See | See |
| Report a posted run | No | Yes | Yes | Yes |
| Restore or reject a flagged run | No | No | No | Yes, not own run |
| File an appeal | Yes, once | No | No | No |
| Decide an appeal | No | No | No | Yes, not the first reviewer |

Only the system writes verification results, points, badges, personal bests and leaderboard positions. A signed-out visitor sees only sign-up and log-in.

## 3. Data to store

| Item (table) | Main fields |
|---|---|
| users | user_id, full_name, email (unique), birth_date, points, is_moderator, created_at |
| clubs | club_id, name (unique), description, created_by, created_at |
| club_members | club_id, user_id, role, joined_at |
| challenges | challenge_id, club_id, created_by, name, sport, level, goal_type, goal_value, entry_rule, entry_value, start_date, end_date |
| challenge_participants | challenge_id, user_id, progress, points, pledge_per_km, joined_at, completed_at |
| challenge_activities | challenge_id, activity_id |
| activities | activity_id, user_id, sport, source, status, is_simulated, distance_m, moving_time_s, elapsed_time_s, elevation_gain_m, started_at, ended_at, synced_at, posted_at |
| track_points | track_point_id, activity_id, recorded_at, latitude, longitude, gps_altitude_m, baro_altitude_m, gps_accuracy_m, speed_mps, heading_deg, cadence_spm, is_paused, is_estimated |
| activity_splits | split_id, activity_id, split_type, split_no, distance_m, duration_s |
| activity_photos | photo_id, activity_id (one per run), storage_path, uploaded_at |
| validation_checks | validation_check_id, activity_id, check_type, passed, details, checked_at |
| flags | flag_id, activity_id, reporter_id, validation_check_id, reviewer_id, source, reason, decision, created_at, reviewed_at |
| appeals | appeal_id, activity_id (one per run), reviewer_id, explanation, proof_path, decision, filed_at, decided_at |
| kudos | activity_id, user_id, created_at |
| comments | comment_id, activity_id, user_id, body, created_at |
| badges | badge_id, name, description |
| user_badges | user_id, badge_id, activity_id, earned_at |
| personal_bests | user_id, sport, distance_m, activity_id, time_s |

Activity status values **(proposed)**: pending, verified, flagged, rejected. A run waiting to upload is held on the phone. These are only the saved database values; `01-workflow.md` lists the full set of activity states.

## 4. Top five risks

The pass marks below are **(proposed)**.

| # | Risk | How to check early | Pass mark |
|---|---|---|---|
| 1 | Honest runs are flagged, or vehicle trips pass | Before building the leaderboard, record 20 honest activities and 5 vehicle trips and run the checks on them | At most 1 honest run flagged; all vehicle trips caught |
| 2 | The phone stops recording with the screen off, or drains the battery | In the first week, record 60 minutes with the screen off on each test phone | No gap over 30 s; battery use under 15% |
| 3 | Phones lack sensors, or GPS and step readings are inaccurate | List the sensors on each test phone, then repeat a measured 1 km route 5 times | GPS and at least 3 other sensors present; distance within 5% |
| 4 | Offline runs are lost or uploaded twice | Record in airplane mode, close the app, reopen, reconnect and interrupt the upload | Every run arrives exactly once |
| 5 | Routes, location or birth date reach the wrong people | Write the access rules first, then try to read another user's data with a test account; view a feed map of a run that starts at home | All forbidden reads refused; team agrees how to hide start and end points |

## 5. Open questions

1. Who can create a club, and who makes someone a moderator?
2. How are points earned?
3. Does a GPX import from the web need a photo, and can it count toward challenges? It has no phone sensor data, so some checks cannot run.
4. Can an athlete hide a run, or the start and end of a route? The ERD has no field for this.
5. Where is the trusted contact for live location stored? The ERD has no field or table for it.
