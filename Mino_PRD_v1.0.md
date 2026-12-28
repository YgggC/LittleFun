# Mino — Product Requirements Document (PRD)

**Version:** 1.0  
**Status:** MVP specification  
**Platform:** macOS first  
**Product type:** Desktop micro-productivity companion  
**Working tagline:** Turn waiting time into your own time.

---

## 1. Product overview

### 1.1 Vision

Mino is a lightweight desktop companion that helps people make use of short, unpredictable breaks while working or studying. It keeps a small set of personally meaningful activities immediately accessible in a floating window, alongside quick capture tools and adaptive AI suggestions.

Mino is not primarily a game, a conventional task manager, or a timer. It lowers the friction of doing small things the user already wants to do: practise a language, play a short puzzle, read a saved article, complete a small task, record a thought, or capture an idea.

### 1.2 Problem

During computer-based work, users regularly encounter short and unpredictable waits, such as AI generation, code compilation, tests, file loading, or switching between tasks. These gaps are often too short for substantial work but long enough for small activities.

At the same time, people have worthwhile activities they intend to do but often postpone: language practice, reading, small personal tasks, journaling, and capturing ideas. Existing productivity tools can require planning and maintenance; entertainment apps are not necessarily connected to the user's own intentions.

Mino should make these activities available with very little friction, without making the user feel obliged to be productive.

### 1.3 Product principles

1. **Personal first:** User-defined activities take priority over AI-generated suggestions.
2. **Fast to start:** Opening Mino should immediately expose a small number of actionable choices.
3. **Interruptible by design:** Users can stop or switch at any time without losing saved work or being pressured to finish.
4. **Non-intrusive:** Mino should not obstruct the user's main application or demand attention.
5. **AI as assistance:** AI helps recommend and organize; it does not control the user's schedule.
6. **Local-first:** Core functionality works without an account or cloud service.
7. **No productivity guilt:** No streak pressure, punishment, or compulsory reminders.

### 1.4 Goals

- Provide a persistent, quickly accessible desktop workspace.
- Let users maintain a small personal list of micro-activities.
- Support quick Todo items and frictionless note/idea capture.
- Offer relevant, restrained AI recommendations.
- Preserve activity and note data locally.
- Support interruption and resumption gracefully.

### 1.5 Non-goals for MVP

- Replacing full task/project management software.
- Replacing Duolingo, LinkedIn Games, news publishers, or reading platforms.
- Deep account integration or progress synchronization with third-party platforms.
- Detecting how long another AI application will take to generate a response.
- Reading or monitoring other application windows.
- A complex pet-raising economy, social features, leaderboards, or streak systems.
- A full news aggregation or RSS reader.
- Multi-device cloud synchronization.

---

## 2. Target users and primary use cases

### 2.1 Target users

People who spend substantial time working or studying at a computer and regularly experience short, unpredictable gaps. Initial focus:

- Developers using AI coding assistants, IDEs, compilers, and test runners.
- Students working on assignments, research, and projects.
- Knowledge workers who alternate between writing, research, reading, and communication.

### 2.2 Primary user journey

1. User is working in their normal application.
2. A short wait occurs.
3. User opens Mino using a global shortcut or its desktop companion.
4. Mino immediately displays the user's personal activity list and one optional AI suggestion.
5. User starts a small activity, opens an external link, completes a small Todo, or captures a thought.
6. The original work becomes ready; user switches back immediately.
7. Mino preserves saved content and resumable state where applicable.

**Usability target:** A user should be able to open Mino and start a familiar activity within approximately three seconds, excluding external website loading.

---

## 3. Product structure

Mino has four connected modules:

1. Desktop Companion
2. My Activities
3. Quick Capture
4. AI Assistant

The expanded home screen is the main product surface. It should open to the personal activity list, not to a pet-centric landing page or a chat interface.

---

## 4. Functional requirements

Priority definitions:

- **P0:** Required for MVP.
- **P1:** Important for MVP if implementation cost is reasonable.
- **P2:** Post-MVP.

