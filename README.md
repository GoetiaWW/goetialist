<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetialist/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetialist/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetialist/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="Goetia List by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>Every Goetia command in one place.</strong><br>
  Find a skill by task and open its GitHub page.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install Goetia List"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## Directory

| Command | When to use it |
| --- | --- |
| [`/goetialist`](https://github.com/GoetiaWW/goetialist) | Find installed Goetia skills and their public pages. |
| [`/goetiamode`](https://github.com/GoetiaWW/goetiamode) | Plan, build and verify a change. Use `/goetiamode skills` to check installed files. |
| [`/goetiasec`](https://github.com/GoetiaWW/goetiasec) | Review 40 security controls and the evidence behind a release. |
| [`/goetiaspeed`](https://github.com/GoetiaWW/goetiaspeed) | Measure slow interactions on first and repeat visits. |
| [`/goetia-preflight`](https://github.com/GoetiaWW/goetia-preflight) | Run 18 website checks before launch or handoff. |
| [`/goetiaui`](https://github.com/GoetiaWW/goetiaui) | Compare five visual directions before choosing a design. |
| [`/goetia-ux`](https://github.com/GoetiaWW/goetia-ux) | Test real tasks in a storefront or admin screen, including RTL layouts. |
| [`/goetiapixel`](https://github.com/GoetiaWW/goetiapixel) | Refine product cards, prices and loading performance. |
| [`/goetiapill`](https://github.com/GoetiaWW/goetiapill) | Preview ten named interface animations and choose one. |
| [`/goetiacut`](https://github.com/GoetiaWW/goetiacut) | Edit talking-head footage while keeping complete phrases and natural pacing. |

Use the `$` prefix in Codex or `/` in Claude Code. Goetia List reads the current catalog each time, so new local skills can appear before they have a public page. It lists the other skills without launching or installing them.

## A quick way to start

1. Ask `/goetialist` for the commands available to you.
2. Use `/goetiamode skills` to check the installed files, or `/goetiamode quick .` to review recent changes in the current project.
3. Choose the relevant skill for the full task. For a release, review security with `/goetiasec` and the website experience with `/goetia-preflight`.

## Install

Clone this skill once for your assistant. Open a fresh session and try the prompt.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetialist.git "$HOME/.agents/skills/goetialist"
```

```text
$goetialist
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetialist.git "$HOME/.claude/skills/goetialist"
```

```text
/goetialist
```

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <strong>Goetia&nbsp;List</strong> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-preflight">Goetia&nbsp;Preflight</a><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
