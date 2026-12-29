# 🌊 YukkuriFlow (ゆっくりフロー)

**Calm, zero-stakes Japanese speaking & listening practice—built to help you overcome speaking freeze and listening shutdown.**

YukkuriFlow is a single-file, offline-capable Progressive Web App (PWA) designed for Japanese learners who can read Hiragana and Katakana comfortably, but freeze up when trying to speak or shut down when they miss a word while listening.

---

## ✨ Key Features

### 3 Calm Practice Modes
* **🌊 Let It Flow (Listening Shutdown Trainer):** Walks you through a guided 4-step loop (*Listen Cold → Catch the Gist → Read & Tap Vocab → Re-listen Without Text*) to train your brain to let unknown words pass and catch the verb at the end of the sentence.
* **🌱 Freeze-Breaker (Zero-Stakes Speaking):** Everyday speaking prompts with an optional **"Need a starter?"** sentence frame, Japanese speech-to-text microphone support (plus a text fallback), and warm, non-judgmental feedback.
* **🔁 Shadowing Loop (Mouth Muscle Memory):** Auto-looping audio player with an adjustable pause gap (`1.5s`, `2.5s`, `3.5s`), a *"Listen... Now repeat!"* beat indicator, and an optional Romaji toggle.

### Learner-Friendly Controls
* **15 Everyday Topics:** Morning Routine, At a Café, Weekend Plans, Weather & Seasons, Convenience Store, Taking the Train, Eating Out, Grocery Shopping, Hobbies & Free Time, Self-Introduction, Asking for Directions, Health & Feeling Unwell, Anime/Dramas & Music, Cooking at Home, and Traveling in Japan.
* **Script Toggle:** Switch anytime between **あ/ア Kana Only** (default) and **漢字+振り (Kanji with Furigana)**.
* **Adjustable Speed:** Practice at `0.7x`, `0.85x`, or `1.0x` natural speed.
* **Update-Safe Progress:** Tracks your daily small wins (sentences heard & phrases spoken), practiced topics, and day streak in `localStorage`—with one-click **JSON Export/Import** backups.

---

## 📱 Hosting on GitHub Pages & Installing on Android

YukkuriFlow requires **no backend, no build step, and no API keys**. You can host it for free on GitHub Pages and install it as a standalone app on your Android phone:

1. **Rename the app file:** Rename `yukkuri_flow.html` to `index.html`.
2. **Download the companion PWA files:** Open `index.html` in your browser, tap the **⚙️ Settings** icon → **📱 Phone App / GitHub**, and download both:
   * `manifest.json`
   * `sw.js`
3. **Upload to GitHub:** Place `index.html`, `manifest.json`, and `sw.js` in the root folder of a GitHub repository.
4. **Enable GitHub Pages:** In your repository, go to **Settings → Pages**, select your `main` branch, and click **Save**.
5. **Install on Android:** Open your GitHub Pages URL in **Chrome on Android**, tap the **⋮ menu**, and select **"Install app"** (or **"Add to Home screen"**).

---

## 🧩 Adding New Topics & Updating Safely

All 15 topics live in a single array (`const TOPICS_DATA = [...]`) near the top of the `<script>` section in `index.html`.

### How to add a new topic:
1. Open `index.html` and scroll to `const TOPICS_DATA`.
2. Copy the commented template right above `TOPICS_DATA` and paste it at the bottom of the array.
3. Give your new topic a **unique, permanent `id`** (e.g., `id: 'coffee_shop'`).

### Why your progress stays safe across updates:
* Progress is stored in `localStorage` under `yukkuri_flow_state` and keyed by each topic's permanent `id`.
* As long as you **never rename an existing topic's `id`**, you can freely add new topics, reorder them, or update the app's UI without losing any saved wins or streaks.
* A built-in `migrateState()` function automatically merges older saved data with new app updates.
* For extra peace of mind (or moving between devices), use **⚙️ Settings → 📊 Progress & Backup → Export `.json`**.

---

## 🎙️ Browser & Audio Notes

* **Audio Playback:** Uses your device's built-in Japanese text-to-speech (`ja-JP` via the Web Speech API). On Android, make sure Google's Japanese voice data is enabled in *Settings → Accessibility / Text-to-speech* for the clearest audio.
* **Microphone (Speech-to-Text):** Supported in Chrome on Android and desktop Chromium browsers. If a browser doesn't support speech recognition, YukkuriFlow automatically provides a friendly text input fallback so you can still say your answer out loud and log your win.