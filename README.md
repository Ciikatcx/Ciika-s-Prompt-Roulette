# Prompt Roulette

A party game for your own computer. It asks odd little questions and hides what they are for. *Pick a fruit. Where does the strawberry go on the cake? Pineapple on pizza?* Every answer secretly decides something about a picture: the hair, the outfit, the place, the mood. At the end the game saves your answers as a spreadsheet. Give that to an AI chat (Claude, ChatGPT, Gemini, ...) and it writes one image prompt from everything you picked. Paste the prompt into the picture maker you like, and see what you made without knowing it.

Every character the game describes is an adult. That is built in and cannot be switched off.

![The home screen of Prompt Roulette](screenshots/home.png)

## Download

These links always fetch the newest version:

| Your computer | Download |
| --- | --- |
| Windows 10 or 11 | **[PromptRoulette-win64-sfw.zip](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/releases/latest/download/PromptRoulette-win64-sfw.zip)** |
| Mac with an Apple chip (M1 or newer) | **[PromptRoulette-mac-apple-silicon-sfw.tar.gz](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/releases/latest/download/PromptRoulette-mac-apple-silicon-sfw.tar.gz)** |
| Mac with an Intel chip | **[PromptRoulette-mac-intel-sfw.tar.gz](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/releases/latest/download/PromptRoulette-mac-intel-sfw.tar.gz)** |
| Linux, a normal 64-bit PC | **[PromptRoulette-linux-x64-sfw.tar.gz](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/releases/latest/download/PromptRoulette-linux-x64-sfw.tar.gz)** |

Not sure which Mac you have? Apple menu > About This Mac: "Chip: Apple M..." or "Processor: Intel".

Every version and what changed in it: **[Releases](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/releases)**.

## How a game goes

1. Press **New game** and choose what you are making: a whole image, a character, or a picture with a character you made before. Pick how many questions you want. Everything else can stay as it is.
2. Answer the questions. They look random. You are not told what they decide. That is the game.
3. Can't decide? The fate button picks for you. A question you really don't like can be skipped a few times per game.
4. At the end, **Reveal** shows what each answer really meant, one card at a time. Or keep it a secret and let the picture surprise you.
5. **Download spreadsheet** (or **Copy for AI**) and hand it to an AI chat. You don't have to write anything: the file itself tells the AI what to do. It answers with one ready-made image prompt.

The game does not make pictures and has no AI inside. You bring your own AI chat and your own picture maker.

| A question | The end of a game | The reveal |
| --- | --- | --- |
| ![A question: which of these animals would you ask for advice?](screenshots/question.png) | ![The finish screen with the download, copy and reveal buttons](screenshots/finish.png) | ![The reveal: each card shows what an answer really decided](screenshots/reveal.png) |

## What's in it

- **Over 1,000 disguised questions** in 16 kinds: sliders, emoji grids, rankings, "pick a spot" boards, wheels, dice, cards, a keypad, yes/no, pick one, pick many, type your own answer and more.
- **Three kinds of game.** A whole image, as always. A character only (from version 1.6): who they are and what they look like, with or without an outfit, and no place, pose or camera; the AI writes a description you can put into any scene. And a picture with a character you made before (from version 1.7): the game only asks about the picture, and the same character can star in as many pictures as you like, in their own outfit or a new one.
- **A place for your characters** (from version 1.8): the Characters screen keeps every character you finished. Rename them, give them a ★, filter them by theme, and put one into a picture with one click.
- **Two levels:** SFW (everyday looks, nothing racy) and Suggestive (the flirty side: swimwear, low necklines, teasing looks, and never more than that).
- **Themes** such as fantasy, sci-fi, pirate, noir or gothic horror, each with its own roles, places and outfits. Pick one, or let the questions decide.
- **Pass-and-play:** add two or more names and take turns, one question each.
- **Plain mode:** asks the real thing instead ("What color is the hair?") for when you want to build exactly what you have in mind.
- **Your switches:** turn whole subjects off (pets, tattoos, weapons, magic and many more), or single themes, art styles and picture finishes. Presets set a whole list with one click ("Fantasy", "Photos", "Black and white", "Just the person"), and you can save your own. Ask for close-ups only or full body only.
- **A tutorial:** a quick tour of every screen the first time, and a ❓ button that explains the screen you are on.
- **Seeds and history:** every game has a seed such as `pink-otter-4821` to replay the same questions, and every game you played can be opened again. A game you never revealed keeps its summary to itself in the lists; a switch at the top ("Blind games") lets the list show your favorites or all of them anyway, and the games stay blind.
- **Decoys:** some questions decide nothing at all. You will not know which.
- **Looks:** 14 color themes from Candy to Terminal, plus holiday looks.
- **Two mascots**, Kiira and Lav, who keep you company and give nothing away.
- **Your own questions:** the whole question bank is plain text files you can add to. `content/README.md` in the download explains how.
- **Help when it breaks:** switch on the error log in Settings and the game writes down errors in a file on your computer. Nothing is sent; you decide whether to pass the file on.

