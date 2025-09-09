# Basic Data Model Diagram

```mermaid
erDiagram
  USERS ||--o{ SUBMISSIONS : makes
  USERS ||--o{ PROGRAMS : follows
  PROGRAMS ||--o{ WORKOUTS : contains
  PROGRAMS ||--o{ NUTRITION_PLANS : contains
  SUBMISSIONS ||--o{ FEEDBACK : gets
  USERS ||--o{ BADGES : earns
  USERS ||--o{ TRANSFORMATIONS : unlocks

  USERS {
    uuid id PK
    string name
    string email UNIQUE
    enum role "learner|coach|admin"
    string avatarUrl
    int xp
    int currentFormLevel
    datetime createdAt
  }

  PROGRAMS {
    uuid id PK
    string title
    uuid coachId FK
    text description
    datetime createdAt
  }

  WORKOUTS {
    uuid id PK
    uuid programId FK
    string exercise
    int sets
    int reps
    float weight
  }

  NUTRITION_PLANS {
    uuid id PK
    uuid programId FK
    int calories
    int protein
    int carbs
    int fats
  }

  SUBMISSIONS {
    uuid id PK
    uuid userId FK
    enum type "workout|nutrition|photo|replay"
    json data
    datetime createdAt
  }

  FEEDBACK {
    uuid id PK
    uuid submissionId FK
    uuid coachId FK
    text comments
    string badgeAwarded
    datetime createdAt
  }

  BADGES {
    uuid id PK
    string name
    string description
    string iconUrl
  }

  TRANSFORMATIONS {
    uuid id PK
    uuid userId FK
    int formLevel
    datetime unlockedAt
  }
```
