# App Requirements — Life System

**Stack:**
- Flutter + Dart (Android + iOS + Web)
- Supabase (PostgreSQL + Auth) — chosen over Firebase for hard spend cap, no per-read billing, and predictable pricing at scale
- Supabase free tier: stops service before charging overages (spend cap ON by default on Pro)
- Isar DB (local storage, always) — Supabase syncs only when online and user has account
- Flutter web for web dashboard (same codebase)
- speech_to_text plugin (native transcription, free, Android + iOS)
- flutter_overlay_window (mandatory overlay Android)
- android_alarm_manager_plus (background alarm trigger Android)
- flutter_local_notifications (background alarm trigger iOS)

---

## Auth & Data Model
- **Local first**: all data stored in Isar DB on device, always works offline
- **Cloud (optional)**: Supabase Auth (email/password) + Supabase PostgreSQL sync
- If no account: app works fully local, no sync
- If account created: local data syncs to Supabase in background when online
- First run: onboarding flow → optional account creation → permissions setup → configure overlay times → add first habit

## Onboarding (first run)
1. Welcome screen — option to create account or continue local-only
2. Request "Draw over other apps" permission (Android) with clear explanation
3. Configure morning overlay time (default: 7:15am)
4. Configure evening overlay time (default: 9:00pm)
5. Add at least one mandatory habit

---

## Feature 1 — Daily Morning Overlay ✅ MVP

**Behavior:**
- At user-configured time, an overlay activates covering the ENTIRE screen
- Cannot be closed with home button or back button
- The only way to close it is tapping "Done"

**UI:**
- Free text field (multiline)
- Microphone button — tap to record, release to transcribe (speech_to_text)
- Only transcribed text is saved, NOT the audio
- "Done" button to save and close the overlay

**Data saved in Firestore:**
```
daily_entries/{userId}/{date}
  - text: String
  - date: Timestamp
  - created_at: Timestamp
```

**Settings:**
- User can configure the overlay time (default: 7:15am)

---

---

## Feature 2 — Evening Habits Overlay ✅ MVP

**Behavior:**
- At user-configured time, an overlay activates covering the ENTIRE screen
- Shows the list of habits to check off
- Cannot be closed until interacting with ALL mandatory habits (done or skipped with punishment)

**Habit types:**
- **Mandatory** — must be completed. If not, punishment applies before closing overlay
- **Optional** — can be skipped freely. If skipped more than 3 consecutive times, app asks: "Are you still planning to do this or should we remove it?"

**Punishment logic (mandatory habits only):**
- Streak of 1 day missed → must type "I will complete my habits" 5 times
- Streak of 2 days missed → 10 times
- Streak of 3+ days missed → previous amount x2 (20, 40, 80...)
- Punishment counter resets ONLY when ALL mandatory habits are completed in a single day
- Overlay does not close until punishment is fully completed

**UI:**
- List of habits with checkbox (mandatory ones marked visually different)
- Punishment screen: text field where user must type the phrase N times
- Counter showing progress (e.g. "3 / 10")

**Data saved in Firestore:**
```
habits/{userId}/definitions
  - id: String
  - name: String
  - type: "mandatory" | "optional"
  - created_at: Timestamp

habit_logs/{userId}/{date}
  - habit_id: String
  - completed: Boolean
  - date: Timestamp

punishment_state/{userId}
  - missed_streak: Integer
  - last_completed_date: Timestamp
```

**Settings:**
- User can add, edit, delete habits
- User can set each habit as mandatory or optional
- User can configure the overlay time (default: 9:00pm)

---

## Future phases (NOT included in MVP)

### MVP 2 — Structured Daily
- Field: What's on your mind today?
- Field: 3 things for today (3 items)
- Field: Business — anything pending?
- Fields 1 and 3 optional, the 3 things required to close overlay

### MVP 3 — Additional modules
- Weekly review (Sunday)
- Evening free-text check-in integrated into habits overlay

### Phase 2 — Finances
- To be defined

---

## Punishment phrase rules
- User chooses their own punishment phrase (minimum 10 characters)
- Must type it N times to close the overlay (N depends on missed streak)
- Cannot copy/paste — detect paste by monitoring TextEditingController for large sudden text changes (>5 chars in <100ms = paste → clear field + show warning)
- Counter shows progress: "3 / 10"

## Home screen (mobile)
- Daily note status for today (filled ✓ or pending)
- Habits progress for today (X/Y completed)
- Current streak of consecutive days with all mandatory habits completed

## Web dashboard (MVP 2)
- Calendar view of daily notes
- Habit completion charts
- Searchable notes history
- Full note editor
- Acts as command center — mobile is for capture, web is for review/organization

## Notes for the coding agent

1. Dart is object-oriented — use classes for models
2. Use Repository pattern: app always reads/writes Isar first. Supabase sync runs in background.
3. Mandatory overlay: `flutter_overlay_window` — requires SYSTEM_ALERT_WINDOW permission on Android (user gives once during onboarding)
4. For iOS: full screen modal that cannot be dismissed with swipe (no native overlay like Android)
5. Alarm trigger: `android_alarm_manager_plus` (Android) + `flutter_local_notifications` (iOS) — must fire even when app is closed
6. `speech_to_text` handles Android and iOS with same API — only save transcribed text, not audio
7. Overlay times stored in SharedPreferences locally (not Supabase)
8. Supabase spend cap must be ON — never turn it off
9. Never assume internet connection — all features must work fully offline via Isar
10. App language: English
