# Tuaha Video Skills

**Teach your AI assistant to make clear, professional explainer videos.**

This is a set of 20 video skills written as one plain text file. Give it to Claude, Codex or Gemini, describe the video you want, and the assistant follows a clear way of working: a strong opening, pictures that match the voice, proof on screen, clean sound and a final check.

- [What is it for?](#what-is-it-for)
- [Why use it?](#why-use-it)
- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Install it for every project](#install-it-for-every-project)
- [User guide: make a video in 7 steps](#user-guide-make-a-video-in-7-steps)
- [Requests you can copy](#requests-you-can-copy)
- [The 20 skills](#the-20-skills)
- [Questions and problems](#questions-and-problems)

---

## What is it for?

An AI assistant can write a script or code an animation, but it does not know what makes a video easy to follow. Without guidance it often starts with a greeting, talks over a finished diagram and leaves the sound unchecked.

These skills give it that knowledge. You can use them to:

- **plan** a video: hook, script and shot table
- **build** it: labels, animations, transitions and voice timing
- **improve** one you already have: pace, clarity and sound
- **check** it before you publish

They work best for **explainers, tutorials, product guides, lessons and documentaries**. They are not meant for music videos, vlogs or fast comedy edits.

## Why use it?

| Without the skills | With the skills |
|---|---|
| You explain what "good" looks like in every chat | The assistant reads the same rules each time |
| The video opens with "Hello, welcome to…" | It opens with something that makes people curious |
| The voice says one thing while the screen shows another | Each movement lands on the word that names it |
| The video says two things are equal | The video proves it on screen |
| Every video looks different | Labels, colours and transitions follow one system |
| Problems are found after publishing | A 12-point check finds them first |

**Who it helps**

- **Business owners:** product explainers and customer guides in one consistent style.
- **Teachers and trainers:** lessons that ask, wait and then prove the answer.
- **YouTube creators:** better openings, chapters and endings.
- **Agencies and freelancers:** a shared standard for scripts, edits and reviews.
- **Developers:** ready-made Remotion components and ffmpeg commands.

**Other advantages**

- It is one readable file, so you can open it, change it and keep it.
- It is not tied to one AI company.
- It works for any language. The label examples were tested with English and Bangla.
- You can follow the skills by hand in CapCut, Premiere Pro or any other editor.

## What you need

| To do this | You need |
|---|---|
| Write scripts, shot tables and reviews | Any AI assistant that accepts a file |
| Let the assistant build files on your computer | Claude Code, Codex, Gemini CLI or Google Antigravity |
| Make animated videos from code | [Node.js](https://nodejs.org) and [Remotion](https://www.remotion.dev) |
| Join clips, fix loudness, make preview sheets | [ffmpeg](https://ffmpeg.org) |

The skills are instructions, not a video app. They do not include a voice, music, stock footage or an AI subscription. Remotion has its own licence, and larger companies may need to pay for it, so check its website.

## Quick start

Choose the way that suits you.

### A. In a web chat (easiest, nothing to install)

1. Open Claude, ChatGPT or Gemini in your browser.
2. Attach **`Skills.md`**.
3. Write: *"Use these video skills. Write a 60-second script and shot table about how our delivery service works."*

A web chat is good for scripts, shot tables and reviews. To build the video itself, use option B.

### B. With an assistant on your computer

1. Open this folder in Claude Code, Codex, Gemini CLI or Antigravity.
2. Describe your video.

The assistant finds the skills by itself, through `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`.

## Install it for every project

Install the skills once and you can use them in any folder. Open a terminal **inside this folder** and run the commands for your assistant. The file must be called `SKILL.md` in its new place, and these commands rename it for you.

### Claude Code

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\tuaha-video-skills"
Copy-Item Skills.md "$HOME\.claude\skills\tuaha-video-skills\SKILL.md"
```

Mac or Linux:

```bash
mkdir -p ~/.claude/skills/tuaha-video-skills
cp Skills.md ~/.claude/skills/tuaha-video-skills/SKILL.md
```

### Codex and Gemini CLI

Both read the same place.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills\tuaha-video-skills"
Copy-Item Skills.md "$HOME\.agents\skills\tuaha-video-skills\SKILL.md"
```

Mac or Linux:

```bash
mkdir -p ~/.agents/skills/tuaha-video-skills
cp Skills.md ~/.agents/skills/tuaha-video-skills/SKILL.md
```

### Google Antigravity

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\tuaha-video-skills"
Copy-Item Skills.md "$HOME\.gemini\config\skills\tuaha-video-skills\SKILL.md"
```

Mac or Linux:

```bash
mkdir -p ~/.gemini/config/skills/tuaha-video-skills
cp Skills.md ~/.gemini/config/skills/tuaha-video-skills/SKILL.md
```

**Check that it worked:** start a new session and ask, *"Which video skills do you have?"* The answer should mention `tuaha-video-skills`.

**Update:** run the same commands again with the new `Skills.md`.
**Remove:** delete the `tuaha-video-skills` folder you created.

## User guide: make a video in 7 steps

### Step 1. Describe the video
Copy this and fill it in. Leave out what you do not know, and the assistant will ask or choose a sensible default.

```text
Use the Tuaha video skills to plan a video.

Topic:
Who will watch it:
What they should know or do at the end:
Language:
Length:
Shape: 16:9 (YouTube) or 9:16 (Shorts, Reels, TikTok)
Logo, photos or footage I have:
```

### Step 2. Approve the script
Read it aloud. Changing a sentence now takes a minute, but changing it after the animation is made takes much longer. Check that:

- the first 10 seconds make you curious
- every fact, name and price is correct
- it sounds like something a person would say

### Step 3. Check the shot table
The shot table lists what the voice says, what the screen shows and which word starts each movement. If a row has nothing to show, ask for a better idea.

### Step 4. Make the voice
Record yourself or use a voice generator you have the right to use. Do this **before** the animation, because the voice sets the timing.

### Step 5. Build the pictures
Ask the assistant to build the video in Remotion, or use the shot table as your plan in CapCut, Premiere Pro or another editor. Ask for a few still frames first. They are much quicker to make than the full video.

### Step 6. Run the final check
Say: *"Check the finished video against the final check, look at real frames, and tell me what you could not check."*

Then watch the whole video yourself, once with sound and once without.

### Step 7. Publish
Ask for the title, description and chapters. Credit any borrowed material, and say so if the video is sponsored.

## Requests you can copy

**Plan**

- "Write a 3-minute script and shot table about how Wi-Fi works, for beginners, in Bangla."
- "Give me five different openings for a video about our restaurant ordering app. Use skill 1."

**Build**

- "Build this shot table in Remotion at 1920×1080. Show me four still frames before you render."
- "Use skill 12 to prove these two bars are the same height."
- "Make a 50-second vertical version for YouTube Shorts."

**Improve**

- "Review this video against the final check and list what to fix first."
- "This part feels slow. Use skills 13 and 16 to improve it."
- "Set the loudness with the commands in the skills file."

**Publish**

- "Write the description and chapters. Use skill 20."

## The 20 skills

| Script | Pictures and motion | Sound | Trust and publishing |
|---|---|---|---|
| 1. Open with something familiar | 9. Choose the picture by the job | 17. Put the voice first | 19. Credit borrowed shots |
| 2. Introduce yourself after the hook | 10. Label with a system | 18. Deliver at a safe level | 20. Be easy to find, label sponsors |
| 3. Give a map | 11. Portrait cards for people | | |
| 4. Repeat one pattern | 12. Prove it on screen | | |
| 5. Ask, wait, then prove | 13. Build as you speak | | |
| 6. Give the viewer something to do | 14. Point when you say "this" | | |
| 7. Recap in one frame | 15. Two transitions only | | |
| 8. End wider than you started | 16. Alive but steady | | |

`Skills.md` explains each one in full. It also has the shot table, Remotion components, ffmpeg commands and the final check.

### What is in this folder

| File | Purpose |
|---|---|
| `README.md` | This guide, for people |
| `Skills.md` | The skills, for the assistant |
| `CLAUDE.md` | Sends Claude Code to `Skills.md` |
| `AGENTS.md` | Sends Codex to `Skills.md` |
| `GEMINI.md` | Sends Gemini CLI and Antigravity to `Skills.md` |

## Questions and problems

**Do I need to know how to code?**
Not for scripts, shot tables and reviews. For Remotion videos the assistant writes the code, but you need to be comfortable installing Node.js and running a command.

**Will it make the whole video by itself?**
It guides the assistant through the whole job. You still approve the script, supply or choose the voice and footage, and watch the result.

**The assistant is not using the skills.**
Name them in your request: *"Use the Tuaha video skills."* If that fails, check that the installed file is called `SKILL.md` and is inside a folder called `tuaha-video-skills`, then start a new session. You can always attach `Skills.md` directly.

**Bangla, Arabic or other letters appear as empty boxes.**
Ask the assistant to use a font that has those letters, such as Hind Siliguri for Bangla.

**The animation does not match the voice.**
Make the voice first, then ask the assistant to time each movement to the spoken word. If you change the voice, ask it to update the timings.

**`ffmpeg` or `npx` is "not recognized".**
Install ffmpeg or Node.js, then close the terminal and open a new one.

**Can I change the skills?**
Yes. Open `Skills.md` in any text editor and add your own colours, fonts, logo rules and favourite examples. Keep the block between the `---` lines at the top, because assistants use it to find the skills.

## Where the skills come from

They were worked out by studying how one science video is made: [Optical illusion explained in Bangla, Ep 199](https://www.youtube.com/watch?v=hVw8uDPWyYQ) by BigganPiC. This project is independent and is not connected with or endorsed by BigganPiC. It describes methods only and contains none of the video's footage, sound or artwork. Advice that did not come from the video is marked **Added** in `Skills.md`.
