<p align="center">
  <img src="docs/images/icon.png" width="112" height="112" alt="Talkzz icon">
</p>

<h1 align="center">Talkzz</h1>

<p align="center">
  <b>Press fn. Speak. It lands at your cursor.</b><br>
  A small Mac app that writes while you speak, and puts the text right where you are typing.
</p>

<p align="center">
  <a href="https://github.com/suatkocar/Talkzz/releases/latest/download/Talkzz.dmg"><b>Download for Mac</b></a> &nbsp;·&nbsp;
  <a href="https://talkzz.app">talkzz.app</a> &nbsp;·&nbsp;
  <a href="https://talkzz.app/privacy">Privacy</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-dark.gif">
    <img src="docs/images/demo-light.gif" width="840" alt="The Talkzz panel while someone speaks: the English words appear on the left, the Spanish translation beside them on the right">
  </picture>
</p>

https://github.com/user-attachments/assets/765ac0ba-705e-436d-a731-70dded308fc2

## One key. Every app.

Use it in Mail, in chat, or in your code editor. Press fn again, and your words land at the cursor, with a copy on your clipboard.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/dictation-dark.webp">
    <img src="docs/images/dictation-light.webp" width="560" alt="The panel during a dictation: finished text in white or black, the newest words in blue">
  </picture>
</p>

Words in blue are the newest ones and may still change while you speak.

## Speak your language. Paste theirs.

Your words on the left, their language on the right, sentence by sentence. Stop, and the translation lands where you are typing.

Paste the translation, what you said, or both — right inside the menu. Languages, translation, what gets pasted, and your microphone, all in one small menu.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/menu-dark.webp">
    <img src="docs/images/menu-light.webp" width="390" alt="The menu: I speak any language, it writes English, pastes the translation, then the microphone, Talkzz Cloud, Hands free, Copy Last Dictation, Settings and Quit">
  </picture>
</p>

## Three ways to run it

Choose where your voice goes, and see plainly what leaves your Mac.

| | How it works | What leaves your Mac |
| --- | --- | --- |
| **Invited account** | Open a personal link sent to you. Live dictation and translation right away, with no sign-up form. | Your voice while you speak. It becomes text, and we save neither. |
| **Your own key** | Connect directly to Azure, OpenAI, ElevenLabs, or Deepgram. Your key stays in macOS Keychain. | Audio goes straight to your provider. Nothing touches our server. |
| **On this Mac** | Download an offline speech model onto your Mac or use Apple’s built-in dictation. Completely offline. | Nothing, unless you add a key for translation. |

Invited accounts are personal. Without a link, use your own key or a model on this Mac.

**Who translates.** An invited account translates in the cloud. OpenAI and Azure translate with your own key. With ElevenLabs, Deepgram, or a model on this Mac, Apple translates on your Mac; that needs macOS 26 or later. For 63 languages offline you can download Hy-MT3 (1.35 GB), or choose a per-direction QuickMT pack (363–410 MB; six directions to and from English). Talkzz Cloud translates into all 80 languages. The menu shows which, and offers the download where one is needed. For all of them, add an OpenAI or Azure key **Only for translation** in Settings → Speech. It gets your text and never your voice.

### Download once. Speak offline.

Pick a language in Settings → Speech to see how many of 100 words each model gets right on your Mac, try two models side by side with one sentence, or choose one of 37 compact 32–42 MB TinyASR packs (run in a separate open-source helper, tinyasr-cli).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-dark.webp">
    <img src="docs/images/models-light.webp" width="700" alt="Settings, Speech: one sentence, as two models on this Mac have written it. Cohere Transcribe 2 Nano, 335 MB, wrote “ten minutes”, TheWhisper Turbo, 486 MB, wrote “10 minutes”, and each has a button to keep it. Above them Talkzz Cloud and your own key">
  </picture>
</p>

Apple Dictation needs macOS 26 or later. The first time you use a language, macOS may get it from Apple.

## Eighty languages. Automatic detection.

