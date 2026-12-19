# Recall

**Recall** is a free study helper. Paste your notes or take a photo of a textbook page, and Google Gemini turns it into flashcards. Recall then tells you which cards to review each day, so you remember them for a long time. It also has quizzes, a planner for tests and homework, and a focus timer.

The app is in English, or in Lithuanian if your device language is Lithuanian. Everything is saved on your own device.

<p align="center"><img src="assets/screenshot.jpg" width="320" alt="Recall home screen with the streak, cards due today, upcoming tests and this week's study time"></p>

## Download

Get the newest version from **[Releases](https://github.com/Vakajank-cy/recall/releases/latest)**:

| Device | File |
|---|---|
| Windows 10 / 11 (installer) | `Recall-Setup-<version>.exe` |
| Windows (portable, no install) | `Recall-<version>-portable.exe` |
| Mac with Apple chip (M1–M4) | `Recall-<version>-mac-arm64.dmg` |
| Mac with Intel chip | `Recall-<version>-mac-x64.dmg` |
| Android | `Recall.apk` (allow "Install unknown apps") |
| iPhone | `Recall.ipa` (sideload with AltStore or Sideloadly) |
| Any browser | `Recall.html` – just open it |

The Windows installer is [Nova Setup](https://github.com/Vakajank-cy/nova-setup). It needs no administrator rights, and Recall appears in **Settings → Apps** with an uninstaller. Windows SmartScreen: **More info → Run anyway** (see the [code signing policy](CODE_SIGNING.md)). Mac, first launch: right-click the app → **Open**.

## Features

- **✨ Cards from your notes.** Paste text, or add photos or a PDF of your notes or textbook. Gemini makes 10, 20 or 30 cards. You can untick the ones you don't need and fix any text before saving.
- **🧠 Spaced repetition.** After each card, choose *Again*, *Hard*, *Good* or *Easy*. Recall shows the card again just before you would forget it: tomorrow, in 3 days, in a week and so on.
- **✨ Explain it simpler.** If an answer is not clear, Gemini explains it in a few sentences with an example.
- **📝 Quizzes.** A quick multiple-choice quiz made from your cards works offline. The AI quiz asks harder questions that check real understanding and explains each answer.
- **📚 Subjects and topics.** Each subject (History, Biology…) has topics, and each topic has cards.
- **🗓 Plan.** Add tests and homework with a date. Recall shows how many days are left, and before a test the **Prepare** button goes through all the cards of that subject.
- **⏱ Focus timer.** Focus for 25 minutes, then take a 5-minute break (you can change both). The time is counted per subject.
- **🔥 Streak and stats.** See your day streak, the cards you reviewed today and a chart of this week.
- **🔔 Reminders.** Once a day, if cards are waiting, Recall reminds you to review.
- **Backup.** Save all your data to a file and restore it on another device.
- Dark and light theme. On a computer, press **Space** to show the answer and **1–4** to grade it.

## Gemini key (free)

The AI features need your own free Gemini API key:

1. Open [aistudio.google.com](https://aistudio.google.com) and sign in with Google.
2. Click **Get API key → Create API key** and copy it.
3. In Recall, open **Settings**, paste it into **Gemini API key** and tap **Test**.

The key is stored only on your device and is sent only to Google. Your notes go to Google Gemini only when you tap *Make cards*, *Explain* or an AI quiz. Everything else works without a key.

## Build

Recall is a single file, `index.html`, with no libraries. Open it in a browser to run it. The **Build release files** workflow (`.github/workflows/release.yml`) makes the Windows, Mac, Android and iPhone apps from it.

## License

[MIT](LICENSE) © 2026 Vakaris Jonas Jankauskas
