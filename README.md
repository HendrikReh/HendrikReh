![A 3–1 roll on a backgammon board, a camera lens framing a torii at sunset, and a MacBook showing code and a security shield.](assets/profile-banner.webp)

<h1 align="center">Hendrik Reh</h1>

<p align="center">
  I build local-first AI, security tools and native apps for Apple Silicon.<br><strong>#Rust</strong> <strong>#Swift</strong> <strong>#C++</strong> <strong>#Python</strong> <strong>#oMLX</strong>
</p>

<p align="center">
  <a href="#user-content-backgammon-ai">Backgammon</a> ·
  <a href="#user-content-verifiable-ai">Verifiable AI</a> ·
  <a href="#user-content-security-and-reverse-engineering">Security</a> ·
  <a href="#user-content-apps-and-creative-code">Apps &amp; creative code</a> ·
  <a href="#user-content-games">Games</a>
</p>

<!-- Leave room for the sticky profile tabs above each linked heading. -->
<h2>
  <a name="backgammon-ai"></a><br><br>
  <img src="assets/backgammon.svg" width="100%" align="top" alt="Backgammon AI">
</h2>

<p>Neural engines, self-play training and a study app.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/neondojo/"><img src="https://raw.githubusercontent.com/HendrikReh/neondojo/main/assets/neondojo-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonDojo</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A backgammon study app for Apple Silicon M2+ Macs. Play a match against NeonGammon or PureTD, revisit a tough checker play or cube decision, then practice it as a flashcard. Try two moves side by side and give your opponent the same roll on both boards.<br>
        <a href="https://github.com/HendrikReh/neondojo/releases/tag/v3.1.2">Download v3.1.2 (M2+)</a> · <a href="https://github.com/HendrikReh/neondojo/releases/tag/v2.12.0">v2.12.0 (M1)</a> · <a href="https://github.com/HendrikReh/neondojo">Source</a> · <a href="https://github.com/HendrikReh/neondojo#analyze-your-first-match">Try the opening 3–1</a> · <a href="https://github.com/HendrikReh/neondojo/blob/main/knowledge/index.md">Engine decisions and match ratings</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/neongammon/"><img src="https://raw.githubusercontent.com/HendrikReh/neongammon/main/docs/assets/neongammon-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonGammon</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A neural backgammon engine that ranks moves and evaluates doubling decisions. Check a position from the command line, or use Python to run rollouts and simulate complete matches. This fork of <a href="https://github.com/markbgsage/bgsage">Open Sage</a> pairs a C++17 engine with Python bindings for Apple Silicon M2+.<br>
        <a href="https://github.com/HendrikReh/neongammon/releases/tag/v6.0.0">Python wheels v6.0.0 (M2+)</a> · <a href="https://github.com/HendrikReh/neongammon">Source</a> · <a href="https://hendrikreh.github.io/neongammon/api/">Python API</a> · <a href="https://github.com/HendrikReh/neondojo/blob/main/knowledge/neongammon/index.md">Model selection and move ranking</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/puretd/"><img src="https://raw.githubusercontent.com/HendrikReh/puretd/main/docs/assets/puretd-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>PureTD</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A backgammon AI that learns by playing against itself, without human game records. Its networks learn when to double, take or pass from the outcomes of money games. This fork of <a href="https://github.com/alexstrehl/puretd">Alexander Strehl’s PureTD</a> adds a Rust analysis engine, native C and MLX training tools, and a local dashboard for Apple Silicon Macs.<br>
        <a href="https://github.com/HendrikReh/puretd/releases/tag/v0.1.8">Download v0.1.8</a> · <a href="https://github.com/HendrikReh/puretd">Source</a> · <a href="https://hendrikreh.github.io/puretd/getting-started/">First training run</a> · <a href="https://github.com/HendrikReh/puretd#current-models-and-results">Models and results</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>
  <a name="verifiable-ai"></a><br><br>
  <img src="assets/verifiable-ai.svg" width="100%" align="top" alt="Verifiable AI">
</h2>

