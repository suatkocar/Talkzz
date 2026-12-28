# Changelog

What is new in each version of Talkzz.

## 1.0.5 — 28 December 2026

- **Your History, with fn + ⌘.** What you dictated comes back: press Return to put it in again, type to find it, pin what you need often, or pick several and put them in one after the other. They appear as cards along the bottom of your screen, in front of the Dock, each with the name of the app it went into; a list, or a tray that stays open, is in Settings → General. Settings → History holds the same texts, and what you pin or delete in one place changes in the other too. You choose there how long they stay: until Talkzz quits, a week, a month, a year, or forever. If your dictation key is a letter, this shortcut starts off until you assign one in Settings → General.
- **Say it now, put it in later.** End a dictation with fn + ⌘ and its text waits. Press fn + ⌘ again wherever you want it.
- **No more words without a place.** If you clicked somewhere else while you spoke, the text returns to the field you began in. If no field takes it, Talkzz tells you within a moment, and fn + ⌘ puts it where you click.
- **Hold to talk.** Choose **Hold** in Settings → General → Dictate, and Talkzz listens for as long as you hold the key. A short press still works as before.
- **Hands free.** Say “Hey Talkzz” and speak. Pause, and “Clear” starts over, “Bring it back” restores what you cleared, “Done” ends it, and “Send it” ends it and presses Return. You can choose other words or your own, and Talkzz can learn how you say them. While it is on, your Mac listens for your word; what it hears stays on your Mac and is not kept. Off until you turn it on in Settings → General.
- **Take back.** Press fn + ⌥ and the last text is removed while what you typed yourself stays. Hold it for half a second to clear the whole field when a text from Talkzz is in it; ⌘Z brings everything back. Alongside it, fn + ⌃ to start over while you speak is on now too, and Esc within 6 seconds brings back what it cleared. Settings → General turns each off or assigns another key, and keeps what you already chose.
- **Where nothing can be pasted,** on the screen of another computer for example, Talkzz asks once and types your text letter by letter, remembering that app.
- **Settings that show what they do.** Every row opens and plays what it changes on a keyboard layout matching the one in front of you. The menu matches the same look.
- **New here?** The first step now is speaking. On a Mac with Apple silicon, setup offers a choice in many languages: More accurate or Faster. Where the small, quick model is about as accurate, it is the only one offered. Your texts are kept on your Mac from the start, each with the name of the app it went into and without audio, for as long as you choose in Settings → History. If you already used Talkzz without keeping dictations, texts stay until Talkzz quits and nothing is written to disk except what you pin, until you choose a longer period.
- **Passwords stay out.** What you say into a password field is not typed, not kept on the clipboard or in History, and not translated; it stays on the panel with a **Copy** button.
- **Without Accessibility permission, too.** If you prefer not to grant system-wide control, press your key, speak, press it again, and press ⌘V where you write. In apps you allow one by one in System Settings, text still goes in by itself.
- **80 languages in the menu, up from 60.** Adds 20 languages (23 menu choices including scripts): Albanian, Amharic, Bashkir, Belarusian, Burmese, Chinese (Traditional), Croatian, Georgian, Khmer, Kurdish (Kurmanji), Kurdish (Sorani), Kyrgyz, Lao, Mongolian, Norwegian Nynorsk, Serbian (Cyrillic), Serbian (Latin), Sinhala, Tajik, Tatar, Turkmen, Uzbek (Cyrillic), and Uzbek (Latin). Talkzz Cloud hears 60 languages and translates into all 80 (83 choices); all 80 have offline packs on your Mac, and a Whisper model with no language pinned still hears up to 100 languages on its own. Choosing a language that Talkzz Cloud or your current key does not cover opens **Settings → Speech** to download its pack once; once it is on your Mac, picking it switches to **On this Mac**. On Intel Macs, TinyASR stands first for the new languages, marked “not tried on an Intel Mac”.
- **A model for each language you speak.** Tell Settings → Speech which languages you speak to see which offline model gets the most words right on your Mac (out of 100 measured words) and how large it is, and test two models side by side with one sentence. When you prefer a smaller download that writes word by word, you can also pick a compact 32–42 MB pack (37 TinyASR packs from `TelegramMessenger/TinyASR`, GPL-3.0-or-later, downloaded directly from the maker and run in a separate open-source helper, `tinyasr-cli`, `https://github.com/suatkocar/tinyasr-cli`).
- **Speak more than one language?** Choose **Any of my languages**, and with each dictation Talkzz hears which one you speak, even when you speak quietly. If you also add Kurdish or Kyrgyz (which the language listener does not cover), **Any of my languages** stays active for your other languages.
- **Local models read whole turns.** A short pause no longer cuts your sentence, and final text arrives sooner after you stop.
- **Offline translation on your Mac in 63 languages.** Whole-text macOS translation arrives sooner and keeps pronouns consistent across sentences. An optional 1.35 GB download (**Hy-MT3**, Apache-2.0) translates 63 languages offline (including Croatian, Serbian in Cyrillic and Latin, Albanian, Traditional Chinese, Burmese, Khmer, and Uzbek). For six directions to and from English (Turkish ↔ English, German/French/Spanish/Japanese → English), optional **QuickMT** packs (363–410 MB each, CC BY 4.0) can also be chosen in Settings → Speech, with their size shown beside them, and their time and score where we have them.
- **Faster response.** Pressing Return after pasting fires as soon as the app reads the text (9–13 ms median where supported, instead of a fixed 200 ms wait). Words from your own key arrive sooner after you stop.
- **More languages work as expected.** Norwegian, Filipino, and Cantonese now work with local models and your own key, and Apple Dictation listens in your Mac's language instead of always English.
- **Apple Dictation in German, French, Spanish, and Italian** uses macOS's newer engine (downloaded once by macOS), so a pause no longer cuts a sentence. One trade-off from Apple's engine: spoken line breaks such as “neue Zeile” or “à la ligne” stay as words instead of inserting a new line.

