# Analysis (Pace Club)

Pace Club is an app for recording walks, runs, cycling and hikes. Users create and join clubs, take on challenges, share activities and compete on leaderboards.

## 1. Must requirements

### M1. Register and log in
The user's personal account.
- **What the app does:** Registers and logs in users.
- **What can go wrong:** Email already used, wrong password or no internet.

### M2. Create, browse and join clubs
Clubs are grouped by walk, run, cycling or hike.
- **What the app does:** Lets users create a club with one category, browse clubs by category and join more than one. The creator becomes admin and can make a member a coach **(proposed)**. A club is optional for recording, history and personal bests.
- **What can go wrong:** Club name already taken or joining the same club twice.

### M3. Create a challenge
A goal set for club members.
- **What the app does:** Lets a club admin, coach or moderator set the name, sport, goal, dates, level and way of entry. The sport matches the club category. Admins and coaches can do this only for their own club.
- **What can go wrong:** Wrong dates, invalid goal or an athlete without permission creating it, or a sport that does not match the club.

### M4. Join a challenge
Athletes take part at their level.
- **What the app does:** Lets club members join **(proposed)**. Beginner is open, intermediate needs points and advanced needs a qualifying time. Progress counts only verified, non-simulated runs of the right sport within the challenge dates.
- **What can go wrong:** Entry rule not met, challenge ended or wrong runs counted.

### M5. Start an activity
Begins a walk, run, cycling or hike.
- **What the app does:** Asks for location and motion access, then starts the sensors.
- **What can go wrong:** Access denied or a sensor missing.

### M6. Record an activity
Tracks the athlete while moving.
- **What the app does:** Shows live distance, time, pace and splits, auto-pauses and gives an audio pace cue each km. Distance travelled by vehicle is not counted.
- **What can go wrong:** Weak or lost GPS, sensor failure, low battery or vehicle travel.

### M7. Stop and submit
Saves and uploads the finished activity.
- **What the app does:** Requires a photo, keeps the activity on the phone when offline and uploads it later with the same run ID. The athlete can discard a run before submitting **(proposed)**.
- **What can go wrong:** No photo, failed upload or app closed before sending.

### M8. Check an activity
Keeps results fair.
- **What the app does:** Compares sensor readings, then marks the activity verified or flagged.
- **What can go wrong:** An honest activity flagged or a cheat passing.

### M9. Club feed
Where members share activities.
- **What the app does:** Posts verified, non-simulated activities with photo, route and stats, with kudos and comments. Hides the start and end of routes, and lets members report comments and photos for removal **(proposed)**.
- **What can go wrong:** Home location exposed or rude comments and photos.

### M10. Leaderboard
Ranks athletes in clubs and challenges.
- **What the app does:** Updates ranks when a non-simulated activity is verified, reported, restored or rejected. Distance ranks the most verified km, time trial the fastest time and consistency the most sessions. In a tie, whoever reached the result first ranks higher.
- **What can go wrong:** Unverified activities counted or late uploads changing ranks.

### M11. Report and review
Handles suspicious activities.
- **What the app does:** Lets members report an activity and a moderator, club admin or coach restore or reject it. Admins and coaches review only their own club, and no one reviews their own run. A reported activity leaves the leaderboard during review and returns if the report was wrong.
- **What can go wrong:** False reports or slow reviews.

### M12. Appeal
A second chance for a rejected activity.
- **What the app does:** Tells the athlete which check failed, or why a report was upheld **(proposed)**, and allows one appeal within 72 hours, decided by a different reviewer.
- **What can go wrong:** Missed deadline or no other reviewer available.

### M13. Personal analytics
Shows the athlete's progress.
- **What the app does:** Shows history, pace, distance, totals, splits, trends and personal bests.
- **What can go wrong:** A rejected activity still shown as a personal best.

### M14. Desk simulation
Testing without going outside.
- **What the app does:** Uses fake readings and marks the activity Simulated.
- **What can go wrong:** A simulated activity counted as real.

### M15. Points and badges
Rewards progress.
- **What the app does:** Awards points and badges. Points open intermediate challenges.
- **What can go wrong:** Points awarded twice or for a rejected activity.

## 2. Who can see or do what



