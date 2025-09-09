# Requirements & User Stories

## Vision
Create a flexible, user-friendly, and scalable **fitness transformation tracker** inspired by anime, where users train, level up, and “transform” as they progress toward their health goals. The app empowers **learners (athletes)**, **coaches/trainers**, and **admins** by providing a structured yet adaptable environment for managing **workout programs, nutrition logs, progress submissions, and feedback**. The system fosters motivation through gamification, anime-themed progression, and unique submission types that make fitness fun and engaging.

## Key Roles
- **Learner (Athlete/User)**
- **Coach/Trainer**
- **Administrator**

## Scope (MVP)
- Authentication & profiles (anime avatars/transformations)
- Goal setting (bulk, cut, recomposition)
- Workout & nutrition tracking
- Submissions: workout logs, nutrition check-ins, photos
- Feedback loop & motivational nudges
- Gamified leveling system (Saiyan transformations)
- **Unique submission type**: Transformation Replay

## Out-of-Scope (MVP)
- Paid marketplace for plans
- Wearable integrations beyond basic steps/calories
- Full social media feed (likes/comments only)

---

## Functional Requirements

### Authentication & Accounts
- Users sign up/in (email+password; OAuth later)
- Profile: name, avatar, fitness level, transformation stage
- Admins manage roles, deactivate accounts

### Goals & Programs
- Learners set initial stats (weight, height, age, goal)
- Coaches create structured workout/nutrition programs
- Learners join programs or self-track

### Submissions
- **Workout Log Submission** (sets/reps/weights)
- **Nutrition Submission** (macros, meals)
- **Photo/Video Submission** (progress selfies/clips)
- **Unique: Transformation Replay** — narrated reflection synced with progress timeline

### Feedback & Motivation
- Coaches leave comments, assign badges (e.g., “Super Saiyan Level 1”)
- Learners see streaks, XP, anime-style transformation milestones
- Peer likes/comments

### Analytics & Dashboard
- Learner: current form, XP, progress charts, streaks
- Coach: client stats, recent submissions
- Admin: usage metrics, moderation

### Notifications
- Daily anime-style motivational reminders
- Alerts for missed streaks, feedback, milestones

### Admin & Ops
- Manage users/roles
- Configure XP thresholds for transformations
- Audit logs

---

## Non-Functional Requirements
- **Security**: role-based access, private storage for media
- **Performance**: instant stats updates, media uploads processed <1 min
- **Reliability**: streaks and XP updates never lost
- **Usability**: anime-inspired UI, accessible and mobile-friendly
- **Observability**: logs, error tracking, analytics
- **Privacy**: health data protected, export/delete on request

---

## User Stories

### Learner
- As a learner, I want to log workouts and see XP so I stay motivated
- As a learner, I want to upload a Transformation Replay to reflect on my journey
- As a learner, I want to see my anime form evolve as I progress
- As a learner, I want daily motivational reminders to stay on track

### Coach
- As a coach, I want to assign plans so learners follow structured training
- As a coach, I want to review Transformation Replays and give feedback
- As a coach, I want to see analytics of client progress to adjust programs

### Admin
- As an admin, I want to manage users and roles to keep the app safe
- As an admin, I want to audit submissions for moderation

---

## Acceptance Criteria
- Creating a workout plan saves successfully
- Learner logs workout → XP gained and level updated instantly
- Transformation Replay stores media, transcript, and synced stats
- Dashboard updates Saiyan form when XP threshold crossed
- Missed streaks trigger notifications

---

## Unique Submission Type: Transformation Replay
**What it is**: A hybrid submission where learners upload narrated clips/photos tied to their stats timeline.

**Why**:
- Encourages reflection and storytelling
- Adds motivation through anime “training arc” vibe
- Rewards effort beyond raw stats

**How (MVP)**:
1. Learner records/upload reflection with progress photo
2. System overlays narration with stats chart
3. Transcript + keyphrase extraction
4. Coaches scrub timeline and leave feedback
5. Extra XP bonus for Replay submissions