### 4.1 Desktop Companion and window management

The pet is a subtle companion and visual identity, not the primary interaction model.

| ID | Requirement | Priority |
|---|---|---|
| DC-01 | Mino runs as an independent desktop window. | P0 |
| DC-02 | The window can remain always on top. | P0 |
| DC-03 | User can expand and collapse the window. | P0 |
| DC-04 | User can resize the expanded window. | P0 |
| DC-05 | User can drag the window to a preferred screen position. | P0 |
| DC-06 | A configurable global shortcut toggles visibility. | P0 |
| DC-07 | Collapsed state displays a small pet/companion element. | P0 |
| DC-08 | Expanded state includes a small companion element without dominating the UI. | P1 |
| DC-09 | Window position and size persist across launches. | P1 |
| DC-10 | Optional edge snapping and opacity controls. | P2 |
| DC-11 | Optional launch-at-login setting. | P1 |

**Initial window design targets (not hard constraints):**

- Default expanded size: approximately 380 × 680 px.
- Default visual proportion: portrait/mobile-like, approximately 9:16.
- Minimum size: approximately 320 × 480 px.
- User can resize freely; do not enforce a fixed aspect ratio.
- The window should remain usable at smaller sizes.

**Window states:**

- **Collapsed:** small pet only; click or shortcut to expand.
- **Expanded/Home:** personal activity list, AI suggestion, and quick-capture entry points.
- **Activity view:** a focused internal activity or detail view, with an obvious way to return or close.

Do not automatically hide or close Mino based on assumptions about the user's other applications. Do not monitor AI generation status.

### 4.2 Companion character

The pet should provide warmth and light feedback without becoming a distraction.

Suggested minimal states:

- Idle: neutral resting state.
- Active: user is interacting with Mino.
- Resting: Mino is collapsed or inactive.
- Happy: optional subtle response after an activity is completed.

Requirements:

- Use restrained, short animations.
- Avoid constant movement, sound, notifications, or attention-seeking behavior.
- Do not require feeding, maintenance, streaks, or daily check-ins.
- Pet appearance/name customization can be deferred if it delays core functionality.

### 4.3 My Activities — personal activity list

This is the primary home-screen module.

Two sources of activities:

- **Personal activities:** created and managed by the user.
- **AI suggestions:** proposed by Mino; never silently inserted into the user's personal list.

Activity categories and examples:

| Category | Examples | MVP behavior |
|---|---|---|
| Learning | Duolingo, Anki, vocabulary practice | External URL shortcut |
| Games & puzzles | LinkedIn Games, Sudoku | External URL or simple built-in activity |
| Reading | News sites, saved articles, reading links | URL shortcut |
| Personal tasks | Small Todo items | Native functionality |
| Journaling | Mood note, daily thought | Native functionality |
| Ideas | Research or creative ideas | Native quick capture |

Activity types:

1. **External link:** opens a configured URL in the default browser. Do not assume third-party APIs or embedding support.
2. **Built-in activity:** opens a Mino-native feature such as Todo or Quick Note.
3. **Suggested activity:** an AI proposal that the user can accept, dismiss, or optionally add.

Activity card fields:

- Name/title.
- Category/type.
- Optional icon.
- Optional short description.
- Action/URL where relevant.
- Pinned state.
- Visibility/status.
- Sort order.

Requirements:

| ID | Requirement | Priority |
|---|---|---|
| ACT-01 | User can create, edit, and delete an activity. | P0 |
| ACT-02 | User can reorder activities. | P0 |
| ACT-03 | User can pin/favourite frequently used activities. | P0 |
| ACT-04 | User can hide an activity without deleting it. | P1 |
| ACT-05 | External activities open their configured URL. | P0 |
| ACT-06 | Built-in activities open inside Mino. | P0 |
| ACT-07 | Home screen shows a limited set, ideally 3–5 activities, with access to the rest. | P0 |
| ACT-08 | AI suggestions require user acceptance before becoming personal activities. | P0 |
| ACT-09 | Activity usage can be recorded locally for optional recommendations. | P1 |