Talkzz Cloud hears 60 languages and translates into all 80. All 80 languages in the menu (83 choices including separate scripts for Chinese, Serbian, and Uzbek, and both Kurmanji and Sorani Kurdish) work offline on your Mac; with a Whisper model and no language pinned, offline dictation still hears up to 100 languages on its own. Choose **Any of my languages** to detect automatically among the languages you speak on this Mac, or pin one language. If you pick a language that Talkzz Cloud or your current key does not cover, the row opens **Settings → Speech** so you can download its offline pack once; once it is on your Mac, choosing it switches to **On this Mac**. With your own key, your provider decides which languages it understands.

<details>
<summary>All eighty (83 language and script choices)</summary>
<br>

Afrikaans, Albanian, Amharic, Arabic, Armenian, Assamese, Azerbaijani, Bashkir, Belarusian, Bengali, Bosnian, Bulgarian, Burmese, Cantonese, Catalan, Chinese (Simplified), Chinese (Traditional), Croatian, Czech, Danish, Dutch, English, Estonian, Filipino, Finnish, French, Galician, Georgian, German, Greek, Gujarati, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Khmer, Korean, Kurdish (Kurmanji), Kurdish (Sorani), Kyrgyz, Lao, Latvian, Lithuanian, Macedonian, Malay, Malayalam, Marathi, Mongolian, Nepali, Norwegian Bokmål, Norwegian Nynorsk, Odia, Persian, Polish, Portuguese, Punjabi, Romanian, Russian, Serbian (Cyrillic), Serbian (Latin), Sinhala, Slovak, Slovenian, Spanish, Swahili, Swedish, Tajik, Tamil, Tatar, Telugu, Thai, Turkish, Turkmen, Ukrainian, Urdu, Uzbek (Cyrillic), Uzbek (Latin), Vietnamese.

</details>

## Install

