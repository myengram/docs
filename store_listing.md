# Engram — Store Listing Copy

Copy-paste source for both App Store Connect and Google Play Console.
All character counts verified. Update "What's New" for each release.

---

## App Name

**Engram**

---

## Subtitle (App Store only — 30 chars max)

```
Smart Spaced-Repetition Cards
```
*(30 chars)*

---

## Short Description (Google Play — 80 chars max)

```
Learn anything with multimedia flashcards and smart spaced repetition.
```
*(70 chars)*

---

## Promotional Text (App Store only — 170 chars max, updatable without resubmission)

```
Study smarter with Engram — spaced-repetition flashcards that adapt to you. Text, images, video, audio, and TTS all in one place.
```
*(129 chars)*

---

## Full Description (≤ 4000 chars — identical for both stores, adjust formatting per console)

```
Engram is a powerful spaced-repetition flashcard app built for serious learners. Whether you're studying a language, preparing for an exam, or building any long-term skill, Engram schedules every card at exactly the right moment so you review what you need — and skip what you already know.

RICH MULTIMEDIA CARDS
Every card supports text with rich formatting, images, video, and audio clips. Add text-to-speech to any card and configure the voice, language, speed, and pitch — so your cards can speak for themselves, even with your screen locked.

SMART SPACED REPETITION
Grade each card with four responses (Again, Hard, Good, Easy) and Engram's algorithm schedules the next review at the optimal interval. Your catalog always shows how many cards are due, so you know exactly what to study next.

LEARNING PATHS
Organize catalogs into curated sequences called Learning Paths — perfect for structured courses or topic series. Work through them in order and track your progress across the entire path.

LOCK-SCREEN PLAYER
Play through your cards hands-free. Audio and TTS playback continues in the background with full lock-screen controls, so you can study while commuting, exercising, or doing anything else.

MULTI-DEVICE SYNC
Your cards, progress, and paths sync across all your devices. Log in on a new device instantly by scanning a QR code from the web dashboard.

PRIVATE BY DEFAULT
All your catalogs are private unless you choose to share them. No data is sold or used for advertising.

WHO IS ENGRAM FOR?
• Language learners building vocabulary
• Students preparing for exams
• Professionals memorising terminology or procedures
• Anyone who takes long-term learning seriously

Download Engram and turn study time into lasting knowledge.
```
*(1 523 chars — well within 4 000)*

---

## Keywords (App Store only — 100 chars max, comma-separated, no spaces after commas)

```
flashcards,spaced repetition,study,memorize,vocabulary,language,quiz,learning,review,memory
```
*(91 chars)*

---

## What's New — v1.0.0 (per-release release notes)

```
Welcome to Engram!

This is the first public release. Here's what you get:

• Spaced-repetition flashcards with four-grade scheduling
• Rich cards: text, images, video, audio, and text-to-speech
• Learning Paths to organise catalogs into structured courses
• Lock-screen audio player — study hands-free
• Multi-device sync via QR login
• Private catalogs by default

We're just getting started. Share feedback at github.com/volodymyrd/engram/issues
```

---

## Age Rating

- **App Store:** 4+
- **Google Play (IARC):** Everyone

Rationale: no user-generated violence, no mature content, no social features.

---

## Categories

- **Primary:** Education
- **Secondary:** Productivity

---

## URLs

| Field | URL |
|---|---|
| Privacy Policy | `https://volodymyrd.github.io/engram/policy/privacy.html` |
| Support / Feedback | `https://github.com/volodymyrd/engram/issues` |
| Marketing URL (optional) | `https://github.com/volodymyrd/engram` |

---

## App Review — Demo Account (fill in before submission)

> Provide a test Supabase account so the reviewer can log in without creating their own.

```
Email:    <reviewer@example.com>        ← create a dedicated demo account
Password: <demo-password>
Notes:    The account has pre-loaded catalogs and a learning path for review.
          No QR login is required — standard email/password sign-in works.
```

---

## Screenshots Specification

### iOS (required device classes)

Capture from **iOS Simulator** using Xcode → Device → Screenshot (⌘S).

| Device | Resolution | Simulator |
|---|---|---|
| 6.7" iPhone (required) | 1290 × 2796 px | iPhone 16 Pro Max |
| 6.5" iPhone (required) | 1284 × 2778 px | iPhone 11 Pro Max |

Min 2, max 10 per class. Recommended 5 per class covering the golden path below.

### Android (required)

Capture from **Android Emulator** using the camera icon in the emulator toolbar.

| Format | Min resolution |
|---|---|
| Phone screenshots | 1080 × 1920 px (9:16) |
| Feature graphic | 1024 × 500 px |

### Recommended screenshot sequence (5 shots)

| # | Screen | State to show |
|---|---|---|
| 1 | CatalogPage | Grid of 2+ catalogs, "Start Learning (N)" button visible |
| 2 | LearningPage | Card face showing (text + image/audio badge), swipe hints |
| 3 | LearningPage | Grade overlay visible (Again / Hard / Good / Easy buttons) |
| 4 | LearningPathsPage | List of learning paths with progress indicators |
| 5 | LearningPathDetailPage | Path detail with catalog sequence |

### How to take iOS Simulator screenshots

```bash
# 1. Open Simulator at the correct device
open -a Simulator

# 2. Boot the target device (adjust device name as needed)
xcrun simctl boot "iPhone 16 Pro Max"

# 3. Run the app against dev backend
flutter run --dart-define-from-file dart_defines/dev.json

# 4. In Simulator: File → Save Screen (or Cmd+S) for each screen above
#    Screenshots land on your Desktop by default.

# 5. Verify sizes
sips -g pixelWidth -g pixelHeight ~/Desktop/*.png
```

### Feature graphic (Android only — 1024 × 500)

Create in Figma, Sketch, or Canva:
- Background: brand blue `#4A90E2`
- App icon centred left
- Tagline right: "Smart spaced-repetition flashcards" in white

---

## Data Safety (Google Play) / Privacy Nutrition Labels (App Store)

### Data collected and linked to identity

| Data type | Collected | Linked to user | Purpose |
|---|---|---|---|
| Email address | Yes | Yes | Account authentication |
| User content (flashcards, paths) | Yes | Yes | App functionality / sync |

### Data used but NOT collected

| Data type | How used |
|---|---|
| Camera | QR code scanning (on-device only, not transmitted or stored) |
| Audio | Playback of uploaded files and device TTS (microphone never accessed) |

### Not collected

- Location
- Contacts
- Browsing history
- Advertising ID
- Crash logs / diagnostics (no SDK)
- Financial info