<p>Knowledge with traceable sources, and LLM answers tested against the facts.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/BundleWalker/"><img src="https://raw.githubusercontent.com/HendrikReh/BundleWalker/master/docs/assets/logo/bundlewalker-app-icon.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>BundleWalker</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A local wiki for your agents. Turn notes into linked Markdown pages in <a href="https://github.com/open-knowledge-format/open-knowledge-format">Open Knowledge Format</a>, review each proposed change and check claims against the original text. Connect agents through the local MCP server, and require fresh, human-verified evidence before it returns a page.<br>
        <a href="https://github.com/HendrikReh/BundleWalker/releases/tag/v0.11.0">Public beta v0.11.0</a> · <a href="https://github.com/HendrikReh/BundleWalker">Source</a> · <a href="https://github.com/HendrikReh/BundleWalker/blob/master/docs/user-guide.md#explore-an-okf-bundle">Explore a bundle</a> · <a href="https://github.com/HendrikReh/BundleWalker#trusted-agent-access">Trusted agent access</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/NeonJudge/"><img src="https://raw.githubusercontent.com/HendrikReh/NeonJudge/main/assets/neonjudge-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonJudge</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A local-first evaluation and expert-review studio for testing which LLMs best analyze and explain backgammon checker plays. Import real matches or responses from <a href="https://hendrikreh.github.io/neondojo/">NeonDojo</a>, and compare local Apple Silicon (oMLX) and cloud models across prompts and board representations. Code checks catch errors such as illegal moves and wrong pip math, and blinded expert reviews calibrate an LLM judge.<br>
        <a href="https://github.com/HendrikReh/NeonJudge/releases/tag/v0.4.1">Release v0.4.1</a> · <a href="https://github.com/HendrikReh/NeonJudge">Source</a> · <a href="https://hendrikreh.github.io/NeonJudge/e2e-walkthrough/">End-to-end walkthrough</a> · <a href="https://hendrikreh.github.io/NeonJudge/ml-engineer-guide/">ML engineer guide</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>
  <a name="security-and-reverse-engineering"></a><br><br>
  <img src="assets/security-and-reverse-engineering.svg" width="100%" align="top" alt="Security &amp; reverse engineering">
</h2>