Do not require users to estimate activity duration or assign deadlines to every activity. Activities are not all Todo items.

### 4.4 Quick Capture

Quick Capture is separate from Todo. A thought does not need to become a task.

Supported capture types:

- **Quick Note:** free-form temporary note.
- **Idea:** a thought, insight, or project idea.
- **Mood Note:** optional mood selection plus optional text.

Requirements:

| ID | Requirement | Priority |
|---|---|---|
| QC-01 | User can open Quick Capture from the home screen. | P0 |
| QC-02 | User can start typing immediately without entering a title or category. | P0 |
| QC-03 | Content is saved locally automatically. | P0 |
| QC-04 | User can review, edit, and delete saved notes. | P0 |
| QC-05 | Notes can optionally be categorized or converted into a Todo later. | P1 |
| QC-06 | Mood selection is optional and can be deferred. | P1 |
| QC-07 | AI organization is opt-in and must preserve the original text. | P2 |

Quick Capture should minimize steps. No mandatory title, tags, category, or date input.

### 4.5 Todo

Todo is a lightweight personal task feature, not a full project manager.

MVP requirements:

- Add a short task.
- Mark complete/incomplete.
- Edit and delete.
- Persist locally.
- Keep task entry quick.
- Avoid mandatory due dates, priorities, projects, or complex metadata.

Todo items should be distinguishable from external activity shortcuts and notes.

### 4.6 AI Assistant — adaptive recommendations

AI is an assistance layer, not a chatbot-first interface.

The home screen may show one compact recommendation, based on the user's interests and locally available activity context.

Potential inputs:

- Onboarding interests.
- Personal activity list.
- Recent activity usage.
- User feedback on previous suggestions.
- Saved links or reading items, if the user has added them.
- Incomplete Todo items, where appropriate.

Potential suggestions:

- Continue a language-learning activity.
- Open an article the user saved.
- Try a small puzzle.
- Return to a small unfinished task.
- Add an activity aligned with an expressed interest.

**Recommendation principles:**

- Show at most one prominent suggestion at a time.
- Personal activities remain more prominent than AI suggestions.
- User can dismiss or ignore suggestions without penalty.
- AI must not automatically add, delete, reorder, or complete personal activities.
- Do not repeatedly remind users about ignored activities.
- Do not infer the user's available time from AI generation or other applications.
- Core application functionality must work when AI is disabled or unavailable.

**MVP recommendation implementation:**

Start with a simple rule-based ranking system. Add an LLM only for tasks where natural-language understanding or content organization materially improves the experience.

An example conceptual score:

`score(activity) = w1 * preference_match + w2 * recency_or_continuation + w3 * feedback_signal`

This is a conceptual model, not a requirement to train a machine-learning model. Weights can initially be manually configured.

AI-generated recommendations should include a short, understandable reason, such as “You saved this article for later.” Avoid presenting unsupported claims about the user's behavior.

### 4.7 Onboarding

Target completion time: approximately 1–2 minutes. Users can skip optional steps and configure more later.

**Step 1 — Choose interests**

Suggested categories:

- Language learning.
- Games and puzzles.
- Reading.
- Personal tasks.
- Journaling.
- Creative ideas.
- Knowledge and learning.
- Other.

**Step 2 — Add activities**

Offer optional templates based on selected interests. Examples:

- Language learning → add a Duolingo URL.
- Games → add a LinkedIn Games URL or a built-in puzzle.
- Reading → add a news site or a saved article URL.
- Journaling → enable Quick Capture/Mood Note.

Do not assume that users have accounts on external platforms. Let users edit URLs and skip templates.

**Step 3 — Companion setup**

A simple default character is sufficient for MVP. Optional name or appearance settings can be deferred.

**Step 4 — Desktop preferences**

Allow configuration of:

- Always-on-top behavior.
- Global shortcut.
- Launch at login.
- Default window position/size.
- AI recommendations enabled/disabled.

After onboarding, open directly to the user's home screen.

