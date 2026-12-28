# Database Design

The data needs more than two simple tables, so an ERD applies.

## ERD
![Pace Club ERD](erd.drawio.png)

## Tables
- People and clubs: users, clubs, club_members
- Challenges: challenges, challenge_participation, challenge_activities
- Activities: activities, track_points, activity_splits, activity_photos
- Checking: validation_checks, flags, appeals
- Feed: kudos, comments
- Records and rewards: personal_bests, badges, user_badges

## Data rules
- Each user has unique email.
- Club names and badge names are unique.
- A user appears only once in the same club or challenge.
- Every activity belongs to one user.
- A new run needs a photo before it can be submitted. An activity has at most one photo.
- An activity has at most one appeal.
- A user can give one kudos per activity.
- A moderator cannot review their own run or report.
- An appeal is checked by a different moderator, within 72 hours of rejection.
- Only verified activities count in the feed, leaderboard, and personal bests.
- Simulated activities are excluded from the feed, leaderboard, and personal bests.
- Uploading the same run again must not create a duplicate.
