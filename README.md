# Morse Code Listening Trainer

🎧 **[Try the live preview in your browser](https://netjump.github.io/Morse-Code-Listening-Trainer/morse-code-listening-trainer.html)** 🚀

A small tool for practising Morse code **by ear** until it sticks. It plays characters, you type what you heard, and it keeps track of which ones you know well and which ones need more work.

It only trains listening, not sending.

## Use it offline

The whole tool is a single file: [`morse-code-listening-trainer.html`](morse-code-listening-trainer.html).

1. Download or copy the file to your computer.
2. Open it in a modern web browser.

That's it. There is nothing to install and nothing is loaded from the internet, so it works completely offline. Feel free to copy it to a USB stick or pass it on to others. Only the links to the video course need a connection.

## Use it on your phone

The tool is mobile-friendly: the layout adapts to small screens, and you answer by tapping the on-screen keys, so you don't need a keyboard.

Copy the file to your phone or tablet and open it **in a web browser**. The preview in some file managers and mail apps (for example on iPhone and iPad) may show the page without letting you train.

## Features

- **Choose your characters:** switch letters, digits, umlauts and punctuation on or off, one by one or as a group.
- **Video course lessons:** pick a lesson of the [German Morse course by DL8MH](https://www.youtube.com/playlist?list=PLZjVloEmSdLgGGT_exNDoXzmnV-q0zmET) to activate all characters taught up to that point.
- **Adjustable speed:** 5 to 60 WPM, with optional Farnsworth timing (longer gaps between characters).
- **Groups:** 1 to 10 characters at a time.
- **Clear feedback:** green for correct, red for wrong, each with its own short sound that you can switch off.
- **Repeats:** characters you got wrong are played again until you get them right or reach your limit.
- **Smart selection:** characters you recognise slowly or often get wrong can come up more often.
- **Mastery:** characters can be excluded once you have answered them correctly and quickly enough, often enough. Click an excluded character to bring it back; your statistics are kept.
- **Statistics:** accuracy per session, day and character, average answer time, and which characters you mix up.
- **Legend:** show or hide the Morse code of all active characters.
- **Tidy layout:** collapse the statistics, characters and settings sections when you do not need them. They collapse automatically when you start a training session, and you can open them again at any time.
- **Two languages:** English and German.

## How to use it

1. Choose the characters you already know, or pick a lesson.
2. Click **Start training** and listen.
3. Type what you heard, or click the characters on the screen.

| Key | Action |
|---|---|
| Character keys | Enter what you heard |
| `Space` | Mark a character as not recognised |
| `Backspace` | Delete the last entry |
| `Enter` | Hear it again |
| `→` | Check, or move on to the next group |
| `Esc` | Stop the training |

The **Pause** button stops the sound and the clock. The training also pauses by itself when you enter nothing for 20 seconds after the last character was played. Click **Resume** to carry on.

## Settings

| Setting | Range | Default |
|---|---|---|
| Video course lesson | 1–20 or your own selection | Lesson 1 (E, S, N, O, 0) |
| Character speed | 5–60 WPM | 20 WPM |
| Overall speed (Farnsworth) | 3–60 WPM, at most the character speed | 20 WPM |
| Characters per group | 1–10 | 1 |
| Repeats after a mistake | 0–10 | 1 |
| Pitch | 300–1000 Hz | 600 Hz |
| Volume | 5–100% | 25% |
| Pause before the next group | 0.2–5 s | 1 s |
| Check automatically once all characters are entered | on/off | on |
| Move on to the next group automatically | on/off | on |
| Ask slowly recognised characters more often | on/off | on |
| Ask frequently missed characters more often | on/off | on |
| Play the solution after the last failed attempt | on/off | on |
| Short sound after a correct answer (two high rising notes) | on/off | on |
| Short sound after a wrong answer (one low buzz) | on/off | on |
| Exclude characters once mastered | on/off | on |
| Times correct and fast enough | 1–50 | 10 |
| Fast enough means under | 0.5–15 s | 3 s |
| A wrong answer resets the counter to zero | on/off | on |

## How the numbers work

- **Accuracy** counts only the first attempt. Characters you get right on a repeat are counted separately.
- **Average time** covers answers that were correct on the first attempt, measured from the start of the character's first playback. It includes the tone itself.
- **Mastery** counts first-attempt answers that were correct and under your time limit. A correct but slow answer leaves the counter unchanged.

## Your data

Everything stays on your device. Nothing is sent anywhere, and there are no cookies and no account.

### Where it is stored

Your data is kept in the **local storage** of the browser you use, not in the HTML file itself. It is saved automatically after every change and every answer.

| Entry | Content |
|---|---|
| `morse.settings` | Language, active characters, lesson, all settings, and which sections are collapsed |
| `morse.stats` | Statistics per character and per day, and the mastery counters |

The figures for the current **session** are not stored. They start at zero each time you open or reload the page.

### When it is deleted

- **Reset everything** permanently deletes all statistics. Your settings are kept.
- **Reset session** only clears the figures for the current session.
- **Clearing browser data** (site data or local storage) deletes settings and statistics.
- **Private or incognito windows** usually discard everything when you close them.
- **Automatic clean-up:** some browsers delete stored data by themselves, for example when storage runs low or when you have not opened the page for a while.

Closing the browser, restarting the device or going offline does not normally delete anything.

### When it seems to be gone

Your data does not travel with the file. You start with the default settings and empty statistics when you use another browser, browser profile or device. Depending on the browser, this also happens when you move or rename the file. The old data is usually still there and reappears when you open the file under its previous name and location.

To update the tool, replace the old file with the new one, using the same name and folder. This normally keeps your data.

## Contributing

**Contributions are very welcome!** Whether you are a radio amateur, a developer or learning Morse code yourself, you can help:

- Report a bug or suggest an idea by opening an issue.
- Improve the code or this documentation with a pull request.
- Add another language or the lessons of another Morse course.
- Tell us what helps you learn, and what gets in the way.

There is no build step and there are no dependencies: edit the HTML file, reload it in your browser, and you see the result. Please keep it that way, so the tool remains a single file that works offline.

The interface texts are written in German in the code and translated through the `EN` table, so please add an English translation for every new text.

By contributing, you agree that your contribution is released under the same license as the project.

## License

[Zero-Clause BSD (0BSD)](LICENSE). You may use, copy, change, share and sell this tool for any purpose, without asking and without giving credit. It comes without any warranty.

## Credits

Made by Valentin HB9HTV and Claude Code.

Many thanks to DL8MH for the excellent [video course](https://www.youtube.com/playlist?list=PLZjVloEmSdLgGGT_exNDoXzmnV-q0zmET). The course itself is not part of this project.

73!