<p>Packet forensics, binary analysis and local scanners for prompt injection and AI agent skills.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/fireshark/"><img src="https://raw.githubusercontent.com/HendrikReh/fireshark/master/docs/assets/fireshark-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Fireshark</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A packet analyzer for Apple Silicon Macs. Inspect pcap and pcapng captures, trace a connection to an observed process and share evidence another analyst can verify. The SwiftUI viewer, Rust CLI and local MCP server use the same packet decoder.<br>
        <a href="https://github.com/HendrikReh/fireshark/releases/tag/v1.0.2">Download v1.0.2 (macOS 26+)</a> · <a href="https://github.com/HendrikReh/fireshark/releases/tag/v1.0.0-rc.1">v1.0.0-rc.1 (macOS 14–15)</a> · <a href="https://github.com/HendrikReh/fireshark">Source</a> · <a href="https://github.com/HendrikReh/fireshark#mcp-server">MCP setup</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/"><img src="https://raw.githubusercontent.com/HendrikReh/hopper_reverse_toolkit/master/docs/assets/hopper-logo.svg#svgView(viewBox(60,59,380,380))" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Hopper Reverse Toolkit</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Hopper scripts and a native Mac app for answering questions about Apple Silicon binaries. Select a call, branch or memory access in Hopper, then follow the instructions behind each possible result. <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/hopper_investigations.html">Hopper Investigations</a> keeps reports, evidence and notes together, compares arm64 and arm64e code and verifies findings against the original binary.<br>
        <a href="https://github.com/HendrikReh/hopper_reverse_toolkit/releases/tag/v2.4.0">Download v2.4.0</a> · <a href="https://github.com/HendrikReh/hopper_reverse_toolkit">Source</a> · <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/hopper_mcp.html">Ask About This in Codex or Claude Code</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/llm-guard/"><img src="https://raw.githubusercontent.com/HendrikReh/llm-guard/main/site/llm-guard.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>LLM-Guard</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A local prompt injection scanner for the terminal, desktop and browser. Scan a prompt or chat transcript to see the matching rules, the text that triggered them and the calculation behind each risk score. Use JSON reports and exit codes to route flagged inputs for review. This is a proof of concept, and a low score does not prove a prompt is safe.<br>
        <a href="https://hendrikreh.github.io/llm-guard/#scanner">Try the scanner</a> · <a href="https://github.com/HendrikReh/llm-guard/releases/tag/v0.10.0">Download v0.10.0</a> · <a href="https://github.com/HendrikReh/llm-guard">Source</a> · <a href="https://hendrikreh.github.io/llm-guard/#install">Install with Homebrew</a> · <a href="https://github.com/HendrikReh/llm-guard/blob/main/docs/RULE_AUTHORING.md">Write your own rules</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/skillscanner/"><img src="https://raw.githubusercontent.com/HendrikReh/skillscanner/master/branding/skillscanner-app-icon.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Skillscanner</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A local scanner for AI agent skills and plugins. Check an installed skill or a Git repository without running its code. To see what it actually does, try it in a disposable Linux VM on your Apple Silicon Mac. Review editor permissions and MCP servers, quarantine an item or undo a change. The Rust CLI and notarized Mac app share the same engine. New threats can still slip past its rules.<br>
        <a href="https://github.com/HendrikReh/skillscanner/releases/tag/v0.3.0">Download v0.3.0 (Apple Silicon)</a> · <a href="https://github.com/HendrikReh/skillscanner/blob/v0.3.0/docs/releases.md#download-and-verify">Verify the download</a> · <a href="https://hendrikreh.github.io/skillscanner/#start">Scan your Mac</a> · <a href="https://hendrikreh.github.io/skillscanner/guide.html">User guide</a> · <a href="https://github.com/HendrikReh/skillscanner">Source</a> · <a href="https://github.com/HendrikReh/skillscanner/blob/master/docs/agent-behaviour.md">What agents run by themselves</a> · <a href="https://github.com/HendrikReh/skillscanner/blob/master/docs/detection.md">What it detects and misses</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>
  <a name="apps-and-creative-code"></a><br><br>
  <img src="assets/apps-and-creative-code.svg" width="100%" align="top" alt="Apps &amp; creative code">
</h2>

<p>RAW photo editing, Apple TV and a 64 KiB demo.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/Folio/"><img src="https://raw.githubusercontent.com/HendrikReh/Folio/main/Branding/AppIcon.svg#svgView(viewBox(100,100,824,824))" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Folio</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A native RAW photo manager and editor for Apple Silicon Macs. Find a frame in a large library, develop it in color or black and white, and use masks to adjust just the sky, highlights, midtones or shadows. Send a photo to DxO PureRAW or Affinity, and Folio stacks the result with the original. Your originals stay in their folders, and smart previews let you keep working when a drive is disconnected.<br>
        <a href="https://github.com/HendrikReh/Folio/releases/tag/v0.12.0">Download Mac app v0.12.0</a> · <a href="https://github.com/HendrikReh/Folio">Source</a> · <a href="https://github.com/HendrikReh/Folio/blob/main/docs/Manual.md#8-developing">Develop a photo</a> · <a href="https://github.com/HendrikReh/Folio#status">What’s new</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/lauschbande/"><img src="assets/lauschbande-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Lauschbande</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        An Apple TV app for the livestream of the German children’s station MausRadio. A unicorn, a fairy and a witch dance to the live audio in eight scenes that follow the seasons and holidays. See what is on next, or press pause and everyone falls asleep. An unofficial project, not affiliated with the broadcaster WDR.<br>
        <a href="https://github.com/HendrikReh/lauschbande/releases/tag/v1.0.2">Release v1.0.2 (German)</a> · <a href="https://github.com/HendrikReh/lauschbande">Source</a> · <a href="https://github.com/HendrikReh/lauschbande/blob/main/docs/screenshots/start.png">Screenshot</a> · <a href="https://github.com/HendrikReh/lauschbande#zu-testflight-hochladen">Build your own copy for TestFlight (German)</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://github.com/HendrikReh/neondojo-intro"><img src="https://raw.githubusercontent.com/HendrikReh/neondojo/main/assets/neondojo-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonDojo Intro</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A demoscene intro for Apple Silicon Macs with six scenes in 40 seconds and under 64 KiB. A single ARM64 assembly file draws every frame and synthesizes the stereo soundtrack. Playback needs no external images, fonts or audio files.<br>
        <a href="https://github.com/HendrikReh/neondojo-intro/releases/tag/v1.0.0">Download v1.0.0</a> · <a href="https://github.com/HendrikReh/neondojo-intro/releases/download/v1.0.0/NeonDojo-Retina.mp4">Watch the MP4</a> · <a href="https://github.com/HendrikReh/neondojo-intro">Source</a> · <a href="https://github.com/HendrikReh/neondojo-intro#screenshots">Screenshots</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>
  <a name="games"></a><br><br>
  <img src="assets/games.svg" width="100%" align="top" alt="Games">
