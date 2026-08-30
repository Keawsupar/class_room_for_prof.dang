# Class Signal (Interactive Virtual Classroom) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a real-time 2D interactive virtual classroom web application (clone of Class Signal: https://class-signal.sicrtech.com) featuring a virtual classroom floor map with customizable avatars, interactive computer desks/seats, live slide presentations with dual presenter/student view, real-time speed & comprehension signals, live polls with real-time tally bars, categorized chat (general & staff-only), and complete school/course/session management.

**Architecture:** Modern full-stack architecture with a Real-Time Backend (Node.js/NestJS or Go/.NET with WebSocket/SignalR protocol) and an Interactive Single Page Application (Angular 18+ / React with Canvas / SVG / PixiJS for 2D floor rendering). State persistence with PostgreSQL (Relational Data) and Redis (Live session presence, seat reservations, and low-latency cache).

**Tech Stack:**
- **Frontend:** Angular 18+ (Signals, Standalone Components) or React 18+ (Zustand / TanStack Query), TailwindCSS, HTML5 Canvas / Konva / PixiJS (2D Classroom Floor & Desks).
- **Backend:** NestJS (TypeScript) or .NET 8 / Go (WebSockets / SignalR Hubs, REST API).
- **Database & Cache:** PostgreSQL (Prisma ORM or TypeORM), Redis (Pub/Sub & Room State Cache).
- **Real-Time Layer:** WebSockets / SignalR (`/hubs/classroom`) with binary / JSON transports.
- **Testing:** Vitest / Jest (Backend Unit/Integration), Playwright / Cypress (E2E), Component Tests.

---

## 1. System Architecture & Module Overview

```
+-----------------------------------------------------------------------------------+
|                                  CLIENT (WEB UI)                                 |
|  +-------------------+  +--------------------+  +-------------------------------+ |
|  | Auth & Onboarding |  | School & Dashboard |  |   Interactive Classroom Map   | |
|  | - Student/Teacher |  | - Course Manager   |  |   - 2D Canvas Seat/Floor View | |
|  | - Guest Setup     |  | - Session Manager  |  |   - Character/Avatar Mover    | |
|  +-------------------+  +--------------------+  +-------------------------------+ |
|  +-------------------+  +--------------------+  +-------------------------------+ |
|  | Live Polling & UI |  | Slide Presentation |  | Real-Time Signals & Chat      | |
|  | - Live Poll Bar   |  | - Dual Presenter   |  | - Speed & Emoji Reactions     | |
|  | - Vote & Reveal   |  | - Slide Sync Hub   |  | - General / Staff Chat        | |
|  +-------------------+  +--------------------+  +-------------------------------+ |
+------------------------------------------+----------------------------------------+
                                           |
                              HTTP / REST  |  WebSocket / SignalR
                                           v
+------------------------------------------+----------------------------------------+
|                                BACKEND SERVICES                                   |
|  +---------------------------------------+  +-----------------------------------+ |
|  |            REST API Gateways          |  |         SignalR / WS Hub          | |
|  | - Auth (JWT & Refresh Token)          |  | - ClassroomHub (/hubs/classroom)  | |
|  | - Schools & Memberships API           |  | - Presence & Movement Sync        | |
|  | - Class Sessions & Courses API        |  | - Seat Allocation & Locking       | |
|  | - Poll Templates & Evaluations API    |  | - Live Polls & Slide Sync         | |
|  +---------------------------------------+  +-----------------------------------+ |
+------------------------------------------+----------------------------------------+
                                           |
                                           v
+-----------------------------------------------------------------------------------+
|                               PERSISTENCE & STATE                                 |
|  +---------------------------------------+  +-----------------------------------+ |
|  |          PostgreSQL Database          |  |            Redis Engine           | |
|  | - Users, Avatars, Roles               |  | - Live Room Session State         | |
|  | - Schools, Members, Invite Codes      |  | - Active Seats & Coordinates      | |
|  | - Courses, Sessions, Slides, Polls   |  | - Real-time Reaction Counters     | |
|  +---------------------------------------+  +-----------------------------------+ |
+-----------------------------------------------------------------------------------+
```