---

## 5. UI and interaction requirements

### 5.1 Expanded home screen

Recommended hierarchy:

1. Small header with Mino identity and companion.
2. “Your activities” / personal list.
3. Three to five immediately actionable activity cards.
4. One compact AI suggestion.
5. Persistent Quick Capture entry point.
6. Lightweight navigation/settings access.

The home screen must not become an infinite feed or dashboard.

### 5.2 Interaction model

- One click to start a listed activity.
- One click to open Quick Capture.
- Obvious return-to-home behavior.
- `Esc` should close the current subview or return to home; it should not unexpectedly discard content.
- External links open in the default browser unless a later design explicitly supports another safe behavior.
- Autosave local user content.
- No mandatory confirmation when pausing or leaving a normal activity.

### 5.3 Suggested keyboard shortcuts

Defaults are proposals and must be configurable:

| Shortcut | Action |
|---|---|
| `Option + Space` | Toggle Mino visibility |
| `Esc` | Close subview / return to home |
| `Cmd + N` | Quick Capture |
| `Cmd + Enter` | Save/confirm current note where appropriate |

Avoid conflicts with common macOS and developer-tool shortcuts. Provide a way to change shortcuts.

### 5.4 Accessibility and usability

- Support keyboard navigation for core controls.
- Use clear labels and sufficient contrast.
- Do not rely on color alone for status.
- Respect reduced-motion preferences where feasible.
- Ensure the app remains usable when resized.

---

## 6. Technical architecture

### 6.1 Suggested stack

| Layer | Suggested technology | Notes |
|---|---|---|
| Desktop shell | Tauri 2 | macOS-first desktop application |
| Frontend | React + TypeScript | UI and interaction |
| Styling | Tailwind CSS or equivalent | Keep design system consistent |
| Native/backend layer | Rust | Window controls, shortcuts, system integration |
| Local database | SQLite | Activities, Todo, notes, settings, history |
| Frontend state | Zustand or equivalent | UI state |
| AI | Optional LLM API integration | Keep behind an interface/service boundary |

The implementation agent may propose alternatives, but must explain trade-offs against the requirements for a lightweight, always-on-top macOS app.

### 6.2 Architecture boundaries

Suggested modules:

- `desktop`: window lifecycle, always-on-top, resizing, positioning, global shortcuts.
- `activities`: activity CRUD, ordering, pinning, external URLs.
- `todos`: lightweight task operations.
- `capture`: notes, ideas, optional mood notes.
- `recommendations`: rule-based ranking and optional LLM integration.
- `storage`: SQLite persistence and migrations.
- `settings`: user preferences and onboarding state.
- `companion`: pet rendering and minimal state/animation.

Keep the AI integration replaceable and optional. Do not couple basic Todo or note operations to an LLM.

### 6.3 Initial data model

A practical initial schema may include:

**activities**
- `id`
- `title`
- `description` (nullable)
- `category`
- `activity_type` (external, builtin)
- `url` (nullable)
- `icon` (nullable)
- `is_pinned`
- `status` (active, hidden, archived)
- `sort_order`
- `created_at`
- `updated_at`

**todos**
- `id`
- `content`
- `is_completed`
- `created_at`
- `updated_at`
- `completed_at` (nullable)

**notes**
- `id`
- `content`
- `note_type` (quick_note, idea, mood)
- `mood` (nullable)
- `created_at`
- `updated_at`

**preferences**
- `id`
- `category`
- `enabled`
- `settings_json` (or normalized fields)

**activity_history**
- `id`
- `activity_id`
- `started_at`
- `ended_at` (nullable)
- `outcome` (nullable)

**recommendation_feedback**
- `id`
- `recommendation_id`
- `feedback` (accepted, dismissed, ignored)

**app_settings**
- `key`
- `value`

The implementation agent should review whether separate tables or a unified activity model are more appropriate. Avoid overengineering the schema before the UI and core flows are validated.

### 6.4 Privacy and security

