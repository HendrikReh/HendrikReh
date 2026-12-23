![A 3–1 roll on a backgammon board, a camera lens framing a torii at sunset, and a MacBook showing code and a security shield.](assets/profile-banner.webp)

<h1 align="center">Hendrik Reh</h1>

<p align="center">
  I build local-first AI, security tools and native apps for Apple Silicon.<br><strong>#Rust</strong>, <strong>#Swift</strong>, <strong>#C++</strong>, <strong>#Python</strong>.
</p>

<p align="center">
  <a href="#user-content-backgammon-ai">Backgammon</a> ·
  <a href="#user-content-verifiable-ai">Verifiable AI</a> ·
  <a href="#user-content-security-and-reverse-engineering">Security</a> ·
  <a href="#user-content-apps-and-creative-code">Apps &amp; creative code</a>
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
        Play against NeonGammon or PureTD on your Apple Silicon M2+ Mac. Compare two moves by giving your opponent the same roll on both boards. Save tricky decisions as flashcards or ask for an AI practice plan.<br>
        <a href="https://github.com/HendrikReh/neondojo/releases/tag/v3.0.0">Download v3.0.0 (M2+)</a> · <a href="https://github.com/HendrikReh/neondojo/releases/tag/v2.12.0">v2.12.0 (M1)</a> · <a href="https://github.com/HendrikReh/neondojo">Source</a> · <a href="https://github.com/HendrikReh/neondojo#analyze-your-first-match">Try the opening 3–1</a> · <a href="https://github.com/HendrikReh/neondojo/blob/main/knowledge/index.md">Engine decisions and match ratings</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/neongammon/"><img src="https://raw.githubusercontent.com/HendrikReh/neongammon/main/docs/assets/neongammon-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonGammon</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Use the Stage 13 direct-cubeful C++ engine on Apple Silicon M2+ to rank checker plays and decide when to double. Check a position from the command line, then run Monte Carlo rollouts or simulate a full match in Python.<br>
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
        PureTD learns when to double, take or pass by playing against itself. Track training in a local dashboard and compare models using the same dice rolls. The Rust engine evaluates positions in batches on Apple Silicon.<br>
        <a href="https://github.com/HendrikReh/puretd/releases/tag/v0.1.7">Download v0.1.7</a> · <a href="https://github.com/HendrikReh/puretd">Source</a> · <a href="https://hendrikreh.github.io/puretd/getting-started/">First training run</a> · <a href="https://github.com/HendrikReh/puretd#current-models-and-results">Models and results</a>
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
        Turn notes into a local Markdown wiki. Review proposed edits, explore <a href="https://github.com/open-knowledge-format/open-knowledge-format">Open Knowledge Format</a> bundles offline, follow citations to the original text, and restrict MCP access to pages with current, human-verified evidence. The web cockpit shows on every page whether a person has checked it.<br>
        <a href="https://github.com/HendrikReh/BundleWalker/releases/tag/v0.10.0">Public beta v0.10.0</a> · <a href="https://github.com/HendrikReh/BundleWalker">Source</a> · <a href="https://github.com/HendrikReh/BundleWalker/blob/master/docs/user-guide.md#explore-an-okf-bundle">Explore a bundle</a> · <a href="https://github.com/HendrikReh/BundleWalker#trusted-agent-access">Trusted agent access</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/NeonJudge/"><img src="https://raw.githubusercontent.com/HendrikReh/NeonJudge/main/assets/neonjudge-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonJudge</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Test how local Apple Silicon (oMLX) and cloud LLMs explain checker plays or choose moves blind across versioned prompts and board representations — or import production traces directly from <a href="https://hendrikreh.github.io/neondojo/">NeonDojo</a>. Catch illegal moves, pip-math errors and wrong hit or entry counts automatically, grade blinded Pass/Fail traces on an interactive board and calibrate binary LLM-as-Judges into Pass-All reports.<br>
        <a href="https://github.com/HendrikReh/NeonJudge/releases/tag/v0.4.1">Release v0.4.1</a> · <a href="https://github.com/HendrikReh/NeonJudge">Source</a> · <a href="https://hendrikreh.github.io/NeonJudge/e2e-walkthrough/">End-to-end walkthrough</a> · <a href="https://hendrikreh.github.io/NeonJudge/ml-engineer-guide/">ML engineer guide</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>
  <a name="security-and-reverse-engineering"></a><br><br>
  <img src="assets/security-and-reverse-engineering.svg" width="100%" align="top" alt="Security &amp; reverse engineering">
</h2>

<p>Packet forensics, binary analysis and local prompt injection detection.</p>

