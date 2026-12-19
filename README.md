# Halftone comic animation skill

Make a halftone style animated video with code. You give Claude Code, Codex or Cursor a topic. It animates a printed comic page with Ben-Day dots and renders an MP4 on your computer.

[<img src="previews/comic-panels.gif" alt="Halftone comic animation skill" width="640">](https://reelstyles.com/style/comic-panels?utm_source=halftone-comic-animation-skill)

The clip above was made with this kit. [Watch the full example film with sound](https://reelstyles.com/style/comic-panels?utm_source=halftone-comic-animation-skill).

This kit is free, MIT licensed and needs no API key or video model. You can use it in paid work.

## Install

```
npx skills add reelstyles/halftone-comic-animation-skill
```

This needs Node.js and works with Claude Code, Codex, Cursor, Gemini CLI and other coding agents. Then tell your agent **"set up ReelStyles"**. It checks for Node.js 22+, ffmpeg and Chrome, and asks before it installs anything.

In Claude Code you can also add it as a plugin:

```
/plugin marketplace add reelstyles/halftone-comic-animation-skill
/plugin install halftone-comic-animation-skill@halftone-comic-animation-skill
```

## Make a video

Ask your agent for **"a 30 s comic video about the bank run that broke a town"**. It plans the shots, shows you the plan, draws the scenes in code and renders the film with HyperFrames. The first video takes about 20 minutes, setup included.

## What you get

- Four printing inks with real halftone dots and a slight print shift
- Balloons, star bursts and sound words
- Four characters that can act, and six places
- Templates for 16:9 and 9:16, with word subtitles

Step-by-step guide: [Halftone animation video with Claude Code](https://reelstyles.com/blog/halftone-animation-video-claude-code?utm_source=halftone-comic-animation-skill)

## What it runs and downloads

- The setup script shows each install command and asks first. On Linux without Node it runs nvm's official installer, which ships in `setup/`.
- Rendering runs HyperFrames through npx. HyperFrames downloads its own headless Chrome.
- The film pages load the GSAP animation library from jsDelivr. Free narration uses Kokoro, and its voice model downloads the first time.
- Your topics, scripts and films stay on your computer.

## Licence

MIT, see LICENSE. Open-source parts keep their own licences, see `LICENSES` in the kit.

## More styles

This is one style from [ReelStyles](https://reelstyles.com/?utm_source=halftone-comic-animation-skill), a library of 161 video styles for coding agents. 10 of them are free in [reelstyles-free](https://github.com/reelstyles/reelstyles-free). The others are paid, from $9.