## Start

**Windows:** unzip the folder anywhere you like (not inside the zip), then double-click `PromptRoulette.exe`. A small black window opens, and then your web browser opens the game. The black window is the app: leave it open while you play.

**Mac:** double-click the downloaded file, move the `PromptRoulette` folder out of Downloads, and double-click `PromptRoulette` inside it. macOS stops it the first time; the `README.txt` in the folder shows the two ways to allow it. The Mac version is new and has been tried less than the Windows one.

**Linux** (new, and not yet tried on a real Linux computer): unpack the file, then start `PromptRoulette` inside the folder: in a terminal with `./PromptRoulette`, or in your file manager with right-click > "Run as a Program". A plain double-click often does nothing on Linux. It needs a normal 64-bit PC (Intel or AMD) with a common desktop Linux such as Ubuntu, Mint, Fedora, Arch or SteamOS.

Every download has a `README.txt` with more: how to quit, where your games are saved, and how to update.

## If your computer warns you

The app is home-made and not signed with a paid certificate, so Windows and macOS do not recognise it.

- **"Windows protected your PC":** click "More info", then "Run anyway".
- **Antivirus removed `PromptRoulette.exe`:** it is a false alarm that small home-made programs often get. Restore the file and add an exception for the folder.
- **A firewall question:** you can say no. The game only talks to your own computer.
- **macOS says it cannot be opened, or is "damaged":** do not move it to the Trash. Follow "The first start" in the `README.txt`.

## Private by design

The game runs only on your computer. No accounts, no tracking, and your games and answers never leave it.

It goes online for one thing only: updates. It asks this page for the newest version number when you click **Settings > Updates > Check for updates** (or switch on the automatic check there, which is off until you say so), and it downloads a new version only when you press **Update now** yourself. Nothing about you is sent.

The questions never ask for anything real about you: no names, numbers, addresses or birthdays.

## Updating

Settings > Updates tells you when a new version is out.

**From version 1.1 on:** press **Update now** there. The game downloads the new version from this page, checks that it is the real file, puts it in place of the old one and restarts. Your games, your settings and your own questions stay. From version 1.2 on there is also **Install from a file**, for a download you fetched yourself: the game finds it in your Downloads folder, checks it and installs it the same way. If the new version does not start, the old one is put back.

**From version 1.4 on** the game keeps the version it replaced, so you can change your mind: **Settings > Updates > Go back to version ...** puts it back and restarts. Your games, your settings and your own questions stay.

**From version 1.0, or by hand:** download with the links above, then:

1. Quit the game.
2. Copy the new program and the new `content` folder over the old ones.
3. Keep your `data` folder. That is where your games are.

## Something wrong, or an idea?

Tell Ciika, or [open an issue](https://github.com/Ciikatcx/Ciika-s-Prompt-Roulette/issues) on this page. It helps to say which version you have (it is on the home screen) and whether you are on Windows, a Mac or Linux.

---

Made by Ciika. The mascots Kiira and Lav belong to their creators; please don't reuse their pictures.

This page holds the downloads only.
