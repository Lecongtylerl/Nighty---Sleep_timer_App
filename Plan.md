# Nighty — Apple App Plan
> Spotify-powered alarm & sleep companion for iOS/iPadOS

---

## Core Concept

An Apple app that bridges Spotify with your sleep routine — wake up to any song or playlist, fall asleep with a smart sleep timer, and get better rest through science-backed features.

---

## Feature Set

### 1. Spotify Alarm Clock
- Wake up to **any Spotify song, playlist, album, or podcast**
- Set multiple alarms with different tracks per day
- **Gradual volume fade-in** — music starts quietly and gets louder over 30–60 seconds to ease you awake
- **Smart alarm window** — detects light sleep phase (via iPhone motion sensors) and wakes you within a ±20 min window of your alarm for a gentler wake-up
- Snooze pauses the track; resume picks back up at the same spot
- Alarm label/notes (e.g., "Monday — gym")
- Repeat patterns: daily, weekdays, weekends, custom days

---

### 2. Spotify Sleep Timer
- Pick any song, playlist, album, or podcast and set a countdown timer
- Timer options: 15 min / 30 min / 45 min / 1 hr / custom
- **Gradual fade-out** — volume slowly fades in the last 2–5 minutes instead of abruptly cutting
- "End of track" mode — stops music after the current song finishes
- Option to pause vs. stop Spotify entirely when timer ends

---

### 3. Sleep Sounds Mixer (Unique)
- Blend Spotify music **on top of** ambient sleep sounds (rain, white noise, brown noise, ocean waves, fan)
- Dual-layer volume control: music layer + ambient layer independently
- Ambient sounds continue after Spotify sleep timer ends
- Ambient alarm mode: wake to nature sounds + your chosen Spotify track layered together

---

### 4. Sleep Schedule & Routine Builder
- Set a **bedtime** and **wake time** — app auto-calculates sleep duration
- Bedtime reminder notification with one tap to start your sleep timer playlist
- Morning routine sequence: alarm → gradual brightness via screen (optional), then your "morning playlist" auto-queues in Spotify
- **Weekly sleep consistency score** based on your actual wake/sleep times

---

### 5. Focus & Wind-Down Modes
- **Wind-Down Mode**: 30–60 min before bed, auto-switches Spotify to your calming playlist + dims iPhone screen + enables Do Not Disturb
- **Power Nap Mode**: set a 10, 20, or 30 min nap timer with soft alarm — uses motion detection to prevent deep sleep overshooting
- **Focus Timer** (Pomodoro-style): play energizing music for 25 min, auto-pause for 5 min break

---

### 6. Smart Alarm Intelligence
- **Weather-aware alarms** — on cold/rainy mornings, alarm triggers 10 min earlier (optional)
- **Calendar integration** — reads your Apple Calendar to know when you have early meetings and adjusts alarm suggestions
- **Backup alarm** — if Spotify fails to load (no internet), falls back to a local sound
- iPhone motion/accelerometer-based light sleep detection for smart wake window

---

### 7. Sleep Stats & Insights
- Track sleep duration history (based on alarm set time vs. actual wake time)
- "Most used wake-up tracks" history
- Sleep consistency streaks
- Weekly/monthly sleep report

---

### 8. Spotify Playlist Suggestions (Unique)
- Built-in curated playlist categories: Deep Sleep, REM Boost, Morning Energy, Power Nap, Focus Work
- Pulls from Spotify's own sleep/focus playlist catalogue
- "Surprise me" shuffle — picks a random calming playlist each night

---

### 9. Partner / Shared Alarm Mode
- Share an alarm with a partner via iCloud/AirDrop
- Both devices wake up to the same song at the same time
- Optional: one device plays music, the other vibrates only (for light vs. heavy sleepers)

---

### 10. Widget & Lock Screen Support
- iOS home screen widget: next alarm + current sleep timer status
- Lock screen widget: one-tap sleep timer start with last-used playlist
- Dynamic Island integration (iPhone 14 Pro+): shows countdown timer and track name live

---

## Technical Stack

| Layer | Technology |
|---|---|
| Platform | iOS 16+ / iPadOS 16+ (Swift + SwiftUI) |
| Music API | Spotify iOS SDK + Spotify Web API |
| Auth | Spotify OAuth 2.0 (PKCE flow) |
| Local Alarms | `UNUserNotificationCenter` + `AVAudioPlayer` (fallback) |
| Motion/Sleep | `CMMotionActivityManager` (CoreMotion) |
| Calendar | `EventKit` (Apple Calendar access) |
| Background Audio | `AVAudioSession` background mode |
| Storage | Core Data + iCloud sync |
| Widgets | WidgetKit |
| Dynamic Island | ActivityKit (Live Activities) |

---

## Spotify API Requirements
- Spotify **Premium** required for alarm playback (free tier has shuffle-only, no on-demand)
- App must display Spotify branding per their design guidelines
- Playback happens inside the Spotify app via remote control SDK or SDK playback

---

## Monetization

| Tier | Price | Features |
|---|---|---|
| Free | $0 | 1 alarm, basic sleep timer, no fade |
| Pro | $2.99/mo or $19.99/yr | Unlimited alarms, all features, smart alarm, stats |
| Lifetime | $49.99 | Everything, forever |

---

## MVP Scope (v1.0)

- [ ] Spotify OAuth login
- [ ] Set alarm with Spotify song/playlist picker
- [ ] Volume fade-in on alarm
- [ ] Sleep timer with fade-out
- [ ] Basic sleep timer widget
- [ ] Backup alarm sound (offline fallback)
- [ ] Alarm repeat days

---

## Future Roadmap

- Apple Watch companion app (feel haptic alarm on wrist, silent so partner isn't woken)
- Siri Shortcuts integration ("Hey Siri, start my sleep timer")
- Sleep journal (voice memo or text note on wake)
- AI-generated playlist based on mood/weather/calendar
- HomePod support — alarm plays through HomePod speaker instead of phone

---

## App Name Ideas

- **Nighty**
- **DreamFM**
- **RiseSong**
- **SlumberQ**
- **WakeSpin**

---

*Plan created: April 2026*