- Local-first storage for Todo, notes, preferences, and activity history.
- No account required for MVP.
- Do not read other application windows or monitor user activity outside Mino.
- Do not attempt to detect AI generation progress.
- Clearly disclose when text or other user content is sent to an external AI service.
- AI processing of personal notes must be opt-in.
- Store API credentials securely; never hardcode secrets in the client or repository.
- Provide a way to disable AI recommendations.
- External URLs should be validated and opened through safe platform mechanisms.

### 6.5 Third-party integrations

For MVP, Duolingo, LinkedIn Games, news sites, and reading destinations should be treated as user-configurable external links.

Do not assume public APIs, account synchronization, embeddability, or permission to scrape content. Deep integrations may be investigated later, based on official API and platform terms.

---

## 7. MVP scope

### Must have

- macOS desktop app shell.
- Always-on-top floating window.
- Expand/collapse behavior.
- Resizable and draggable window.
- Global shortcut.
- Collapsed pet/companion state.
- Expanded home screen.
- Personal activity list with create/edit/delete/reorder/pin.
- External URL shortcuts.
- Lightweight Todo.
- Quick Note / Idea capture with autosave.
- Local persistence.
- Basic onboarding and interest selection.
- Basic rule-based recommendation, or a clearly isolated initial recommendation placeholder.

### Should have if feasible

- Simple pet states.
- Activity usage history.
- One LLM-assisted recommendation or note-organization feature.
- Launch-at-login setting.
- Basic mood note.

### Out of scope

- Deep Duolingo or LinkedIn integration.
- Automatic AI wait-time detection.
- Complex pet progression.
- Cloud account and synchronization.
- Full news/RSS reader.
- Advanced analytics.
- Social features and gamification.

---

## 8. Implementation roadmap

Assumption: one developer, macOS-first, with scope controlled. The following is an indicative 4–6 week plan, not a guaranteed delivery estimate.

### Phase 1 — Desktop foundation (Week 1)

- Initialize Tauri 2 + React + TypeScript project.
- Verify macOS window behavior early.
- Implement floating window, always-on-top, resizing, dragging, expand/collapse.
- Implement global shortcut.
- Persist window size and position.
- Test focus behavior when switching between Mino and other applications.

**Exit criteria:** Mino can stay visible above a main work application, be resized/moved, and be toggled quickly without disrupting normal work.

### Phase 2 — Core home and activities (Week 2)

- Implement expanded home screen.
- Implement activity data model and CRUD.
- Add ordering and pinning.
- Add external URL opening.
- Build collapsed companion state and basic character rendering.

**Exit criteria:** A user can create and launch their own activity shortcuts and see them after restarting the app.

### Phase 3 — Todo, capture, and persistence (Week 3)

- Implement lightweight Todo.
- Implement Quick Note and Idea capture.
- Add autosave.
- Add SQLite migrations and error handling.
- Test restart and interrupted-session behavior.

**Exit criteria:** Todo and notes persist reliably; a user can capture a thought quickly without mandatory metadata.

### Phase 4 — Onboarding and recommendations (Week 4)

- Implement interest selection.
- Provide optional activity templates.
- Implement basic rule-based recommendation.
- Add accept/dismiss feedback.
- Add optional AI service boundary if time and credentials allow.

**Exit criteria:** A new user can initialize a useful activity list, and Mino can display one restrained, relevant suggestion without changing the user's list.

### Phase 5 — Polish and testing (Weeks 5–6)

- Refine spacing, typography, and small-window behavior.
- Improve pet states and restrained animations.
- Test keyboard shortcuts and focus behavior.
- Test persistence and database recovery.
- Test offline and AI-disabled operation.
- Test external URL handling.
- Conduct daily-use testing during real work sessions.

---

## 9. Acceptance criteria