---

## 2. Real-Time Protocol Specification (`/hubs/classroom`)

### 2.1 Client -> Server Invokes (Actions)

| Method | Parameters | Description |
|---|---|---|
| `JoinClassroom` | `classroomId: string, password?: string, guestCode?: string` | Join the real-time classroom session |
| `Move` | `x: number, y: number, direction: string` | Move avatar coordinate on floor |
| `TakeSeat` | `seatId: string` | Occupy an interactive desk/seat |
| `LeaveSeat` | *none* | Vacate current desk/seat |
| `SendReaction` | `reactionType: string` (e.g. `too_fast`, `too_slow`, `confused`, `understand`, `hand_raise`, `heart`) | Send a live reaction signal |
| `ClearReaction` | *none* | Clear self reaction |
| `ClearReactionFor` | `studentId: string` | Teacher/Staff clears a student reaction |
| `CreatePoll` | `question: string, options: string[], durationSeconds?: number` | Teacher creates a quick or custom poll |
| `OpenPollFromTemplate` | `templateId: string` | Launch a pre-configured poll template |
| `CastVote` | `pollId: string, optionId: string` | Student submits poll answer |
| `RevealPollResults` | `pollId: string` | Teacher reveals aggregated voting results |
| `ClosePoll` | `pollId: string` | Teacher terminates the poll |
| `SelectSlideSet` | `slideSetId: string` | Teacher selects active slide deck |
| `AdvanceSlide` | `slideIndex: number` | Teacher syncs current slide page |
| `SendChatMessage` | `content: string, channel: 'general' | 'staff', replyToId?: string` | Send chat message with optional mentions |
| `SetRoomLock` | `locked: boolean` | Teacher locks/unlocks room entry |
| `KickStudent` | `studentId: string` | Teacher removes a participant |
| `EndClass` | *none* | Teacher ends session and triggers evaluation modal |

### 2.2 Server -> Client Events (`.on`)

| Event Name | Payload Structure | Trigger |
|---|---|---|
| `PresenceJoined` | `{ user: UserProfile, role: string, position: {x, y}, seatId?: string }` | Participant enters classroom |
| `PresenceLeft` | `{ userId: string }` | Participant disconnects or leaves |
| `AvatarMoved` | `{ userId: string, x: number, y: number, direction: string }` | Participant moves avatar |
| `SeatTaken` | `{ seatId: string, userId: string, user: UserProfile }` | Seat occupied |
| `SeatCleared` | `{ seatId: string, userId: string }` | Seat vacated |
| `ReactionShown` | `{ userId: string, reactionType: string, timestamp: string }` | Reaction triggered |
| `ReactionCleared` | `{ userId: string }` | Reaction removed |
| `PollOpened` | `{ pollId: string, question: string, options: PollOption[], durationSeconds: number }` | Poll starts |
| `PollTallyUpdated` | `{ pollId: string, totalVotes: number, optionCounts: Record<string, number> }` | Vote received |
| `PollResultsRevealed` | `{ pollId: string, results: PollResultSummary }` | Results published |
| `PollClosed` | `{ pollId: string }` | Poll ends |
| `SlideSetSelected` | `{ slideSet: SlideSetSummary }` | Active slide set changed |
| `SlideChanged` | `{ currentSlideIndex: number, totalSlides: number, slideUrl: string }` | Slide page navigated |
| `SlideSetReady` / `SlideSetFailed` | `{ slideSetId: string, status: string }` | Slide deck processing status |
| `ChatMessageReceived` | `{ id: string, sender: UserProfile, content: string, channel: string, createdAt: string }` | New chat message |
| `RoomLockChanged` | `{ isLocked: boolean }` | Room lock toggle |
| `KickedByTeacher` | `{ reason?: string }` | Targeted student kicked |
| `KickedRoomLocked` | `{ reason?: string }` | Non-member removed on lock |
| `ClassEnded` | `{ sessionSummaryId: string, evaluationRequired: boolean }` | Session concluded |

---

## 3. Database Schema (PostgreSQL + Prisma)

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