</h2>

<p>A football club, a Rubik’s Cube, a break-in, a lighthouse under siege, a small ship in deep space and a seed on its way to the heart of the world.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/platzelf/"><img src="assets/platzelf-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>PlatzElf</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        An offline football management game for Apple Silicon Macs, written in Rust with Bevy. Take charge of a small German amateur club or pick a top-flight side and chase a Champions League place. Switch from 4-4-2 to 4-3-3 at half-time and compare the heatmaps. Did your wingers get further forward? Did you create better chances? Use the match report to plan training and decide who needs a rest. The stadium comes from Blender, and the game is in German.<br>
        <a href="https://github.com/HendrikReh/platzelf/releases/latest">Mac release</a> · <a href="https://hendrikreh.github.io/platzelf/">Watch the match replay</a> · <a href="https://hendrikreh.github.io/platzelf/help.html">Illustrated guide</a> · <a href="https://github.com/HendrikReh/platzelf#build-and-verification">Build it yourself</a> · <a href="https://github.com/HendrikReh/platzelf">Source</a> · <a href="https://github.com/HendrikReh/HendrikReh/blob/main/assets/platzelf-heatmap.png">See the half-time switch</a> · <a href="https://github.com/HendrikReh/platzelf/blob/main/docs/calibration.md">How the model works</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/RubicCube/"><img src="assets/rubiccube-logo.png" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>RubicCube</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A 3D Rubik’s Cube for Apple Silicon Macs, written in Rust with Bevy. Mix it at random or start from one of 12 patterns, then race the clock. Or let the computer solve it, in about 19 turns or layer by layer with every step explained. A ten-chapter tutorial teaches you to do it yourself, and a coach notices wrong turns. The models come from a Blender script, and every sound is synthesized.<br>
        <a href="https://hendrikreh.github.io/RubicCube/#install">Build it yourself</a> · <a href="https://github.com/HendrikReh/RubicCube">Source</a> · <a href="https://hendrikreh.github.io/RubicCube/guide.html">Guide with pictures</a> · <a href="https://hendrikreh.github.io/RubicCube/assets/window.webp">Screenshot</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/HackerZ/"><img src="https://raw.githubusercontent.com/HendrikReh/HackerZ/master/pages/assets/logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>HackerZ</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A cyberpunk hacking game for the Mac, written in Swift with RealityKit. Put your own programs together, slip into a clinic’s network and copy one record before the trace reaches 100. The clinic learns your tricks, and it talks to you. Die in there, and the next copy of you wakes up a day later, one memory short. Three smaller jobs pay for better hardware, and a missing crate leads into a network nobody has a map of. It is still a prototype, with a tutorial and three difficulty levels. The models come from Blender, and every sound effect is synthesized.<br>
        <a href="https://hendrikreh.github.io/HackerZ/#install">Build it yourself</a> · <a href="https://github.com/HendrikReh/HackerZ">Source</a> · <a href="https://hendrikreh.github.io/HackerZ/guide.html">Player’s guide</a> · <a href="https://hendrikreh.github.io/HackerZ/assets/vault-run.webp">Screenshot</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/Skarnfall/"><img src="https://raw.githubusercontent.com/HendrikReh/Skarnfall/main/pages/assets/logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Skarnfall</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A 3D tower defense game for Apple Silicon Macs, written in Rust with Bevy. Giant crystal-backed bugs march on your lighthouse, and you hold them off with nine towers, a strike from orbit and whatever budget was left over. Three maps with 41 waves, then endless ones. Every model comes from a Blender script, and every sound is synthesized.<br>
        <a href="https://hendrikreh.github.io/Skarnfall/#install">Build it yourself</a> · <a href="https://github.com/HendrikReh/Skarnfall">Source</a> · <a href="https://hendrikreh.github.io/Skarnfall/guide.html">Player’s guide</a> · <a href="https://github.com/HendrikReh/Skarnfall/blob/main/docs/screenshots/undercroft.png">Screenshot</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/Apex/"><img src="assets/apex-logo.png" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Apex</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A space trading and combat game for Apple Silicon Macs, written in Rust with Bevy. Start with a small ship and 600 credits and make a living among 240 star systems. Haul cargo, hunt bounties, guard convoys, or smuggle and hope that no patrol comes aboard. Rob a hauler, and there is a price on your own head. Wrecks drift where nobody keeps order, some with cargo left, and the shape of a crate tells you what is inside. Some of the ships out there answer no hail. Ten flying lessons teach you to steer, shoot and dock. The graphics chip works out nine kinds of planets, their moons and their rings while you fly. Every model comes from a Blender script, and every sound is synthesized.<br>
        <a href="https://hendrikreh.github.io/Apex/#install">Build it yourself</a> · <a href="https://github.com/HendrikReh/Apex">Source</a> · <a href="https://hendrikreh.github.io/Apex/help.html">Controls and help</a> · <a href="https://github.com/HendrikReh/Apex/blob/main/CHANGELOG.md">What’s new</a> · <a href="https://hendrikreh.github.io/Apex/#worlds">Planets and moons</a> · <a href="https://hendrikreh.github.io/Apex/assets/boarding.webp">Screenshot</a> · <a href="https://github.com/HendrikReh/Apex/issues">Report a bug</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/Diastole/"><img src="assets/diastole-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Diastole</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        A vertical shooter for Apple Silicon Macs, written in Rust with Bevy. You are a winged seed, and something is choking the heart of the world. Six regions lie in between, from the jungle over a desert full of dinosaur bones to a field of lava, with a guardian and a boss in each. Hold your breath, and everything slows down except you. Nectar buys rockets, a laser, drones, bombs and a shield that grows back, and you can see each of them on the ship. The ten best flights go into the high scores. Play it with a keyboard, a mouse or a PS5 controller, as fast as you dare, because speed multiplies your points. A calm voice tells you what is coming. Every model comes from a Blender script, and every sound is synthesized.<br>
        <a href="https://github.com/HendrikReh/Diastole/releases/latest">Mac release</a> · <a href="https://hendrikreh.github.io/Diastole/#install">Build it yourself</a> · <a href="https://github.com/HendrikReh/Diastole">Source</a> · <a href="https://hendrikreh.github.io/Diastole/help.html">Controls and help</a> · <a href="https://github.com/HendrikReh/Diastole/blob/main/CHANGELOG.md">What’s new</a> · <a href="https://hendrikreh.github.io/Diastole/#regions">The six regions</a> · <a href="https://hendrikreh.github.io/Diastole/#sound">Hear the announcer</a> · <a href="https://hendrikreh.github.io/Diastole/assets/desert.webp">Screenshot</a> · <a href="https://github.com/HendrikReh/Diastole/issues">Report a bug</a>
      </td>
    </tr>
  </tbody>
</table>

<p align="center"><a href="#top">↑ Back to top</a></p>
