<p>
  <a href="https://blacksmithfor.ai"><img src="assets/blacksmith-header.webp" width="100%" alt="Blacksmith for AI: software forged with AI agents. Built in public by Hendrik Reh, AI-augmented builder. An anvil, half glowing metal network, half blue circuit."></a>
</p>

[Blacksmith for AI](https://blacksmithfor.ai) is the workshop of Hendrik Reh, an AI-augmented builder with more than 25 years in enterprise software architecture. The work ranges from tools for AI agents and security software to neural backgammon engines, games and Mac apps, most of them written in Rust and Swift, some in C++ and Python.

**Built in public.** The source code of every project here, its history and the rules for the agents are open to read.

[Tools for AI agents](#user-content-agent-tools) · [Backgammon](#user-content-backgammon) · [Games](#user-content-games) · [Security](#user-content-security) · [Apps and creative code](#user-content-apps) · [Working with AI agents](#user-content-method)

<!-- The website shows the same projects in the same groups and order, with one line each. Change both together. -->
<!-- The breaks leave room for the sticky profile tabs above each linked heading. -->
<h2>
  <a name="agent-tools"></a><br><br>
  <img src="assets/banner-agents.webp" width="100%" align="top" alt="Tools for AI agents">
</h2>

Local tools to check what an agent installs and reads.

### <img src="https://raw.githubusercontent.com/HendrikReh/skillscanner/master/branding/skillscanner-app-icon.svg" width="28" height="28" align="absmiddle" alt=""> [Skillscanner](https://hendrikreh.github.io/skillscanner/)

See what an agent skill or plugin can do before you let it run. Skillscanner reads installed items or a Git repository without running their code, and it can quarantine an item or undo a change. New threats can still slip past its rules.<br>
[Download](https://github.com/HendrikReh/skillscanner/releases/latest) · [Source](https://github.com/HendrikReh/skillscanner) · [What it detects and misses](https://github.com/HendrikReh/skillscanner/blob/master/docs/detection.md)

### <img src="https://raw.githubusercontent.com/HendrikReh/BundleWalker/master/docs/assets/logo/bundlewalker-app-icon.svg" width="28" height="28" align="absmiddle" alt=""> [BundleWalker](https://hendrikreh.github.io/BundleWalker/)

A local wiki for your agents. You review every proposed change and can trace a claim back to its original source. Agents get read-only access through MCP.<br>
[Public beta](https://github.com/HendrikReh/BundleWalker/releases/latest) · [Source](https://github.com/HendrikReh/BundleWalker) · [Trusted agent access](https://github.com/HendrikReh/BundleWalker#trusted-agent-access)

### <img src="https://raw.githubusercontent.com/HendrikReh/llm-guard/main/site/llm-guard.svg" width="28" height="28" align="absmiddle" alt=""> [LLM-Guard](https://hendrikreh.github.io/llm-guard/)

Scans prompts and chat transcripts for injection attempts and shows the calculation behind each risk score. This is a proof of concept, and a low score does not prove a prompt is safe.<br>
[Try it in the browser](https://hendrikreh.github.io/llm-guard/#scanner) · [Download](https://github.com/HendrikReh/llm-guard/releases/latest) · [Source](https://github.com/HendrikReh/llm-guard)

<h2>
  <a name="backgammon"></a><br><br>
  <img src="assets/banner-backgammon.webp" width="100%" align="top" alt="Backgammon">
</h2>

Two neural engines, the app to study with them and a test bench for language models.

### <img src="https://raw.githubusercontent.com/HendrikReh/neondojo/main/assets/neondojo-logo.svg" width="28" height="28" align="absmiddle" alt=""> [NeonDojo](https://hendrikreh.github.io/neondojo/)

Play a match, return to the move you got wrong, compare two alternatives side by side and practice the position as a flashcard. A native Rust app in English and German for Macs with M2 or later.<br>
[Download](https://github.com/HendrikReh/neondojo/releases/latest) · [Last version for M1](https://github.com/HendrikReh/neondojo/releases/tag/v2.12.0) · [Source](https://github.com/HendrikReh/neondojo)

### <img src="https://raw.githubusercontent.com/HendrikReh/NeonJudge/main/assets/neonjudge-logo.svg" width="28" height="28" align="absmiddle" alt=""> [NeonJudge](https://hendrikreh.github.io/NeonJudge/)

Tests which language models explain backgammon best, local or in the cloud. Code checks catch illegal moves, and blinded expert reviews calibrate the model that acts as judge.<br>
[Source](https://github.com/HendrikReh/NeonJudge) · [Walkthrough](https://hendrikreh.github.io/NeonJudge/e2e-walkthrough/)

### <img src="https://raw.githubusercontent.com/HendrikReh/neongammon/main/docs/assets/neongammon-logo.svg" width="28" height="28" align="absmiddle" alt=""> [NeonGammon](https://hendrikreh.github.io/neongammon/)

A neural engine that ranks moves and evaluates doubling decisions. My fork of [Open Sage](https://github.com/markbgsage/bgsage) pairs its C++17 core with Python bindings for Apple Silicon.<br>
[Python wheels](https://github.com/HendrikReh/neongammon/releases/latest) · [Source](https://github.com/HendrikReh/neongammon) · [Python API](https://hendrikreh.github.io/neongammon/api/)

### <img src="https://raw.githubusercontent.com/HendrikReh/puretd/main/docs/assets/puretd-logo.svg" width="28" height="28" align="absmiddle" alt=""> [PureTD](https://hendrikreh.github.io/puretd/)

Learns checker play and doubling by playing against itself, without human game records. My fork of [Alexander Strehl’s PureTD](https://github.com/alexstrehl/puretd) adds a Rust analysis engine, native training tools and a local dashboard.<br>
[Download](https://github.com/HendrikReh/puretd/releases/latest) · [Source](https://github.com/HendrikReh/puretd) · [Models and results](https://github.com/HendrikReh/puretd#current-models-and-results)

<h2>
  <a name="games"></a><br><br>
  <img src="assets/banner-games.webp" width="100%" align="top" alt="Games">
</h2>

Seven games for Apple Silicon Macs, six written in Rust and one in Swift.

<p>
  <a href="https://hendrikreh.github.io/Apex/"><img src="https://raw.githubusercontent.com/HendrikReh/Apex/main/pages/assets/flight.webp" width="49%" alt="Apex: a wheel-shaped space station in front of a blue planet"></a>
  <a href="https://hendrikreh.github.io/Diastole/"><img src="https://raw.githubusercontent.com/HendrikReh/Diastole/main/pages/assets/lava.webp" width="49%" alt="Diastole: the winged seed fires at glowing plants above a field of lava"></a>
  <a href="https://hendrikreh.github.io/HackerZ/"><img src="https://raw.githubusercontent.com/HendrikReh/HackerZ/master/pages/assets/hero.webp" width="49%" alt="HackerZ: the glowing network of a clinic"></a>
  <a href="https://hendrikreh.github.io/Skarnfall/"><img src="https://raw.githubusercontent.com/HendrikReh/Skarnfall/main/pages/assets/hero.webp" width="49%" alt="Skarnfall: a giant bug approaches the lighthouse"></a>
  <a href="https://hendrikreh.github.io/Leonie/"><img src="https://raw.githubusercontent.com/HendrikReh/Leonie/master/pages/assets/portal.webp" width="49%" alt="Leonie &amp; Ina: a girl in a witch’s hat and her hedgehog toy in front of a glowing portal in an apple tree"></a>
  <a href="https://hendrikreh.github.io/Leonie/"><img src="https://raw.githubusercontent.com/HendrikReh/Leonie/master/pages/assets/baer.webp" width="49%" alt="Leonie &amp; Ina: a sleeping bear made of moss among giant flowers"></a>
</p>

### <img src="assets/apex-logo.png" width="28" height="28" align="absmiddle" alt=""> [Apex](https://hendrikreh.github.io/Apex/)

Start with a small ship and 600 credits and make a living among 240 star systems. Haul cargo, hunt bounties, guard convoys or smuggle. Every model comes from a Blender script, and every sound is synthesized.<br>
[Build it yourself](https://github.com/HendrikReh/Apex#install) · [Source](https://github.com/HendrikReh/Apex)

### <img src="assets/diastole-logo.svg" width="28" height="28" align="absmiddle" alt=""> [Diastole](https://hendrikreh.github.io/Diastole/)

A vertical shooter in which you fly a winged seed to the heart of the world. Hold your breath, and everything slows down except you.<br>
[Download](https://github.com/HendrikReh/Diastole/releases/latest) · [Source](https://github.com/HendrikReh/Diastole) · [Controls and help](https://hendrikreh.github.io/Diastole/help.html)

### <img src="assets/hackerz-logo.svg" width="28" height="28" align="absmiddle" alt=""> [HackerZ](https://hendrikreh.github.io/HackerZ/)

A cyberpunk hacking game. Put your own programs together, slip into a clinic’s network and get out before it learns your tricks. Still a prototype.<br>
[Build it yourself](https://github.com/HendrikReh/HackerZ#play) · [Source](https://github.com/HendrikReh/HackerZ)

### <img src="https://raw.githubusercontent.com/HendrikReh/Leonie/master/pages/assets/logo.svg" width="28" height="28" align="absmiddle" alt=""> [Leonie & Ina](https://hendrikreh.github.io/Leonie/)

A 3D discovery game for children, in German. Build with blocks, play hide and seek with Ina the hedgehog and fly through a tunnel of stars to a floating tree. Nobody can lose. The story continues in later versions.<br>
[Download](https://github.com/HendrikReh/Leonie/releases/latest) · [Source](https://github.com/HendrikReh/Leonie) · [Controls and help (German)](https://hendrikreh.github.io/Leonie/help.html)

### <img src="assets/skarnfall-logo.svg" width="28" height="28" align="absmiddle" alt=""> [Skarnfall](https://hendrikreh.github.io/Skarnfall/)

Tower defense around a lighthouse. Hold off giant crystal-backed bugs with nine towers and a strike from orbit, on three maps with 41 waves.<br>
[Build it yourself](https://hendrikreh.github.io/Skarnfall/#install) · [Source](https://github.com/HendrikReh/Skarnfall)

### <img src="assets/platzelf-logo.svg" width="28" height="28" align="absmiddle" alt=""> [PlatzElf](https://hendrikreh.github.io/platzelf/)

Offline football management, in German. Switch from 4-4-2 to 4-3-3 at half-time and compare the heatmaps.<br>
[Download](https://github.com/HendrikReh/platzelf/releases/latest) · [Source](https://github.com/HendrikReh/platzelf) · [How the model works](https://github.com/HendrikReh/platzelf/blob/main/docs/calibration.md)

### <img src="assets/rubiccube-logo.png" width="28" height="28" align="absmiddle" alt=""> [RubicCube](https://hendrikreh.github.io/RubicCube/)

A 3D Rubik’s Cube to race against or learn on. It solves itself in about 19 turns, or layer by layer with every step explained. My Cube teaches you to solve the real cube in your hands, one turn at a time. The first one has been solved.<br>
[Download](https://github.com/HendrikReh/RubicCube/releases/latest) · [Source](https://github.com/HendrikReh/RubicCube) · [Guide](https://hendrikreh.github.io/RubicCube/guide.html)

<h2>
  <a name="security"></a><br><br>
  <img src="assets/banner-security.webp" width="100%" align="top" alt="Security">
</h2>

Network traffic and binaries, with evidence that someone else can verify.

### <img src="https://raw.githubusercontent.com/HendrikReh/fireshark/master/docs/assets/fireshark-logo.svg" width="28" height="28" align="absmiddle" alt=""> [Fireshark](https://hendrikreh.github.io/fireshark/)

A packet analyzer that traces a connection to the process observed behind it. The SwiftUI viewer, the command line and the local MCP server share one Rust decoder.<br>
[Download for macOS 26](https://github.com/HendrikReh/fireshark/releases/latest) · [For macOS 14 and 15](https://github.com/HendrikReh/fireshark/releases/tag/v1.0.0-rc.1) · [Source](https://github.com/HendrikReh/fireshark)

### <img src="https://raw.githubusercontent.com/HendrikReh/hopper_reverse_toolkit/master/docs/assets/hopper-logo.svg#svgView(viewBox(60,59,380,380))" width="28" height="28" align="absmiddle" alt=""> [Hopper Reverse Toolkit](https://hendrikreh.github.io/hopper_reverse_toolkit/)

Hopper scripts and a Mac app for questions about Apple Silicon binaries. Select a call or branch to see each possible result with the instructions behind it, or start from a crash report.<br>
[Download](https://github.com/HendrikReh/hopper_reverse_toolkit/releases/latest) · [Source](https://github.com/HendrikReh/hopper_reverse_toolkit) · [Use it from Codex or Claude Code](https://hendrikreh.github.io/hopper_reverse_toolkit/hopper_mcp.html)

### <img src="https://raw.githubusercontent.com/HendrikReh/torwaechter/master/branding/torwaechter-logo.svg" width="28" height="28" align="absmiddle" alt=""> [Torwächter](https://hendrikreh.github.io/torwaechter/)

A local, consent-based privacy inspector for the HTTP and HTTPS traffic of macOS apps and CLI tools you control (macOS 15+). Built with Rust and a native SwiftUI Pro workspace featuring persisted App Profiles, a 5-step guided setup wizard, ANSI and JSON syntax-highlighted logs, directional flow charts, direct-socket bypass alerts, encrypted SQLCipher sessions, offline fingerprinting & high-entropy `opaque-payload` heuristics, tracker sensitive-context callouts, opt-in CNAME cloaking checks, and session comparison. It never changes the system proxy or installs a trusted root certificate.<br>
[Download](https://github.com/HendrikReh/torwaechter/releases/latest) · [Source](https://github.com/HendrikReh/torwaechter) · [User guide](https://hendrikreh.github.io/torwaechter/guide.html) · [Deep dive with Hopper](https://github.com/HendrikReh/torwaechter/blob/master/docs/claude-code-audit-deep-dive.md) · [Walkthrough](https://hendrikreh.github.io/torwaechter/#demo)

<h2>
  <a name="apps"></a><br><br>
  <img src="assets/banner-apps.webp" width="100%" align="top" alt="Apps and creative code">
</h2>

A photo editor, dancing figures on Apple TV and a 64 KiB demo.

### <img src="https://raw.githubusercontent.com/HendrikReh/Folio/main/Branding/AppIcon.svg#svgView(viewBox(100,100,824,824))" width="28" height="28" align="absmiddle" alt=""> [Folio](https://hendrikreh.github.io/Folio/)

A RAW photo manager and editor for large libraries. Develop in color or black and white, and use masks to adjust just the sky or the shadows. Folio never moves or deletes your originals.<br>
[Download](https://github.com/HendrikReh/Folio/releases/latest) · [Source](https://github.com/HendrikReh/Folio) · [Manual](https://github.com/HendrikReh/Folio/blob/main/docs/Manual.md)

### <img src="assets/lauschbande-logo.svg" width="28" height="28" align="absmiddle" alt=""> [Lauschbande](https://hendrikreh.github.io/lauschbande/)

An Apple TV app for the German children’s station MausRadio. A unicorn, a fairy and a witch dance to the live audio. Unofficial and not affiliated with the broadcaster WDR.<br>
[Source](https://github.com/HendrikReh/lauschbande) · [Build your own copy (German)](https://github.com/HendrikReh/lauschbande#zu-testflight-hochladen)

### <img src="https://raw.githubusercontent.com/HendrikReh/neondojo/main/assets/neondojo-logo.svg" width="28" height="28" align="absmiddle" alt=""> [NeonDojo Intro](https://github.com/HendrikReh/neondojo-intro)

A demoscene intro in a single ARM64 assembly file. It draws six scenes and plays its own soundtrack for 40 seconds, in under 64 KiB.<br>
[Watch it](https://github.com/HendrikReh/neondojo-intro/releases/download/v1.0.0/NeonDojo-Retina.mp4) · [Download](https://github.com/HendrikReh/neondojo-intro/releases/latest) · [Source](https://github.com/HendrikReh/neondojo-intro)

<h2>
  <a name="method"></a><br><br>
  Working with AI agents
</h2>

Coding agents write most of the code, and I don’t read every line. I decide what gets built, set the rules, try every app and game myself and decide when it ships. Where I can’t judge a result on my own, tests or comparisons with a known reference have to confirm it.

Most of the repositories contain the rules in a public `AGENTS.md` file. Two examples:

> Hendrik decided these. Ask him before you depart from one.

Above the list of settled decisions in [HackerZ](https://github.com/HendrikReh/HackerZ/blob/master/AGENTS.md).

> Done means you have seen a picture of every screen or region you touched.

In [Diastole](https://github.com/HendrikReh/Diastole/blob/main/AGENTS.md), where an autopilot plays while the game takes pictures.

What went wrong in Skillscanner, NeonDojo and Diastole is on [blacksmithfor.ai](https://blacksmithfor.ai/#work), along with more rules and a contact form.