enum Role {
  STUDENT
  TEACHER
  STAFF
  ADMIN
}

enum ReactionType {
  TOO_FAST
  TOO_SLOW
  CONFUSED
  UNDERSTAND
  HAND_RAISE
  EMOJI_HEART
  EMOJI_THUMBSUP
  EMOJI_CLAP
}

model User {
  id           String       @id @default(uuid())
  email        String?      @unique
  passwordHash String?
  displayName  String
  role         Role         @default(STUDENT)
  avatarConfig Json?        // Skin, hair, clothing, accessory properties
  isGuest      Boolean      @default(false)
  createdAt    DateTime     @default(now())
  updatedAt    DateTime     @updatedAt

  memberships  SchoolMember[]
  hostedSessions ClassSession[] @relation("TeacherSessions")
  chatMessages ChatMessage[]
  pollVotes    PollVote[]
  evaluations  SessionEvaluation[]
}

model School {
  id          String         @id @default(uuid())
  name        String
  description String?
  logoUrl     String?
  joinCode    String         @unique
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  members     SchoolMember[]
  courses     Course[]
  sessions    ClassSession[]
  feedPosts   SchoolFeedPost[]
}

model SchoolMember {
  id        String   @id @default(uuid())
  schoolId  String
  userId    String
  role      Role     @default(STUDENT)
  status    String   @default("ACTIVE") // PENDING, ACTIVE, REVOKED
  createdAt DateTime @default(now())

  school    School   @relation(fields: [schoolId], references: [id], onDelete: Cascade)
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([schoolId, userId])
}

model Course {
  id          String         @id @default(uuid())
  schoolId    String
  title       String
  description String?
  code        String?
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  school      School         @relation(fields: [schoolId], references: [id], onDelete: Cascade)
  sessions    ClassSession[]
  slideSets   SlideSet[]
}

model ClassSession {
  id             String       @id @default(uuid())
  schoolId       String
  courseId       String?
  teacherId      String
  title          String
  joinSlug       String       @unique
  accessCode     String?
  isLocked       Boolean      @default(false)
  isActive       Boolean      @default(true)
  roomLayoutJson Json         // Grid size, desk coordinates, obstacles, spawn points
  startedAt      DateTime     @default(now())
  endedAt        DateTime?

  school         School       @relation(fields: [schoolId], references: [id], onDelete: Cascade)
  course         Course?      @relation(fields: [courseId], references: [id], onDelete: SetNull)
  teacher        User         @relation("TeacherSessions", fields: [teacherId], references: [id])
  
  polls          Poll[]
  pollTemplates  PollTemplate[]
  chatMessages   ChatMessage[]
  evaluations    SessionEvaluation[]
}

model SlideSet {
  id        String   @id @default(uuid())
  courseId  String
  title     String
  status    String   @default("READY") // PROCESSING, READY, FAILED
  slides    Slide[]
  createdAt DateTime @default(now())

  course    Course   @relation(fields: [courseId], references: [id], onDelete: Cascade)
}

model Slide {
  id         String   @id @default(uuid())
  slideSetId String
  orderIndex Int
  imageUrl   String
  slideSet   SlideSet @relation(fields: [slideSetId], references: [id], onDelete: Cascade)
}

model PollTemplate {
  id             String       @id @default(uuid())
  classSessionId String?
  title          String
  question       String
  optionsJson    Json         // Array of string labels
  createdAt      DateTime     @default(now())

  classSession   ClassSession? @relation(fields: [classSessionId], references: [id], onDelete: Cascade)
}

model Poll {
  id             String       @id @default(uuid())
  classSessionId String
  question       String
  isActive       Boolean      @default(true)
  isRevealed     Boolean      @default(false)
  durationSec    Int          @default(30)
  createdAt      DateTime     @default(now())
  closedAt       DateTime?

  classSession   ClassSession @relation(fields: [classSessionId], references: [id], onDelete: Cascade)
  options        PollOption[]
  votes          PollVote[]
}

