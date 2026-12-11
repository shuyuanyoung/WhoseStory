<p align="center">
  <img src="docs/img/f20_three_suspects.jpg" alt="Sun Wukong, Zhu Bajie and Sha Wujing in the Wuzhuang courtyard" width="100%">
</p>

<h1 align="center">Whose Story Is It?</h1>
<p align="center"><b>A VR detective game where the suspects talk back, and one of them is lying.</b><br>
<i>谁的故事？ 一款能和嫌疑人开口对质的 VR 探案游戏</i></p>

<p align="center">
  <a href="https://shuyuanyoung.github.io/WhoseStory/">Website</a> ·
  <a href="https://shuyuanyoung.github.io/WhoseStory/#trailer">Trailer</a> ·
  <a href="../../releases/latest">Full video</a> ·
  <a href="#中文介绍">中文介绍</a>
</p>

---

## The pitch

Master Zhenyuan's sacred ginseng tree has been robbed and torn out by the roots. Three travellers spent the night in his courtyard: **Sun Wukong, Zhu Bajie and Sha Wujing**.

You stand in front of them in VR and **ask them anything, out loud, in English or Chinese**. Each suspect is a live AI character bound by one hidden truth rule: one never lies, one lies only about food, one lies only about himself. Search the garden, hold the evidence up to their faces, catch the contradictions, and name who did it and how you know.

No dialogue trees. No scripted answers. Every interrogation is different, and every lie still follows the rules.

## Why it's different

| | |
|---|---|
| **Free spoken interrogation** | Hold the trigger and talk. Speech-to-text, a streamed language model and per-character voices answer in about **2 seconds**. |
| **Lies you can solve** | A knights-and-knaves logic puzzle in conversation form. Each reply is checked against the suspect's truth rule **in code** before it is spoken, so the mystery stays fair. |
| **Evidence that changes the conversation** | Four clues are hidden in the garden. Hold one up and the suspects react, remember, or crack. The final six-step accusation needs both the culprit and the proof. |
| **Characters with tells** | Wukong's tail shoots up when he lies, Bajie's ears flap, Sha freezes on his staff. Lip-synced voices inspired by classic Chinese TV adaptations. |
| **Bilingual from the ground up** | Switch English ↔ 中文 mid-scene: prompts, voices, subtitles and narration all follow. |
| **A world painted by hand (and AI)** | A Jiangnan garden in a painterly style, plus a 116-second shadow-puppet (*piying*) intro film. |

## Watch

<p align="center">
  <a href="https://shuyuanyoung.github.io/WhoseStory/#trailer"><img src="docs/img/teaser_poster.jpg" alt="Watch the trailer" width="80%"></a><br>
  <i>45-second teaser on the website · full 5-minute video in <a href="../../releases/latest">Releases</a></i>
</p>

## The story begins in shadow

A 112-second **shadow-puppet (*piying*) film** opens the game: paper-cut figures on a lamp-lit screen, a *guqin* and *xiao* score, English and Chinese subtitles.

<p align="center">
  <a href="https://shuyuanyoung.github.io/WhoseStory/#piying"><img src="docs/img/piying_poster.jpg" alt="Watch the shadow-puppet intro" width="80%"></a><br>
  <i>Watch it on the website · 1080p file in <a href="../../releases/latest">Releases</a></i>
</p>
<p><img src="docs/img/f33_piying_characters.jpg" width="49%"> <img src="docs/img/f36_intro_sub.jpg" width="49%"></p>

## Screenshots

<p>
  <img src="docs/img/f19_courtyard_overview.jpg" width="49%"> <img src="docs/img/f28_vr_point_lantern.jpg" width="49%">
  <img src="docs/img/f27_tunic_examine.jpg" width="49%"> <img src="docs/img/f30_accuse_evidence.jpg" width="49%">
  <img src="docs/img/f35_piying_s3.jpg" width="49%"> <img src="docs/img/f31_ending_correct.jpg" width="49%">
</p>

## Under the hood

- **Runtime:** Unity 6 + OpenXR on Meta Quest 3 (PC VR via Link), with a desktop mode for keyboard and mouse.
- **Voice loop:** speech-to-text → streamed LLM reply (rule flag first) → code-side rule and leak check → sentence-by-sentence TTS with lip sync. First-sentence latency cut by 41% (1.26 s → 0.74 s); typical warm turns 1.7–2.4 s to first spoken word.
- **Model choice:** 10 LLMs compared over 215 adversarial calls in Chinese; seven providers supported at runtime, switchable live.
- **Content pipeline:** text → image (Seedream) → 3D (Hunyuan3D, Seed3D) → headless Blender rigging, visemes and decimation → one-click Unity scene build.
- **Quality:** automated bilingual playthroughs, simulated VR controller tests, line-of-sight checks for every clue and ray-cast boundary audits.

<p align="center"><img src="docs/img/d01_architecture_v2.png" width="90%"></p>

## Where it can go

The engine is a reusable format: **any story, any cast, a fixed set of truth rules, a few physical clues.** We see it fitting

- **Cultural IP and museums:** step into a classic story and question its characters in their own voices.
- **Language learning:** a reason to speak, listen and reason in a second language, with bilingual support built in.
- **Location-based VR and party play:** short, replayable cases that are never the same twice.

## Status

Playable prototype on Meta Quest 3 and Windows, built in one semester for CSCI 5619 (Virtual Reality and 3D Interaction) at the University of Minnesota, December 2026. A public demo build is coming; the game uses your own AI API key.

## Team

**Shuyuan Yang** · **Joy Li**

Interested in the project, a collaboration or a licence? Open an issue or contact [@shuyuanyoung](https://github.com/shuyuanyoung).

---

## 中文介绍

镇元大仙的人参果树被偷，还被连根拔起。那一夜借宿在五庄观里的，是孙悟空、猪八戒和沙僧。

戴上 VR 头显，你就站在他们面前，**用中文或英文开口随便问**。每个嫌疑人都是一个实时 AI 角色，各自守着一条隐藏的真话规则：一个从不说谎，一个只在吃的事上说谎，一个只在关于自己的事上说谎。在园子里搜出物证，举到他们面前，抓住矛盾，最后指认凶手并拿出证据。

- **开口审问**：按住扳机说话，约 2 秒回答，每个角色有自己的声音和口型。
- **谎言可以推理**：每句回答在说出口之前，都会先用代码按角色规则检查一遍，保证案子公平可解。
- **物证改变对话**：四件物证藏在园中，举起物证，嫌疑人会有反应、想起细节或露馅。
- **中英双语**：游戏中随时切换，语音、字幕、旁白一起切换。
- **皮影开场**：112 秒皮影戏动画交代前情，配古琴和箫，中英双语字幕，可以在网站上直接观看。
- **江南园林**：手绘风格的场景。

这是明尼苏达大学 CSCI 5619 的课程项目，目前是可以玩的原型。欢迎合作和授权洽谈。

---

<sub>© 2026 Shuyuan Yang and Joy Li. All rights reserved. Source code and assets are not licensed for reuse. <i>Journey to the West</i> characters are from the public-domain classic novel.</sub>