Fixed:
- A personal link opened in the browser now connects Talkzz. Before, nothing happened.
- When an app froze for a moment, text could be lost or pasted twice.
- When a password manager or browser forgot to release secure keyboard focus, Talkzz stopped typing until it did; it now types normally while still never typing into password fields.
- A quick fn + C (Control Center) no longer starts a dictation.
- Pressing your dictation key again before the previous text arrived no longer drops what you say next; it starts the next dictation.
- Two dictations in a row no longer stick together without a space.
- Deleting a text from History also removes it from the panel and from **Copy Last Dictation**.
- Unpinning the only saved copy of a text asks for confirmation everywhere.
- With Apple Dictation, words cleared with **Start over** could come back.
- With your own ElevenLabs key, a dictation longer than 35 seconds could drop words.
- Long Chinese and Japanese texts no longer get stray spaces between pieces.
- With a Whisper model and no language chosen, short sentences rarely switch to another script once Settings → Speech knows your languages.
- On Dvorak and Turkish F keyboards, text is now pasted properly.
- An item last copied on your iPhone (Universal Clipboard) no longer delays pasting.
- Closing a language download window without downloading no longer leaves Talkzz thinking the language is still downloading.
- Saved audio recordings now use the date and time in Finder instead of only a number.

## 1.0.4 — 24 December 2026

Three new choices in Settings → General. Nothing changes until you make one.

- **Press Return after pasting.** Talkzz sends your message for you, always or only when you press the dictation key twice to end.
- **Keep the text on the clipboard.** As before, or only when it could not be pasted: then what you had copied comes back, a picture or a file too.
- **Start over.** A key such as ⌃ fn clears what you have said so far, and Talkzz listens on.

In History, **Show in Finder** opens the folder your dictations are kept in.

## 1.0.3 — 24 December 2026

- **History.** Turn on **Keep my dictations** in Settings → History, and they stay on your Mac to listen to, read and copy again. It is off until you turn it on, and nothing of it goes to us, to iCloud or into Time Machine.
- **Try Again.** When a dictation cannot be written down, for example because the internet is gone, it waits. Press **Try Again** on the panel or in the menu. If you quit and it would be lost, Talkzz asks you first.
- **Translate in more ways.** The menu shows which languages your Mac can write, and lets you download the ones Apple has. For all sixty, add an OpenAI or Azure key **Only for translation**: it gets your text, never your voice.
- **Your own OpenAI key** now translates with a newer model. OpenAI switches the old one off on 14 January 2027, so update before then.
- **Mute other sounds.** Music and videos are silent while you dictate, and come back when you stop. Off until you turn it on in Settings → General. In a call the others stay audible (macOS 14.2 or later).
- **Settings** is larger and calmer, on three pages: General, Speech and History. Talkzz Cloud, your own key and the models on your Mac are together under Speech.

## 1.0.2 — 23 December 2026

- **Setup shows you what to press.** A small card beside System Settings points at the next button, step by step, and goes away when Talkzz has its permission.
- **You see what is new when you start Talkzz.** If there is a new version, its window opens. While Talkzz stays open there is only the dot on the menu bar icon, as before.
- **No missed updates without a connection.** If there is none when Talkzz starts, for example right after you log in, it looks again a few moments later.
- **Update to Talkzz…** no longer leaves the menu open in front of the window.

## 1.0.1 — 23 December 2026

- **You hear of updates sooner.** Talkzz looks for a new version every time it starts, and once a day while it stays open. Before, the dot could stay away on a Mac with an app that keeps all other apps up to date.
- **A personal link gets an answer you can see.** Press **Open in Talkzz**, and Settings shows that you are connected, or why it did not work.
- **No lost words with a Deepgram key.** The end of a dictation now arrives in full on a slow or interrupted connection.
- **The menu bar icon stays visible beside the update dot** on a dark menu bar.
- **The version** is at the bottom left of Settings.

## 1.0.0 — 23 December 2026

The first public version.

- **Press fn, speak, press fn again.** Your words appear while you speak and land at your cursor, in any app. A copy stays on your clipboard.
- **Live translation.** What you say on the left, the translation on the right, sentence by sentence. Paste the translation, what you said, or both.
- **Sixty languages,** with automatic detection.
- **Three ways to run it:** an invited account, your own key from Azure, OpenAI, ElevenLabs or Deepgram, or a model on your Mac.
- **Works without the internet.** Download Whisper Large v3 Turbo or Nemotron Labs Unified, or use Apple Dictation on macOS 26 and later. You can try a model with your own voice first.
- **One small menu** for languages, translation, what gets pasted, the microphone, and your last dictation.
- **Yours to set:** another dictation key, light or dark, sounds, and opening at login.
- **Quiet updates.** A small dot on the menu bar icon when there is a new version, and nothing that pops up.
