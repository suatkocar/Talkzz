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

https://github.com/user-attachments/assets/450783fa-4937-4c9a-8d94-ee7a1260c51f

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
    <img src="docs/images/menu-light.webp" width="340" alt="The menu: I speak any language, it writes English, pastes the translation, then the microphone, Talkzz Cloud, Copy Last Dictation, Settings and Quit">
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

**Who translates.** An invited account translates in the cloud. OpenAI and Azure translate with your own key. With ElevenLabs, Deepgram, or a model on this Mac, Apple translates on your Mac; that needs macOS 26 or later and covers fewer languages. The menu shows which, and offers the download where one is needed. For all of them, add an OpenAI or Azure key **Only for translation** in Settings → Speech. It gets your text and never your voice.

### Download once. Speak offline.

Pick a model, try it with your own voice, and dictate without the internet.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/models-dark.webp">
    <img src="docs/images/models-light.webp" width="700" alt="Settings, Speech: Talkzz Cloud, your own key, and the models on this Mac: Nemotron Labs Unified with 25 languages and 706 MB, Whisper Large v3 Turbo with 100 languages and 846 MB, in use, and Apple Dictation, built into macOS">
  </picture>
</p>

Apple Dictation needs macOS 26 or later. The first time you use a language, macOS may get it from Apple.

## Sixty languages. Automatic detection.

Leave language on Automatic or pin the one you speak most. Switch languages mid-day without changing a setting. Works offline too, in up to 100 languages. With your own key, your provider decides which languages it understands.

<details>
<summary>All sixty</summary>
<br>

Afrikaans, Arabic, Armenian, Assamese, Azerbaijani, Bengali, Bosnian, Bulgarian, Cantonese, Catalan, Chinese (Simplified), Czech, Danish, Dutch, English, Estonian, Filipino, Finnish, French, Galician, German, Greek, Gujarati, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Malayalam, Marathi, Nepali, Norwegian Bokmål, Odia, Persian, Polish, Portuguese, Punjabi, Romanian, Russian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tamil, Telugu, Thai, Turkish, Ukrainian, Urdu, Vietnamese.

</details>

## Install

1. Download [Talkzz.dmg](https://github.com/suatkocar/Talkzz/releases/latest/download/Talkzz.dmg) and open it.
2. Drag **Talkzz** to Applications, then open it from there.
3. Choose how to run it, allow the microphone and the keyboard, and say your first sentence.

Talkzz stays quietly at the top of your screen until you press fn.

For macOS 14 or later, on Apple Silicon & Intel. Signed with Developer ID and notarized by Apple.

### Two permissions, and why

| Permission | What it is for |
| --- | --- |
| **Microphone** | To hear you when you press fn. It listens only while you dictate. |
| **Accessibility**<br>From macOS 27.3 on: **System & App Protection Override** | To notice fn and type at your cursor. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/permissions-dark.webp">
    <img src="docs/images/permissions-light.webp" width="500" alt="The setup step Let Talkzz hear and type, with Microphone and System & App Protection Override">
  </picture>
</p>

A small card beside System Settings shows what to press next. On macOS 27.3 and later that is **+**, then Talkzz, then **Override System Protections**. With **Choose Apps**, Talkzz cannot type everywhere. macOS warns about everything this could allow. Talkzz uses it only to notice fn and to type your words.

## Updates that never interrupt

When an update is ready, a small dot appears on the menu bar icon. Nothing pops up while you work. A window with what is new opens only when you start Talkzz. Install it, skip it, or be reminded later.

Choose **Update to Talkzz…** in the menu when it suits you, or look yourself with **Check Now** in Settings → General. Talkzz asks talkzz.app every time it starts, and once a day while it stays open, whether there is a new version. The update comes from the [releases](https://github.com/suatkocar/Talkzz/releases) on this page and is installed only if it carries our signature. What is new in each version is in the [changelog](CHANGELOG.md).

## Never recorded unless you ask. Never tracked.

- **On this Mac.** When you choose an offline model or Apple’s built-in dictation, your voice never leaves your Mac. Neither does your text, unless you add a key “Only for translation”: its provider then gets your text to translate it. Without such a key, Talkzz does not use the internet while it listens.
- **Your own key.** It is kept only in macOS Keychain. Audio streams straight from your Mac to the provider you chose and never passes through our server.
- **Invited account.** Your voice goes through talkzz.app, becomes text and is translated if you want. We save neither your voice nor your text. Speech and translation run at our cloud provider. For each invited account we keep a name, a one-way code for its Mac and its monthly usage, nothing you said.
- **Your history, only if you want it.** Talkzz saves nothing you say unless you turn on **Keep my dictations** in Settings → History. Then they stay on your Mac, with their sound if you like: not with us, not in iCloud.
- **A dropped connection loses nothing.** What you said waits on your Mac until you press **Try Again**. If you quit before that, Talkzz asks first.
- **No hidden accounts, no trackers.** Until you choose how to run it, Talkzz connects only to look for updates.

Model files download directly from Hugging Face, only when you choose Download. The full text is on the [privacy page](https://talkzz.app/privacy).

## Questions

**Do I need an account?**<br>
No. Your own key or a model on this Mac works without one. An invited account needs a personal link, and each link works once on one Mac.

**Can I use another key than fn?**<br>
Yes, in Settings → General → Dictation key. A single key such as Right ⌥ works, or a combination with ⌘, ⌥ or ⌃.

**fn also opens Emoji & Symbols, or changes my keyboard.**<br>
macOS uses this key too. The setup offers **Set to Do Nothing**. Later you find it in System Settings → Keyboard.

**My words did not appear.**<br>
They are on your clipboard, so press ⌘V. This happens in password fields, or when you change the window before the text is pasted. **Copy Last Dictation** in the menu brings back the last text.

**Can other sounds be quiet while I dictate?**<br>
Yes. Turn on **Mute other sounds** in Settings → General. They come back the moment you stop.

**Can Talkzz send my message, too?**<br>
Yes. Turn on **Press Return after pasting** in Settings → General, always or only when you press the dictation key twice. A key such as ⌃ fn to start over while you speak is there as well, and what you had copied can come back after each dictation.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/general-dark.webp">
    <img src="docs/images/general-light.webp" width="700" alt="Settings, General: fn as the dictation key and ⌃ fn to start over, then Press Return after pasting and Keep the text on the clipboard, then appearance, permissions and updates">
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
