# Requirements and Rules

## 1. Functional requirements

Priority: 
- **Must** = needed for the first release
- **Should** = in the workflow but beyond the basics
- **Could** = optional.

| ID | The app shall | Description | Priority |
|---|---|---|---|
| FR-01 | Let users register and log in | Each user has a personal account. | Must |
| FR-02 | Let any user create a club and choose its category | Users can start their own group for one activity. | Must |
| FR-03 | Let users browse clubs by category and join them | Users find a group that suits their activity. | Must |
| FR-04 | Let club admins, coaches and moderators create challenges | Staff set goals for athletes. | Must |
| FR-05 | Let athletes join challenges and track progress | Athletes enter a goal and see how far they are. | Must |
| FR-06 | Record walk, run, cycling and hike activities with GPS and motion sensors | The phone tracks movement during the activity. | Must |
| FR-07 | Show live distance, time, pace and splits, with an audio pace cue each km | Athletes see and hear their performance while moving. | Must |
| FR-08 | Keep recording without internet and upload later | A weak or missing connection does not stop an activity. | Must |
| FR-09 | Require a photo when an activity is submitted | A photo goes with every submitted activity. | Must |
| FR-10 | Check each activity and verify or flag it | Sensor readings are compared to catch false results. | Must |
| FR-11 | Show a club feed with photos, kudos and comments | Members share activities and encourage each other. | Must |
| FR-12 | Show live club and challenge leaderboards | Athletes compare their results with others. | Must |
| FR-13 | Let members report a run, and moderators, club admins or coaches review it | Doubtful activities get a human check. | Must |
| FR-14 | Let athletes appeal a rejected run | A rejected athlete gets a second chance. | Must |
| FR-15 | Show history, pace, distance, totals and personal bests | Athletes follow their progress over time. | Must |
| FR-16 | Provide desk simulation for testing | Testers use fake readings without going outside. | Must |
| FR-17 | Award points and badges | Athletes are rewarded for their achievements. | Must |
| FR-18 | Show a most-improved leaderboard | Beginners can be recognized for getting better. | Should |
| FR-19 | Show streaks that allow rest days | Regular activity is encouraged without punishing rest. | Should |
| FR-20 | Share live location with a trusted contact | Someone trusted can follow the athlete for safety. | Should |
| FR-21 | Warn about heat or rain before the start | Athletes learn of risky weather before going out. | Should |
| FR-22 | On the web, import GPX files and show run history and club stats | A website adds uploads and summaries. | Should |
| FR-23 | Let participants record a charity pledge per km, with no real payment | Participants can promise support for a cause. | Could |
| FR-24 | Predict a finish time and suggest a next goal | Athletes get guidance on what to aim for. | Could |

## 2. Rules

These are the conditions and limits the app follows when providing those features.

### Clubs
How users create, join and are grouped in clubs.

- **R-01** A user can create a club and can join clubs.
- **R-02** Clubs are categorized by activity: walk, run, cycling or hike.
- **R-03** Each club has exactly one category **(proposed)**.
- **R-04** The creator becomes the club admin **(proposed)**.
- **R-05** A user can join more than one club. Club names are unique.
- **R-06** A club is optional. Without one, a user can still record and see history and personal bests.
- **R-38** A club admin can make a member a coach **(proposed)**.

### Challenges
Who can take part in a challenge and which activities count.

- **R-07** A challenge belongs to a club and has a name, sport, goal, dates, level and way of entry.
- **R-08** A challenge's sport matches its club's category **(proposed)**.
- **R-09** Entry: beginner is open, intermediate needs points, advanced needs a qualifying time.
- **R-10** Only verified runs of the right sport within the challenge dates count **(proposed)**.
- **R-39** Only members of a club can join its challenges **(proposed)**.

### Recording
How the phone sensors decide movement, distance, time and height.

- **R-11** Recording needs location and motion access.
- **R-12** A movement change must hold for 5 s before it is accepted.
- **R-13** Still means no steps and under 2 km/h. After 10 s the timer pauses. It resumes on steps or at 2 km/h or more.
- **R-14** Slow walk is under 100 steps/min, fast walk is 100 to 139, and running is 140 or more.
- **R-15** With Cycle selected, no steps and 2 km/h or more counts as cycling.
- **R-16** Over 45 km/h for 30 s, or engine vibration with no steps, counts as a vehicle and is not counted.
- **R-17** GPS is strong at 20 m accuracy or better and weak above 20 m. It is lost after 30 s without signal.
- **R-18** When GPS is weak, position is estimated from steps and heading. When it is lost, walking and running estimates continue, and cycling notes the gap.
- **R-19** A sensor with no readings for 5 s is treated as failed and its backup is used.
- **R-20** Height is added only while moving, from changes of 1 m or more over 10 s.
- **R-21** Pace is based on distance and moving time. Paused time is excluded.
- **R-40** An athlete can discard a run before submitting it **(proposed)**.

### Submitting and checking
What happens from submitting an activity to verifying it.

- **R-22** Submit stays locked until a photo is added.
- **R-23** Without internet the run waits on the phone. A retry uses the same run ID, so no duplicate is made.
- **R-24** Checks cover speed against steps, heading against route, barometer against GPS height, pace range, and GPS jumps or gaps.
- **R-25** Simulated runs never enter the feed, leaderboard or personal bests.
- **R-26** Only verified, non-simulated runs are posted and ranked.
- **R-41** The start and end of a route are hidden from other users. The hidden distance is still to be decided **(proposed)**.

### Ranking
How places on the leaderboards are decided.

- **R-27** Distance ranks the most verified km, time trial the fastest time, and consistency the most sessions.
- **R-28** In a tie, whoever reached the result first ranks higher.

### Reports and appeals
How doubtful activities are reviewed and contested.

- **R-29** A reported run leaves the leaderboard while it is under review.
- **R-30** If the report was wrong, the run is restored.
- **R-31** A rejected athlete is told which check failed, or why a report was upheld **(proposed)**, and can appeal once, within 72 hours.
- **R-32** A different reviewer (moderator, club admin or coach) decides the appeal.
- **R-33** No one can review their own run.
- **R-42** Members can report a comment or photo. A moderator, or a club admin or coach of that club, can remove it **(proposed)**.

### Roles
What staff and athletes can do.

- **R-34** As staff, moderators and club admins or coaches only facilitate, create challenges and review athletes' activities.
- **R-35** A moderator is not an athlete.
- **R-36** A club admin or coach can also be an athlete.
- **R-37** A club admin or coach manages and reviews only their own club. A moderator can do so for any club.