| Data or action | Athlete/User | Club member | Club Admin/Coach | Moderator |
|---|---|---|---|---|
| Profile name and points | See, edit name | See | See | See |
| Email and birth date | See, edit | No | No | No |
| Record, submit or discard a run | Yes | No | No | No |
| Unposted run and private history | See | No | Only if under review, own club | Only if under review |
| Posted run: stats, route, photo | See | See | See | See |
| Raw track points and check details | See | No | Only if under review, own club | Only if under review |
| Kudos and comments on posted runs | See, give | See, give | See; give as an athlete | See |
| Create a club (proposed) | Yes | Yes | Yes, as an athlete | No |
| Join a club | Yes | Yes | Yes, as an athlete | No |
| Join a challenge (proposed) | If a member | Yes | Yes, as an athlete | No |
| Make a member a coach (proposed) | No | No | Admin only, own club | No |
| Create a challenge | No | No | Yes, own club | Yes |
| Leaderboard and club stats | See if member | See | See | See |
| Report a posted run | No | Yes | Yes, as an athlete | No |
| Report a comment or photo (proposed) | If a member | Yes | Yes, as an athlete | No |
| Remove a reported comment or photo (proposed) | No | No | Yes, own club | Yes |
| Restore or reject a flagged run | No | No | Yes, own club, not own run | Yes |
| File an appeal | Yes, once | No | No | No |
| Decide an appeal | No | No | Yes, own club, not own run or first review | Yes, not the first reviewer |

Only the system writes verification results, points, badges, personal bests and leaderboard positions. A signed-out visitor sees only sign-up and log-in.

## 3. Data to store

| Item (table) | Main fields |
|---|---|
| users | user_id, full_name, email (unique), birth_date, points, is_moderator, created_at |
| clubs | club_id, name (unique), category, description, created_by, created_at |
| club_members | club_id, user_id, role, joined_at |
| challenges | challenge_id, club_id, created_by, name, sport, level, goal_type, goal_value, entry_rule, entry_value, start_date, end_date |
| challenge_participants | challenge_id, user_id, progress, points, pledge_per_km, joined_at, completed_at |
| challenge_activities | challenge_id, activity_id |
| activities | activity_id, user_id, sport, source, status, is_simulated, distance_m, moving_time_s, elapsed_time_s, elevation_gain_m, started_at, ended_at, synced_at, posted_at |
| track_points | track_point_id, activity_id, recorded_at, latitude, longitude, gps_altitude_m, baro_altitude_m, gps_accuracy_m, speed_mps, heading_deg, cadence_spm, is_paused, is_estimated, is_vehicle |
| activity_splits | split_id, activity_id, split_type, split_no, distance_m, duration_s |
| activity_photos | photo_id, activity_id (one per run), storage_path, uploaded_at |
| validation_checks | validation_check_id, activity_id, check_type, passed, details, checked_at |
| flags | flag_id, activity_id, comment_id (if a comment is reported), reporter_id, validation_check_id, reviewer_id, source, reason, decision, created_at, reviewed_at |
| appeals | appeal_id, activity_id (one per run), reviewer_id, explanation, proof_path, decision, filed_at, decided_at |
| kudos | activity_id, user_id, created_at |
| comments | comment_id, activity_id, user_id, body, created_at |
| badges | badge_id, name, description |
| user_badges | user_id, badge_id, activity_id, earned_at |
| personal_bests | user_id, sport, distance_m, activity_id, time_s |

## 4. Top five risks

The pass marks below are **(proposed)**.

| # | Risk | How to check early | Pass mark |
|---|---|---|---|
| 1 | Honest runs are flagged, or vehicle trips pass | Before building the leaderboard, record 20 honest activities and 5 vehicle trips and run the checks on them | At most 1 honest run flagged; all vehicle trips caught |
| 2 | The phone stops recording with the screen off, or drains the battery | In the first week, record 60 minutes with the screen off on each test phone | No gap over 30 s; battery use under 15% |
| 3 | Phones lack sensors, or GPS and step readings are inaccurate | List the sensors on each test phone, then repeat a measured 1 km route 5 times | GPS and at least 3 other sensors present; distance within 5% |
| 4 | Offline runs are lost or uploaded twice | Record in airplane mode, close the app, reopen, reconnect and interrupt the upload | Every run arrives exactly once |
| 5 | Routes, location or birth date reach the wrong people | Write the access rules first, then try to read another user's data with a test account; view a feed map of a run that starts at home | All forbidden reads refused; team agrees how to hide start and end points |