<table>
  <tbody>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/fireshark/"><img src="https://raw.githubusercontent.com/HendrikReh/fireshark/master/docs/assets/fireshark-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Fireshark</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Open a pcap or pcapng file in the Mac app and filter packets by protocol, endpoint or observed process. Follow a TCP conversation in the Rust CLI or query the capture through the local MCP server.<br>
        <a href="https://github.com/HendrikReh/fireshark/releases/tag/v1.0.0-rc.1">Mac release candidate v1.0.0-rc.1</a> · <a href="https://github.com/HendrikReh/fireshark/releases/tag/v0.9.0">Stable v0.9.0</a> · <a href="https://github.com/HendrikReh/fireshark">Source</a> · <a href="https://github.com/HendrikReh/fireshark#mcp-server">MCP setup</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/"><img src="https://raw.githubusercontent.com/HendrikReh/hopper_reverse_toolkit/master/docs/assets/hopper-logo.svg#svgView(viewBox(60,59,380,380))" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Hopper Reverse Toolkit</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Select a call in Hopper and trace which values a function can return together. In <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/hopper_investigations.html">Hopper Investigations for macOS</a>, compare arm64 and arm64e code, inspect Mach-O relocations and verify reports against the original binary.<br>
        <a href="https://github.com/HendrikReh/hopper_reverse_toolkit/releases/tag/v2.3.0">Download v2.3.0</a> · <a href="https://github.com/HendrikReh/hopper_reverse_toolkit">Source</a> · <a href="https://hendrikreh.github.io/hopper_reverse_toolkit/hopper_mcp.html">Ask About This in Codex or Claude Code</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/llm-guard/"><img src="https://raw.githubusercontent.com/HendrikReh/llm-guard/main/site/llm-guard.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>LLM-Guard</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Scan a prompt locally for signs of prompt injection. Select a finding in the browser to highlight the exact words that triggered it. Run the same Rust scanner on chat transcripts from the terminal and use JSON reports and exit codes in CI.<br>
        <a href="https://hendrikreh.github.io/llm-guard/#scanner">Try the scanner</a> · <a href="https://github.com/HendrikReh/llm-guard">Source</a> · <a href="https://hendrikreh.github.io/llm-guard/#install">Install the CLI</a> · <a href="https://github.com/HendrikReh/llm-guard/blob/main/docs/RULE_AUTHORING.md">Write your own rules</a>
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
        Organize and edit RAW photos without moving the originals. Use luminosity masks to adjust just the highlights or shadows. When your drive is disconnected, keep editing with smart previews.<br>
        <a href="https://github.com/HendrikReh/Folio/releases/tag/v0.10.1">Download Mac app v0.10.1</a> · <a href="https://github.com/HendrikReh/Folio">Source</a> · <a href="https://github.com/HendrikReh/Folio/blob/main/docs/Manual.md#8-developing">Develop a photo</a> · <a href="https://github.com/HendrikReh/Folio#status">Sky selection in the development build</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://hendrikreh.github.io/lauschbande/"><img src="assets/lauschbande-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>Lauschbande</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Listen to the German children's station MausRadio on Apple TV while a witch, a fairy and a unicorn dance to the live audio. See what is on next, or press pause and everyone falls asleep. An unofficial project, not affiliated with the broadcaster WDR.<br>
        <a href="https://github.com/HendrikReh/lauschbande">Source</a> · <a href="https://github.com/HendrikReh/lauschbande/blob/main/docs/screenshots/start.png">Screenshot</a> · <a href="https://github.com/HendrikReh/lauschbande#zu-testflight-hochladen">Install through TestFlight (German)</a>
      </td>
    </tr>
    <tr>
      <th align="left" width="1000">
        <a href="https://github.com/HendrikReh/neondojo-intro"><img src="https://raw.githubusercontent.com/HendrikReh/neondojo/main/assets/neondojo-logo.svg" width="36" height="36" align="absmiddle" alt=""> &nbsp;<strong>NeonDojo Intro</strong></a>
      </th>
    </tr>
    <tr>
      <td>
        Watch six neon scenes in 40 seconds, from a torii gate at sunrise to an opening 3–1 over a backgammon board. This demoscene intro for Apple Silicon Macs fits in 64 KiB: a single ARM64 assembly file draws every frame and synthesizes the soundtrack.<br>
        <a href="https://github.com/HendrikReh/neondojo-intro/releases/tag/v1.0.0">Download v1.0.0</a> · <a href="https://github.com/HendrikReh/neondojo-intro/releases/download/v1.0.0/NeonDojo-Retina.mp4">Watch the MP4</a> · <a href="https://github.com/HendrikReh/neondojo-intro">Source</a> · <a href="https://github.com/HendrikReh/neondojo-intro#screenshots">Screenshots</a>
      </td>
    </tr>
  </tbody>
</table>

<p align="center"><a href="#top">↑ Back to top</a></p>
