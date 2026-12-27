# Morse Code Listening Trainer

A small tool for practising Morse code **by ear** until it sticks. It plays characters, you type what you heard, and it keeps track of which ones you know well and which ones need more work.

It only trains listening, not sending.

## Use it offline

The whole tool is a single file: [`morse-code-listening-trainer.html`](morse-code-listening-trainer.html).

1. Download or copy the file to your computer.
2. Open it in a modern web browser.

That's it. There is nothing to install and nothing is loaded from the internet, so it works completely offline. Feel free to copy it to a USB stick or pass it on to others. Only the links to the video course need a connection.

## Features

- **Choose your characters:** switch letters, digits, umlauts and punctuation on or off, one by one or as a group.
- **Video course lessons:** pick a lesson of the [German Morse course by DL8MH](https://www.youtube.com/playlist?list=PLZjVloEmSdLgGGT_exNDoXzmnV-q0zmET) to activate all characters taught up to that point.
- **Adjustable speed:** 5 to 60 WPM, with optional Farnsworth timing (longer gaps between characters).
- **Groups:** 1 to 10 characters at a time.
- **Clear feedback:** green for correct, red for wrong.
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

The **Pause** button stops the sound and the clock.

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
| Exclude characters once mastered | on/off | on |
| Times correct and fast enough | 1–50 | 10 |
| Fast enough means under | 0.5–15 s | 3 s |
| A wrong answer resets the counter to zero | on/off | on |

## How the numbers work

- **Accuracy** counts only the first attempt. Characters you get right on a repeat are counted separately.
- **Average time** covers answers that were correct on the first attempt, measured from the start of the character's first playback. It includes the tone itself.
- **Mastery** counts first-attempt answers that were correct and under your time limit. A correct but slow answer leaves the counter unchanged.

## Your data

Settings and statistics are stored only in your browser. Nothing is sent anywhere. Depending on the browser, they may be tied to the file's name and location, so moving or renaming the file, switching browsers or clearing browser data can make them disappear.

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