| Scenario | Expected result |
|---|---|
| Launch Mino | Expanded home or configured initial state appears promptly |
| Toggle shortcut | Window appears/disappears without opening a full application workspace |
| Switch to another app | Mino remains on top when enabled |
| Collapse Mino | Small companion remains accessible |
| Resize or move | Window remains usable and preference persists |
| Add activity | Activity appears in the personal list |
| Reorder activity | New order persists |
| Open external activity | Configured URL opens in the default browser |
| Add Todo | Todo is saved locally |
| Complete Todo | Completion state persists |
| Quick Capture | User can type immediately and content autosaves |
| Restart app | Activities, Todo, notes, and settings remain available |
| AI unavailable/disabled | Core functionality remains fully usable |
| Dismiss recommendation | It does not become a personal activity |
| Interrupt an activity | Saved content is not lost; no completion penalty or nagging |

---

## 10. Success metrics

Measure whether Mino reduces friction and supports intentional use, not whether it maximizes screen time.

Potential metrics:

- **Time to first action:** time from opening Mino to starting an activity.
- **Activity initiation rate:** proportion of opens that lead to an activity action.
- **Quick Capture usage:** frequency of notes/ideas captured.
- **Recommendation acceptance:** proportion of suggestions accepted or acted on.
- **Recommendation dismissal/ignore rate:** use this to detect irrelevant or excessive suggestions.
- **Return/resume reliability:** whether saved work remains available after interruption or restart.
- **Perceived distraction:** qualitative feedback on whether Mino interferes with primary work.

Avoid optimizing for daily streaks, session length, or number of notifications.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Floating window obstructs work | User positioning, resizing, collapse, optional opacity |
| Too many activities clutter home | Show 3–5 items; provide a separate full list |
| AI recommendations become distracting | One suggestion at a time; easy dismissal; no nagging |
| Third-party platforms restrict integration | Use configurable external URLs in MVP |
| Pet becomes distracting | Minimal animations and no attention-seeking behavior |
| Overengineering before validation | Prioritize window, activity list, Todo, and capture |
| Native window behavior is difficult | Prototype Tauri/macOS window handling in Phase 1 |
| AI introduces privacy or cost concerns | Optional integration, explicit disclosure, local-first core |

---

## 12. Product decisions already made

These are confirmed direction choices and should be treated as constraints unless the product owner changes them:

| Decision | Chosen direction |
|---|---|
| Product concept | Desktop micro-productivity companion |
| Product style | Hybrid: useful desktop tool with a companion character |
| Pet role | Companion: visible but not central |
| Activity source | Mixed: user-created activities first, AI can supplement |
| AI initiative | Adaptive: adjusts suggestions based on preferences and usage, without being intrusive |
| Default expanded view | Personal Todo / Activity List |
| Default collapsed view | Small pet/companion |
| Expanded window | Portrait/mobile-like size, user-resizable |
| Window behavior | Always-on-top option, draggable, expandable/collapsible |
| Wait-time handling | No countdown or wait-time prediction required |
| Primary activity examples | Duolingo, LinkedIn Games, reading/news, personal Todo, mood notes, ideas |
| AI role | Recommend and help organize; never take control of the user's list |
| Data approach | Local-first |
| Initial platform | macOS |

---

## 13. Guidance for the implementation agent

Build the MVP around the confirmed product decisions above.

Before implementation:

1. Inspect the target environment and confirm the current Tauri 2 and macOS APIs needed for window behavior.
2. Propose a concise architecture and implementation plan.
3. Identify technical risks, especially always-on-top behavior, global shortcuts, focus handling, and persistence.
4. Keep the first implementation small and runnable.

During implementation:

- Prioritize a working desktop prototype over elaborate mockups.
- Keep modules separated and code maintainable.
- Use typed models and database migrations.
- Make the core app usable without AI credentials or network access.
- Do not invent third-party APIs or scrape platforms.
- Do not add features outside MVP without explaining why.
- Provide run/build instructions and test the key flows.

At each milestone, report:
- What was implemented.
- Files/modules changed.
- How to run and test it.
- Known limitations and next steps.

**Definition of success:** A user can open Mino over their normal work, immediately see a small list of personally meaningful activities, start one with minimal friction, capture a thought quickly, and return to their main work at any moment without losing saved content.
