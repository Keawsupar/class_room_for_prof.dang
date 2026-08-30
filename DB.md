# Class Signal Database Specification & SQL Queries (DB.md)

This document contains the complete database schema, PostgreSQL DDL (Data Definition Language), index optimization strategies, foreign key constraints, and critical SQL queries for the **Class Signal** interactive virtual classroom platform.

---

## 1. Database Architecture & Technology

- **RDBMS Engine:** PostgreSQL 15+ / 16+
- **In-Memory Cache & State:** Redis 7+ (Session Presence, Real-time Seats & Ephemeral Signals)
- **Primary Key Strategy:** UUID v4 (`gen_random_uuid()`)
- **JSON Support:** `JSONB` for Avatar customizations, Room layouts, and Poll options

---

## 2. PostgreSQL DDL (Schema & Tables Creation)

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ============================================================================
-- ENUM TYPES
-- ============================================================================

CREATE TYPE user_role_enum AS ENUM (
    'STUDENT',
    'TEACHER',
    'STAFF',
    'ADMIN'
);

CREATE TYPE membership_status_enum AS ENUM (
    'PENDING',
    'ACTIVE',
    'REVOKED',
    'REJECTED'
);

CREATE TYPE slide_status_enum AS ENUM (
    'PROCESSING',
    'READY',
    'FAILED'
);

CREATE TYPE reaction_type_enum AS ENUM (
    'TOO_FAST',
    'TOO_SLOW',
    'CONFUSED',
    'UNDERSTAND',
    'HAND_RAISE',
    'EMOJI_HEART',
    'EMOJI_THUMBSUP',
    'EMOJI_CLAP'
);

-- ============================================================================
-- 1. USERS & PROFILES TABLE
-- ============================================================================

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NULL,
    password_hash VARCHAR(255) NULL,
    display_name VARCHAR(100) NOT NULL,
    role user_role_enum NOT NULL DEFAULT 'STUDENT',
    avatar_config JSONB NOT NULL DEFAULT '{
        "skinColor": "#f8d9b5",
        "hairStyle": "short",
        "hairColor": "#2c221e",
        "outfitStyle": "hoodie",
        "outfitColor": "#3b82f6",
        "accessory": "none"
    }'::jsonb,
    is_guest BOOLEAN NOT NULL DEFAULT FALSE,
    refresh_token_hash VARCHAR(255) NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ============================================================================
-- 2. SCHOOLS TABLE
-- ============================================================================

