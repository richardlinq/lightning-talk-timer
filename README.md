# Lightning Talk Timer

A single-file, offline countdown timer for lightning talks, styled like a retro CRT terminal.

**Live:** https://richardlinq.github.io/lightning-talk-timer/

## Why this exists

On August 9, 2026, I hosted the lightning talks on the main stage at Community Over Code Asia 2026 in Beijing. Right before the session I realized I didn't have a good countdown timer to put on screen for the speakers. So I vibe-coded this one on the spot with an AI assistant, and used it to keep time for every talk that morning.

It's a one-off piece of AI-assisted coding, not a polished product. I'm keeping it here as a small record of that day, and in case it's useful for your next meetup.

2026 年 8 月 9 日，我在北京 Community Over Code Asia 2026 主论坛主持闪电演讲。开场前发现手边没有一个好用的倒计时器，就当场用 AI vibe coding 了一个，那天上午每位讲者都是用它计时的。放在这里，留个纪念，也给下次办活动的朋友拿去用。

## Usage

Open `index.html` in any browser (or use the live link), press **F** for fullscreen, then **Space** to start.

| Key | Action |
|---|---|
| Space / click | Start / pause |
| R | Reset |
| F | Fullscreen |
| M | Sound on/off (beeps at 1 minute left and at zero) |
| 1–9 | Set duration in minutes |
| L | Switch language (English / 中文) |

Custom duration via URL: `?t=120` (seconds) or `?t=2:00` (min:sec), e.g.
https://richardlinq.github.io/lightning-talk-timer/?t=2:00

The interface is in English by default. Switch to Chinese with **L**, the `EN | 中` toggle in the top-right corner, or `?lang=zh` in the URL; the choice is remembered in the browser.

Default is 5 minutes. No dependencies, no network needed.

## License

MIT