model PollOption {
  id        String     @id @default(uuid())
  pollId    String
  label     String
  order     Int
  poll      Poll       @relation(fields: [pollId], references: [id], onDelete: Cascade)
  votes     PollVote[]
}

model PollVote {
  id        String     @id @default(uuid())
  pollId    String
  optionId  String
  userId    String
  createdAt DateTime   @default(now())

  poll      Poll       @relation(fields: [pollId], references: [id], onDelete: Cascade)
  option    PollOption @relation(fields: [optionId], references: [id], onDelete: Cascade)
  user      User       @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([pollId, userId])
}

model ChatMessage {
  id             String       @id @default(uuid())
  classSessionId String
  userId         String
  channel        String       @default("general") // "general" | "staff"
  content        String
  createdAt      DateTime     @default(now())

  classSession   ClassSession @relation(fields: [classSessionId], references: [id], onDelete: Cascade)
  user           User         @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model SessionEvaluation {
  id             String       @id @default(uuid())
  classSessionId String
  userId         String
  rating         Int          // 1 to 5
  feedbackText   String?
  speedScore     Int?         // 1 (Too slow) to 5 (Too fast)
  createdAt      DateTime     @default(now())

  classSession   ClassSession @relation(fields: [classSessionId], references: [id], onDelete: Cascade)
  user           User         @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([classSessionId, userId])
}

model SchoolFeedPost {
  id        String   @id @default(uuid())
  schoolId  String
  authorId  String
  content   String
  images    String[]
  createdAt DateTime @default(now())

  school    School   @relation(fields: [schoolId], references: [id], onDelete: Cascade)
}
```

---

## 4. REST API Specification

### Authentication & Profiles
- `POST /api/auth/register/teacher` - Register a teacher account (Email, Password, Name).
- `POST /api/auth/register/student` - Register a student account.
- `POST /api/auth/login` - Authenticate user, return JWT + Refresh Cookie.
- `POST /api/auth/refresh` - Refresh access token using httpOnly refresh token.
- `POST /api/auth/logout` - Invalidate session & clear cookies.
- `GET  /api/users/me` - Get profile, role, avatar data.
- `PATCH /api/users/me/avatar` - Update avatar customization (skin, hair, clothes).
- `POST /api/guests` - Instant guest account creation with display name.
- `GET  /api/guests/me` - Get guest session info.

### Schools & Courses
- `GET  /api/schools` - List user enrolled/managed schools.
- `POST /api/schools` - Create school (Name, Logo, Join Code).
- `GET  /api/schools/:id` - School profile and stats.
- `POST /api/schools/join-by-code` - Join school with code.
- `GET  /api/schools/:id/members` - List school members & pending join requests.
- `POST /api/schools/:id/join-requests/:reqId/approve` - Approve join request.
- `POST /api/schools/:id/courses` - Create course in school.
- `GET  /api/schools/:id/courses` - List courses.
- `POST /api/courses/:id/slides` - Upload slide set (PDF/Images).

### Class Sessions & Live Classroom
- `POST /api/schools/:id/class-sessions` - Create new live classroom session.
- `GET  /api/class-sessions/join/:slug` - Validate join link, return room metadata.
- `GET  /api/class-sessions/:id/summary` - Post-class attendance and analytics.
- `POST /api/class-sessions/:id/evaluations` - Submit post-class feedback.
- `GET  /api/class-sessions/:id/poll-templates` - Get stored poll templates.
- `POST /api/class-sessions/:id/poll-templates` - Save new poll template.

---

## 5. Implementation Tasks Breakdown

### Phase 1: Project Setup, Database & Core Auth

#### Task 1: Repository Scaffolding & Database Setup
**Files:**
- Create: `backend/package.json`
- Create: `backend/prisma/schema.prisma`
- Create: `backend/src/main.ts`
- Create: `backend/src/app.module.ts`
- Create: `backend/src/database/prisma.service.ts`
- Test: `backend/test/database.spec.ts`

**Interfaces:**
- Produces: `PrismaService` for database connection, Prisma client with initialized models.

- [ ] **Step 1: Write database connection test**
```typescript
import { PrismaService } from '../src/database/prisma.service';

describe('PrismaService', () => {
  it('should connect to the database successfully', async () => {
    const prisma = new PrismaService();
    await expect(prisma.$connect()).resolves.not.toThrow();
    await prisma.$disconnect();
  });
});
```
- [ ] **Step 2: Run test to verify failure**
Run: `npm test backend/test/database.spec.ts` (Expected: FAIL - service not implemented)
- [ ] **Step 3: Implement Prisma schema & PrismaService**
- [ ] **Step 4: Run migration and test to verify pass**
Run: `npx prisma migrate dev --name init && npm test backend/test/database.spec.ts` (Expected: PASS)
- [ ] **Step 5: Commit**
`git add . && git commit -m "chore: setup backend scaffolding and prisma database schema"`

---

#### Task 2: Authentication Module (JWT + Refresh + Role Guard)
**Files:**
- Create: `backend/src/auth/auth.controller.ts`
- Create: `backend/src/auth/auth.service.ts`
- Create: `backend/src/auth/jwt.strategy.ts`
- Create: `backend/src/auth/guards/roles.guard.ts`
- Test: `backend/test/auth.spec.ts`

**Interfaces:**
- Produces: `POST /api/auth/register/teacher`, `POST /api/auth/register/student`, `POST /api/auth/login`, `POST /api/auth/refresh`, `GET /api/users/me`

- [ ] **Step 1: Write Auth integration tests (register, login, token refresh)**
- [ ] **Step 2: Run tests to verify failure**
- [ ] **Step 3: Implement AuthService and AuthController with bcrypt & JWT**
- [ ] **Step 4: Verify all auth tests pass**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(auth): implement authentication and user registration"`

---

### Phase 2: School, Course & Session Management

#### Task 3: School & Course Management Endpoints
**Files:**
- Create: `backend/src/schools/schools.controller.ts`
- Create: `backend/src/schools/schools.service.ts`
- Create: `backend/src/courses/courses.controller.ts`
- Create: `backend/src/courses/courses.service.ts`
- Test: `backend/test/schools.spec.ts`

**Interfaces:**
- Produces: School CRUD, Member invitation, Join code generation, Course creation, Slide deck upload.

- [ ] **Step 1: Write tests for School creation and Join Code resolution**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement SchoolsService and CoursesService**
- [ ] **Step 4: Run tests and verify PASS**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(schools): implement school and course management"`

---

#### Task 4: Class Session Lifecycle & Join Link Resolver
**Files:**
- Create: `backend/src/sessions/sessions.controller.ts`
- Create: `backend/src/sessions/sessions.service.ts`
- Test: `backend/test/sessions.spec.ts`

**Interfaces:**
- Produces: `POST /api/schools/:id/class-sessions`, `GET /api/class-sessions/join/:slug`, `GET /api/class-sessions/:id/summary`

- [ ] **Step 1: Write tests for creating session with default room layout and resolving join slug**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement SessionsService with layout generation (2D grid seats)**
- [ ] **Step 4: Run tests to verify PASS**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(sessions): implement session creation and join resolver"`

---

### Phase 3: Real-Time Classroom SignalR / WebSocket Engine

#### Task 5: Classroom Hub Core (Presence & Movement)
**Files:**
- Create: `backend/src/realtime/classroom.hub.ts`
- Create: `backend/src/realtime/room-state.service.ts`
- Create: `backend/src/realtime/dto/realtime-events.dto.ts`
- Test: `backend/test/classroom-hub.spec.ts`

**Interfaces:**
- Consumes: Redis room state cache, JWT auth tokens.
- Produces: `JoinClassroom`, `Move`, `PresenceJoined`, `PresenceLeft`, `AvatarMoved`.

- [ ] **Step 1: Write WebSocket connection & movement sync test**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement ClassroomHub and RoomStateService (Redis/In-Memory state)**
- [ ] **Step 4: Verify test passes with multi-client coordinate sync**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(realtime): implement classroom hub presence and avatar movement"`

---

#### Task 6: Seat Allocation, Locking & Room Moderation
**Files:**
- Modify: `backend/src/realtime/classroom.hub.ts`
- Modify: `backend/src/realtime/room-state.service.ts`
- Test: `backend/test/seat-hub.spec.ts`

**Interfaces:**
- Produces: `TakeSeat`, `LeaveSeat`, `SetRoomLock`, `KickStudent`, `SeatTaken`, `SeatCleared`, `RoomLockChanged`, `KickedByTeacher`.

- [ ] **Step 1: Write test for seat collision prevention and teacher kick action**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement atomic TakeSeat with Redis lock, LeaveSeat, RoomLock, and Kick handling**
- [ ] **Step 4: Verify seat and kick tests pass**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(realtime): implement seat assignment and classroom moderation"`

---

#### Task 7: Real-time Reaction & Speed Feedback Signals
**Files:**
- Modify: `backend/src/realtime/classroom.hub.ts`
- Create: `backend/src/realtime/reaction.service.ts`
- Test: `backend/test/reaction-hub.spec.ts`

**Interfaces:**
- Produces: `SendReaction`, `ClearReaction`, `ClearReactionFor`, `ReactionShown`, `ReactionCleared`.

- [ ] **Step 1: Write test for speed signals (too_fast, too_slow, confused) and auto-expiration**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement ReactionService with broadcast & ephemeral timer**
- [ ] **Step 4: Verify tests pass**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(realtime): implement live reaction and speed signals"`

---

#### Task 8: Live Polls Engine with Real-Time Tally
**Files:**
- Modify: `backend/src/realtime/classroom.hub.ts`
- Create: `backend/src/polls/polls.service.ts`
- Create: `backend/src/polls/polls.controller.ts`
- Test: `backend/test/polls-hub.spec.ts`

**Interfaces:**
- Produces: `CreatePoll`, `CastVote`, `RevealPollResults`, `ClosePoll`, `PollOpened`, `PollTallyUpdated`, `PollResultsRevealed`, `PollClosed`.

- [ ] **Step 1: Write test for live poll lifecycle (creation -> voting -> tally sync -> reveal results)**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement PollsService with atomic vote tally calculation**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(polls): implement live polling and real-time tally engine"`

---

#### Task 9: Dual-Channel Chat System (General & Staff)
**Files:**
- Modify: `backend/src/realtime/classroom.hub.ts`
- Create: `backend/src/chat/chat.service.ts`
- Test: `backend/test/chat-hub.spec.ts`

**Interfaces:**
- Produces: `SendChatMessage`, `ChatMessageReceived` with role filtering (`staff` channel restricted to Teacher & Staff).

- [ ] **Step 1: Write test verifying students cannot read staff channel messages**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement ChatService with channel authorization filters**
- [ ] **Step 4: Verify chat tests pass**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(chat): implement dual-channel chat system with staff privacy"`

---

#### Task 10: Slide Synchronization & Presenter Hub
**Files:**
- Modify: `backend/src/realtime/classroom.hub.ts`
- Create: `backend/src/slides/slides.service.ts`
- Test: `backend/test/slides-hub.spec.ts`

**Interfaces:**
- Produces: `SelectSlideSet`, `AdvanceSlide`, `SlideSetSelected`, `SlideChanged`.

- [ ] **Step 1: Write test for slide advancement and late-joiner slide state synchronization**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement slide sync logic**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(slides): implement real-time slide deck synchronization"`

---

### Phase 4: Frontend Application & UI Components

#### Task 11: Frontend Core Setup, Routing & Auth Store
**Files:**
- Create: `frontend/package.json`
- Create: `frontend/src/app/app.routes.ts`
- Create: `frontend/src/app/core/services/auth.service.ts`
- Create: `frontend/src/app/core/services/signalr.service.ts`
- Create: `frontend/src/app/features/auth/login.component.ts`
- Create: `frontend/src/app/features/auth/register.component.ts`
- Test: `frontend/src/app/core/services/auth.service.spec.ts`

- [ ] **Step 1: Write unit tests for AuthService authentication and token storage**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement AuthService, SignalrService wrapper, and Auth Views**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): setup routing, authentication pages, and SignalR service"`