CREATE TABLE schools (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    description TEXT NULL,
    logo_url TEXT NULL,
    join_code VARCHAR(32) UNIQUE NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_by UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ============================================================================
-- 3. SCHOOL MEMBERSHIPS (RBAC per School)
-- ============================================================================

CREATE TABLE school_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID NOT NULL REFERENCES schools(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role user_role_enum NOT NULL DEFAULT 'STUDENT',
    status membership_status_enum NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_school_user UNIQUE (school_id, user_id)
);

-- ============================================================================
-- 4. COURSES TABLE
-- ============================================================================

CREATE TABLE courses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID NOT NULL REFERENCES schools(id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    code VARCHAR(50) NULL,
    description TEXT NULL,
    created_by UUID REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ============================================================================
-- 5. CLASS SESSIONS (Live Virtual Classrooms)
-- ============================================================================

CREATE TABLE class_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID NOT NULL REFERENCES schools(id) ON DELETE CASCADE,
    course_id UUID NULL REFERENCES courses(id) ON DELETE SET NULL,
    teacher_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    title VARCHAR(200) NOT NULL,
    join_slug VARCHAR(64) UNIQUE NOT NULL,
    access_code VARCHAR(64) NULL,
    is_locked BOOLEAN NOT NULL DEFAULT FALSE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    room_layout JSONB NOT NULL DEFAULT '{
        "grid": {"rows": 12, "cols": 18},
        "desks": [],
        "podium": {"x": 8, "y": 1},
        "spawnPoint": {"x": 8, "y": 11}
    }'::jsonb,
    started_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMPTZ NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ============================================================================
-- 6. SLIDE SETS & SLIDES
-- ============================================================================

CREATE TABLE slide_sets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    status slide_status_enum NOT NULL DEFAULT 'READY',
    total_pages INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE slides (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slide_set_id UUID NOT NULL REFERENCES slide_sets(id) ON DELETE CASCADE,
    order_index INT NOT NULL,
    image_url TEXT NOT NULL,
    notes TEXT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_slide_order UNIQUE (slide_set_id, order_index)
);

-- ============================================================================
-- 7. POLL TEMPLATES & LIVE POLLS
-- ============================================================================

CREATE TABLE poll_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id UUID NULL REFERENCES courses(id) ON DELETE CASCADE,
    class_session_id UUID NULL REFERENCES class_sessions(id) ON DELETE CASCADE,
    title VARCHAR(200) NOT NULL,
    question TEXT NOT NULL,
    options_json JSONB NOT NULL, -- e.g. ["Option A", "Option B", "Option C"]
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE polls (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    class_session_id UUID NOT NULL REFERENCES class_sessions(id) ON DELETE CASCADE,
    question TEXT NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_revealed BOOLEAN NOT NULL DEFAULT FALSE,
    duration_sec INT NOT NULL DEFAULT 30,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    closed_at TIMESTAMPTZ NULL
);

CREATE TABLE poll_options (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    poll_id UUID NOT NULL REFERENCES polls(id) ON DELETE CASCADE,
    label VARCHAR(255) NOT NULL,
    order_index INT NOT NULL,
    is_correct BOOLEAN NULL DEFAULT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_poll_option_order UNIQUE (poll_id, order_index)
);

CREATE TABLE poll_votes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    poll_id UUID NOT NULL REFERENCES polls(id) ON DELETE CASCADE,
    option_id UUID NOT NULL REFERENCES poll_options(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    voted_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_poll_user_vote UNIQUE (poll_id, user_id)
);

-- ============================================================================
-- 8. CLASSROOM CHAT MESSAGES
-- ============================================================================

CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    class_session_id UUID NOT NULL REFERENCES class_sessions(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    channel VARCHAR(32) NOT NULL DEFAULT 'general', -- 'general' | 'staff'
    content TEXT NOT NULL,
    reply_to_id UUID NULL REFERENCES chat_messages(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- ============================================================================
-- 9. POST-CLASS EVALUATIONS
-- ============================================================================

CREATE TABLE session_evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    class_session_id UUID NOT NULL REFERENCES class_sessions(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    rating INT NOT NULL CHECK (rating >= 1 AND rating <= 5),
    speed_score INT NOT NULL CHECK (speed_score >= 1 AND speed_score <= 5), -- 1: Too slow, 3: Perfect, 5: Too fast
    feedback_text TEXT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_session_user_eval UNIQUE (class_session_id, user_id)
);

-- ============================================================================
-- 10. SCHOOL FEED & ANNOUNCEMENTS
-- ============================================================================

CREATE TABLE school_feed_posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID NOT NULL REFERENCES schools(id) ON DELETE CASCADE,
    author_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    images JSONB NOT NULL DEFAULT '[]'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

---

## 3. Performance Indexes (Index Strategies)

```sql
-- Users Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- School & Membership Indexes
CREATE INDEX idx_schools_join_code ON schools(join_code);
CREATE INDEX idx_school_members_user_id ON school_members(user_id);
CREATE INDEX idx_school_members_school_id ON school_members(school_id);
CREATE INDEX idx_school_members_status ON school_members(status);

-- Class Sessions Indexes
CREATE INDEX idx_class_sessions_join_slug ON class_sessions(join_slug);
CREATE INDEX idx_class_sessions_school_id ON class_sessions(school_id);
CREATE INDEX idx_class_sessions_teacher_id ON class_sessions(teacher_id);
CREATE INDEX idx_class_sessions_is_active ON class_sessions(is_active);

-- Slides Indexes
CREATE INDEX idx_slides_slide_set_order ON slides(slide_set_id, order_index);

-- Polls & Votes Indexes
CREATE INDEX idx_polls_session_active ON polls(class_session_id, is_active);
CREATE INDEX idx_poll_options_poll_id ON poll_options(poll_id);
CREATE INDEX idx_poll_votes_poll_option ON poll_votes(poll_id, option_id);

-- Chat Messages Indexes
CREATE INDEX idx_chat_messages_session_channel ON chat_messages(class_session_id, channel, created_at ASC);

-- Evaluations Indexes
CREATE INDEX idx_session_evaluations_session ON session_evaluations(class_session_id);
```

---

## 4. Key Application SQL Queries

### 4.1 Authentication & User Queries

#### Register or Find User
```sql
-- Register new user
INSERT INTO users (email, password_hash, display_name, role, avatar_config)
VALUES ($1, $2, $3, $4, $5::jsonb)
RETURNING id, email, display_name, role, avatar_config, created_at;

-- Find user by email
SELECT id, email, password_hash, display_name, role, avatar_config, is_guest
FROM users
WHERE email = $1;

-- Get current user profile with active school memberships
SELECT 
    u.id, 
    u.email, 
    u.display_name, 
    u.role, 
    u.avatar_config,
    COALESCE(
        json_agg(
            json_build_object(
                'schoolId', s.id,
                'schoolName', s.name,
                'memberRole', sm.role,
                'status', sm.status
            )
        ) FILTER (WHERE s.id IS NOT NULL), '[]'
    ) AS memberships
FROM users u
LEFT JOIN school_members sm ON u.id = sm.user_id AND sm.status = 'ACTIVE'
LEFT JOIN schools s ON sm.school_id = s.id
WHERE u.id = $1
GROUP BY u.id;

-- Update Avatar Customization
UPDATE users
SET avatar_config = $2::jsonb, updated_at = CURRENT_TIMESTAMP
WHERE id = $1
RETURNING id, avatar_config;
```

---

### 4.2 School & Course Queries

#### Join School by Code
```sql
-- Join a school using its unique code
WITH target_school AS (
    SELECT id FROM schools WHERE join_code = $1 AND is_active = TRUE
)
INSERT INTO school_members (school_id, user_id, role, status)
SELECT id, $2, 'STUDENT', 'ACTIVE'
FROM target_school
ON CONFLICT (school_id, user_id) 
DO UPDATE SET status = 'ACTIVE', updated_at = CURRENT_TIMESTAMP
RETURNING id, school_id, user_id, role, status;
```

#### List Courses with Active Session Count
```sql
SELECT 
    c.id,
    c.title,
    c.code,
    c.description,
    c.created_at,
    COUNT(DISTINCT s.id) FILTER (WHERE s.is_active = TRUE) AS active_sessions_count,
    COUNT(DISTINCT ss.id) AS slide_sets_count
FROM courses c
LEFT JOIN class_sessions s ON c.id = s.course_id
LEFT JOIN slide_sets ss ON c.id = ss.course_id
WHERE c.school_id = $1
GROUP BY c.id
ORDER BY c.created_at DESC;
```

---

### 4.3 Class Session & Classroom Join Queries

#### Resolve Join Slug & Validate Access
```sql
SELECT 
    cs.id AS session_id,
    cs.title AS session_title,
    cs.school_id,
    cs.teacher_id,
    cs.join_slug,
    cs.access_code,
    cs.is_locked,
    cs.is_active,
    cs.room_layout,
    u.display_name AS teacher_name,
    s.name AS school_name
FROM class_sessions cs
JOIN users u ON cs.teacher_id = u.id
JOIN schools s ON cs.school_id = s.id
WHERE cs.join_slug = $1 AND cs.is_active = TRUE;
```

#### Start / End Class Session
```sql
-- Start Session
INSERT INTO class_sessions (school_id, course_id, teacher_id, title, join_slug, access_code, room_layout)
VALUES ($1, $2, $3, $4, $5, $6, $7::jsonb)
RETURNING id, join_slug, started_at;

-- End Session
UPDATE class_sessions
SET is_active = FALSE, ended_at = CURRENT_TIMESTAMP, updated_at = CURRENT_TIMESTAMP
WHERE id = $1 AND teacher_id = $2
RETURNING id, started_at, ended_at;
```

---

### 4.4 Live Poll Queries

#### Create Poll with Multiple Options (Transaction)
```sql
-- 1. Insert Poll
INSERT INTO polls (class_session_id, question, duration_sec, is_active, is_revealed)
VALUES ($1, $2, $3, TRUE, FALSE)
RETURNING id, question, duration_sec, created_at;

-- 2. Insert Poll Options (Batch)
INSERT INTO poll_options (poll_id, label, order_index)
VALUES 
    ($1, 'Option 1', 1),
    ($1, 'Option 2', 2),
    ($1, 'Option 3', 3)
RETURNING id, poll_id, label, order_index;
```

#### Cast Vote (Atomic Upsert)
```sql
INSERT INTO poll_votes (poll_id, option_id, user_id)
VALUES ($1, $2, $3)
ON CONFLICT (poll_id, user_id)
DO UPDATE SET option_id = EXCLUDED.option_id, voted_at = CURRENT_TIMESTAMP
RETURNING id, poll_id, option_id, user_id, voted_at;
```

#### Calculate Real-Time Poll Tally & Percentages
```sql
SELECT 
    po.id AS option_id,
    po.label,
    po.order_index,
    COUNT(pv.id)::INT AS vote_count,
    ROUND(
        COALESCE(
            COUNT(pv.id)::NUMERIC / NULLIF(SUM(COUNT(pv.id)) OVER (), 0) * 100, 
            0
        ), 1
    ) AS vote_percentage
FROM poll_options po
LEFT JOIN poll_votes pv ON po.id = pv.option_id
WHERE po.poll_id = $1
GROUP BY po.id, po.label, po.order_index
ORDER BY po.order_index ASC;
```

---

### 4.5 Chat & Messaging Queries

#### Get Paginated Chat Messages with Sender Avatars
```sql
SELECT 
    cm.id,
    cm.content,
    cm.channel,
    cm.reply_to_id,
    cm.created_at,
    json_build_object(
        'id', u.id,
        'displayName', u.display_name,
        'role', u.role,
        'avatarConfig', u.avatar_config
    ) AS sender
FROM chat_messages cm
JOIN users u ON cm.user_id = u.id
WHERE cm.class_session_id = $1 
  AND cm.channel = $2 -- 'general' or 'staff'
  AND ($3::TIMESTAMPTZ IS NULL OR cm.created_at < $3)
ORDER BY cm.created_at DESC
LIMIT 50;
```

---

### 4.6 Post-Class Evaluation & Summary Analytics

#### Submit Post-Class Evaluation
```sql
INSERT INTO session_evaluations (class_session_id, user_id, rating, speed_score, feedback_text)
VALUES ($1, $2, $3, $4, $5)
ON CONFLICT (class_session_id, user_id)
DO UPDATE SET 
    rating = EXCLUDED.rating,
    speed_score = EXCLUDED.speed_score,
    feedback_text = EXCLUDED.feedback_text,
    created_at = CURRENT_TIMESTAMP
RETURNING id, rating, speed_score, feedback_text;
```

#### Session Analytics & Summary Report
```sql
SELECT 
    cs.id AS session_id,
    cs.title,
    cs.started_at,
    cs.ended_at,
    EXTRACT(EPOCH FROM (cs.ended_at - cs.started_at)) / 60 AS duration_minutes,
    COUNT(DISTINCT se.user_id) AS total_evaluations,
    ROUND(AVG(se.rating), 2) AS average_rating,
    ROUND(AVG(se.speed_score), 2) AS average_speed_score, -- 3 is optimal speed
    COUNT(DISTINCT p.id) AS total_polls_conducted,
    COUNT(DISTINCT pv.id) AS total_poll_votes,
    COUNT(DISTINCT cm.id) AS total_chat_messages
FROM class_sessions cs
LEFT JOIN session_evaluations se ON cs.id = se.class_session_id
LEFT JOIN polls p ON cs.id = p.class_session_id
LEFT JOIN poll_votes pv ON p.id = pv.poll_id
LEFT JOIN chat_messages cm ON cs.id = cm.class_session_id
WHERE cs.id = $1
GROUP BY cs.id;
```

---

## 5. Redis Real-Time State Key Schema

For high-throughput, low-latency live classroom interactions, Redis is utilized alongside PostgreSQL:

| Key Pattern | Type | TTL | Description |
|---|---|---|---|
| `room:{sessionId}:presence` | Hash (`userId` -> JSON) | 6 hours | Active connected users, roles, and coordinates |
| `room:{sessionId}:seats` | Hash (`seatId` -> `userId`) | 6 hours | Occupied desk seats |
| `room:{sessionId}:lock` | String (`true`/`false`) | 6 hours | Room lock state |
| `room:{sessionId}:slide` | Hash (`slideSetId`, `pageIndex`) | 6 hours | Current active slide and page |
| `room:{sessionId}:signals` | Hash (`userId` -> `reactionType`) | 30 seconds | Active ephemeral reactions & speed feedback |
| `room:{sessionId}:poll:active` | String (`pollId`) | 1 hour | Currently running poll ID |

### Redis Sample Commands
```redis
-- Record user entering room
HSET room:01a04b43:presence user-123 '{"x": 4, "y": 8, "name": "John", "role": "STUDENT"}'

-- Take seat atomically (if not occupied)
HSETNX room:01a04b43:seats desk_row2_col3 user-123

-- Release seat
HDEL room:01a04b43:seats desk_row2_col3

-- Set ephemeral speed signal (auto expires in 15 seconds)
HSET room:01a04b43:signals user-123 "TOO_FAST"
EXPIRE room:01a04b43:signals 15
```