1. Download [Talkzz.dmg](https://github.com/suatkocar/Talkzz/releases/latest/download/Talkzz.dmg) and open it.
2. Drag **Talkzz** to Applications, then open it from there.
3. Speak first, let it write in every app, then choose how to run it.

Talkzz stays quietly at the top of your screen until you press fn.

For macOS 14 or later, on Apple Silicon & Intel. Signed with Developer ID and notarized by Apple.

### Two permissions, and why

| Permission | What it is for |
| --- | --- |
| **Microphone** | To hear you when you press fn. It listens only while you dictate, or for your word if you turn on **Hands free**. |
| **Accessibility**<br>From macOS 27.3 on: **System & App Protection Override** | To notice fn, find the field you dictate into, and type there. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/permissions-dark.webp">
    <img src="docs/images/permissions-light.webp" width="600" alt="The setup step And now in every app: the same sentence in Mail, Chat and Notes, the fn key lit on a keyboard, and what Talkzz uses the permission for, with Later and Open System Settings">
  </picture>
</p>

A small card beside System Settings shows what to press next. On macOS 27.3 and later that is **+**, then Talkzz, then **Override System Protections**. With **Choose Apps**, Talkzz types in the apps you choose; in all others you press ⌘V. Or choose **Later** in the setup: then you press ⌘V everywhere. macOS warns about everything this could allow. Talkzz uses it only to notice your key, to find the field you dictate into, and to put your text there, with a space before it where one is missing, or take it back.

## Updates that never interrupt

When an update is ready, a small dot appears on the menu bar icon. Nothing pops up while you work. A window with what is new opens only when you start Talkzz. Install it, skip it, or be reminded later.

Choose **Update to Talkzz…** in the menu when it suits you, or look yourself with **Check Now** in Settings → General. Talkzz asks talkzz.app every time it starts, and once a day while it stays open, whether there is a new version. The update comes from the [releases](https://github.com/suatkocar/Talkzz/releases) on this page and is installed only if it carries our signature. What is new in each version is in the [changelog](CHANGELOG.md).

## Never recorded unless you ask. Never tracked.

- **On this Mac.** When you choose an offline model or Apple’s built-in dictation, your voice never leaves your Mac. Neither does your text, unless you add a key “Only for translation”: its provider then gets your text to translate it. Without such a key, Talkzz does not use the internet while it listens.
- **Your own key.** It is kept only in macOS Keychain. Audio streams straight from your Mac to the provider you chose and never passes through our server.
- **Invited account.** Your voice goes through talkzz.app, becomes text and is translated if you want. We save neither your voice nor your text. Speech and translation run at our cloud provider. For each invited account we keep a name, a one-way code for its Mac and its monthly usage, nothing you said.
- **Your history stays on your Mac.** Talkzz keeps the text of what you dictate and the name of the app it went into, so you can find it again: not with us, not in iCloud. Audio is kept only if you ask for it. Settings → History sets how long; choose **Until Talkzz quits**, and nothing is written to disk except what you pin. If you used Talkzz before version 1.0.5, your previous setting stays as it was.
- **A dropped connection loses nothing.** What you said waits on your Mac until you press **Try Again**. If you quit before that, Talkzz asks first.
- **No hidden accounts, no trackers.** Until you choose how to run it, Talkzz connects only to look for updates, and to get Apple’s dictation in your language when your Mac does not have it.

Model files download from GitHub or Hugging Face (TinyASR packs from TelegramMessenger/TinyASR and QuickMT packs from quickmt on Hugging Face), only when you choose Download or “Any of my languages”, and every file is verified by checksum before use. If your Mac lacks Apple’s dictation in your language, macOS gets it from Apple. The full text is on the [privacy page](https://talkzz.app/privacy).

## Questions

**Do I need an account?**<br>
No. Your own key or a model on this Mac works without one. An invited account needs a personal link, and each link works once on one Mac.

**Can I use another key than fn?**<br>
Yes, in Settings → General → Dictate. A single key such as right option works, or a combination with ⌘, ⌥ or ⌃.

**fn also opens Emoji & Symbols, or changes my keyboard.**<br>
macOS uses this key too. The setup offers **Set to Do Nothing**. Later you find it in System Settings → Keyboard.

**My words did not appear.**<br>
Press fn + ⌘ to open your History and press Return to put any text at your cursor. If you clicked away while speaking, text returns to the field you began in; if no field takes it, Talkzz tells you within a moment. What you say into a password field is never typed or kept; it stays on the panel with a **Copy** button.

**Can other sounds be quiet while I dictate?**<br>
Yes. Turn on **Mute other sounds** in Settings → General. They come back the moment you stop.

**Can Talkzz send my message, too?**<br>
Yes. Turn on **Press Return after pasting** in Settings → General, always or only when you press the dictation key twice. fn + ⌃ starts over while you speak, fn + ⌥ takes the last text back, fn + ⌘ opens History, and **Hands free** lets you control dictation by voice (“Hey Talkzz”, “Clear”, “Bring it back”, “Done”, “Send it”), and what you had copied can come back after each dictation.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/general-dark.webp">
    <img src="docs/images/general-light.webp" width="700" alt="Settings, General: Dictate with fn, Start over with fn + control, Take back with fn + option, History with fn + command, and Hands free. Below them Press Return after pasting, Keep the text on the clipboard, If I click away while speaking and Where nothing can be pasted">
  </picture>
</p>

**Is the source code here?**<br>
No. This page holds the app, its releases and its updates.

**How do I remove it?**<br>
Remove your key or disconnect your account under Settings → Speech. Quit Talkzz and move it to the Trash. Its settings, its models and the dictations you kept are in `~/Library/Application Support/Talkzz`.

**Something does not work.**<br>
[Open an issue](https://github.com/suatkocar/Talkzz/issues) with your macOS version and what you saw. Please never paste your personal link or a key there.

## License

Talkzz is free to use, at home and at work. It is not open source. The terms are in [LICENSE.md](LICENSE.md), and the open source software inside it is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Talkzz also ships with an independent open-source helper program, `tinyasr-cli` (GPL-3.0-or-later), which runs in its own process over standard pipes for optional TinyASR packs. Its complete source code and build scripts are at [github.com/suatkocar/tinyasr-cli](https://github.com/suatkocar/tinyasr-cli).