---

#### Task 12: 2D Avatar / Character Creator Component
**Files:**
- Create: `frontend/src/app/features/character-creator/character-creator.component.ts`
- Create: `frontend/src/app/features/character-creator/avatar-preview.component.ts`
- Test: `frontend/src/app/features/character-creator/character-creator.spec.ts`

- [ ] **Step 1: Write test for avatar configuration state updates (skin, hair, clothes colors)**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement CharacterCreator with live SVG/Canvas preview and palette selectors**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): implement 2D character creator and avatar preview"`

---

#### Task 13: Interactive Classroom 2D Canvas Floor Map & Desks
**Files:**
- Create: `frontend/src/app/features/classroom/classroom.component.ts`
- Create: `frontend/src/app/features/classroom/components/floor-canvas.component.ts`
- Create: `frontend/src/app/features/classroom/components/desk-node.component.ts`
- Create: `frontend/src/app/features/classroom/components/avatar-node.component.ts`
- Test: `frontend/src/app/features/classroom/floor-canvas.spec.ts`

- [ ] **Step 1: Write test for floor map desk click -> take seat and keyboard navigation movement**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement 2D Canvas renderer with desk grid, avatars, seat occupancies, and movement interpolation**
- [ ] **Step 4: Verify floor canvas test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): implement interactive 2D classroom floor and desk system"`

---

#### Task 14: Classroom Live Signals, Poll Bar & Chat Dock
**Files:**
- Create: `frontend/src/app/features/classroom/components/speed-signals.component.ts`
- Create: `frontend/src/app/features/classroom/components/live-poll.component.ts`
- Create: `frontend/src/app/features/classroom/components/chat-dock.component.ts`
- Test: `frontend/src/app/features/classroom/live-poll.spec.ts`

- [ ] **Step 1: Write test for LivePollComponent animation and vote submission**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement Speed Signals bar, Poll overlay with animated percentage bars, and Chat dock**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): implement speed signals, animated poll bars, and chat dock"`

---

#### Task 15: Dual Presenter View & Slide Presentation Component
**Files:**
- Create: `frontend/src/app/features/classroom/classroom-present.component.ts`
- Create: `frontend/src/app/features/classroom/components/slide-viewer.component.ts`
- Test: `frontend/src/app/features/classroom/classroom-present.spec.ts`

- [ ] **Step 1: Write test for slide viewer navigation and presenter notes sync**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement ClassroomPresent at `/classroom/:id/present` with dual view, slide selector, and audience reaction counters**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): implement dual presenter view and slide presentation"`

---

#### Task 16: School & Session Management Dashboard
**Files:**
- Create: `frontend/src/app/features/schools/school-list.component.ts`
- Create: `frontend/src/app/features/schools/school-detail.component.ts`
- Create: `frontend/src/app/features/schools/school-create.component.ts`
- Create: `frontend/src/app/features/sessions/session-create.component.ts`
- Test: `frontend/src/app/features/schools/school-list.spec.ts`

- [ ] **Step 1: Write test for school creation and session launch flow**
- [ ] **Step 2: Run test to verify failure**
- [ ] **Step 3: Implement School List, Detail, Member list, and Session creator**
- [ ] **Step 4: Verify test passes**
- [ ] **Step 5: Commit**
`git add . && git commit -m "feat(frontend): implement school and session management dashboard"`

---

### Phase 5: End-to-End Testing & Verification

#### Task 17: Full E2E Integration (Multi-User Classroom Flow)
**Files:**
- Create: `e2e/classroom-flow.spec.ts`
- Create: `e2e/poll-speed-signal.spec.ts`

- [ ] **Step 1: Write E2E test with Playwright simulating 1 Teacher + 2 Students entering classroom, sitting at desks, sending signals, and voting in a live poll**
- [ ] **Step 2: Execute Playwright test suite**
Run: `npx playwright test`
- [ ] **Step 3: Verify all E2E assertions pass**
- [ ] **Step 4: Commit**
`git add . && git commit -m "test(e2e): add multi-user classroom simulation tests"`
