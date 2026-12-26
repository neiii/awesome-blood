<div align="center">

<img src="assets/blood-mark.svg" alt="Blood" width="96">

# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of apps, libraries, tools, games and articles for the [Blood programming language](https://github.com/anomalyco/blood), a memory-safe systems language from [Anomaly](https://anoma.ly) that compiles to native code and WebAssembly.

[Get started](https://github.com/anomalyco/blood#get-started) · [Guide](https://github.com/anomalyco/blood/tree/HEAD/docs/guide) · [Packages](https://github.com/anomalyco/blood/tree/HEAD/pkg) · [Website](https://blood-lang.org) · [Add your project](#contributing)

<sub>Blood is open source and in early pre-alpha. Expect projects here to be experimental and to break between compiler releases.</sub>

</div>

<!-- This file is generated from README.template.md and projects.json. -->
[Programs](#programs) (90) · [Libraries](#libraries) (78) · [Tooling](#tooling) (21) · [Articles](#articles) (4) · [Resources](#resources) (8)

## Featured

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/context-dot-dev/blood-browser"><img src="https://github.com/context-dot-dev.png?size=128" width="96" height="96" alt=""></a><br>
<a href="https://github.com/context-dot-dev/blood-browser"><b>blood-browser</b></a><br>
<img src="assets/drops/drop-bright.png" height="44" align="middle" alt="1.7k stars"> <b>1.7k</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-browser.png?v=d544d25ea9a1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>A headless browser written in Blood, with HTML and Markdown output, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Heman10x-NGU/llama.blood"><img src="https://github.com/Heman10x-NGU.png?size=128" width="96" height="96" alt=""></a><br>
<a href="https://github.com/Heman10x-NGU/llama.blood"><b>llama.blood</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="126 stars"> <b>126</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/llama-blood.png?v=699bc1c62b4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v1.0.0</code> today</sub><br>
<sub>A native Apple Silicon LLM inference engine in Blood and Metal that runs up to 16 local agents on one shared prompt by reading the shared KV cache once per step, in a 491 KB binary with no network capability.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Hona/marrow"><img src="https://raw.githubusercontent.com/Hona/marrow/HEAD/assets/brand/marrow-icon-256.png" width="96" height="96" alt=""></a><br>
<a href="https://github.com/Hona/marrow"><b>Marrow</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="65 stars"> <b>65</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/marrow.png?v=a790f787a288" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.14</code> today</sub><br>
<sub>A standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft, with sandboxed mods and no Forge or Fabric.</sub>
</td>
</tr>
</table>

## Programs

[Command Line](#command-line) · [Developer Tools](#developer-tools) · [Productivity](#productivity) · [Media](#media) · [Games](#games) · [Demos & Examples](#demos--examples)

### Command Line

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bawk"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bawk"><b>bawk</b></a><br>
<sub>A POSIX awk with SIMD field scanning and a built-in lazy DFA regex engine, benchmarked against mawk and gawk.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/caspiano/blood-cloc"><img src="https://github.com/caspiano.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/caspiano/blood-cloc"><b>bcloc</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bcloc.png?v=8e0f53f49616" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>Counts code, comments and blank lines by language.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bdu"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bdu"><b>bdu</b></a><br>
<sub>A disk usage analyzer with an interactive streaming TUI and scriptable modes, including JSON and ncdu export, with totals that match du to the byte.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bfd"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bfd"><b>bfd</b></a><br>
<sub>A parallel, drop-in replacement for fd that honours .gitignore, .ignore and .fdignore and supports fd&#x27;s file types, filters and exec.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bgrep"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bgrep"><b>bgrep</b></a><br>
<sub>A drop-in ripgrep replacement with rg&#x27;s flags and --json output, PCRE-style lookaround and backreferences, and built-in .gz and .zst search, with no C or PCRE2.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bjq"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bjq"><b>bjq</b></a><br>
<sub>A streaming jq with bindings, reduce and foreach, update operators, formatters and a pure-Blood regex engine, built for NDJSON.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ChaoticNebula5/bledout"><img src="https://github.com/ChaoticNebula5.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ChaoticNebula5/bledout"><b>bledout</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bledout.png?v=b5f5c9791084" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 1d ago</sub><br>
<sub>A timeline of when your Linux laptop was awake, asleep, off or died, with what sleep costs the battery, read from the systemd logs it already keeps.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hyein-cbio/bless"><img src="https://github.com/hyein-cbio.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/hyein-cbio/bless"><b>bless</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bless.png?v=757a78484b37" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.1</code> 2d ago</sub><br>
<sub>A terminal pager for fast navigation of large text and BGZF-compressed files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/praveenperera/bloodground"><img src="https://github.com/praveenperera.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/praveenperera/bloodground"><b>Bloodground</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodground.png?v=df5e3327e7f6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Five small standalone programs, including a graph auditor, a speaker diff for RTTM files and a Markdown indexer.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ilyasakin/bloodkit"><img src="https://raw.githubusercontent.com/ilyasakin/bloodkit/HEAD/docs/assets/bloodkit-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ilyasakin/bloodkit"><b>bloodkit</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodkit.png?v=18b7cbbe3f4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A sandboxed virtual Bash shell and in-memory VFS in pure Blood (caps: [], zero unsafe) with native CLI, C ABI, and a zero-import WebAssembly playground at ilyasakin.dev/bloodkit.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ishaan-jindal/btree"><img src="https://github.com/ishaan-jindal.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ishaan-jindal/btree"><b>btree</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/btree.png?v=7e31b33f6e48" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> 3d ago</sub><br>
<sub>A rewrite of GNU tree in pure Blood that prints directory trees with tree&#x27;s flags, sorting and colour control.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/nicolasLuduena/envbro"><img src="https://github.com/nicolasLuduena.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/nicolasLuduena/envbro"><b>envbro</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/envbro.png?v=7189391fcb94" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 3d ago</sub><br>
<sub>An encrypted local vault for development keys that you and your coding agents can look up or inject into commands.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-lantern"><img src="https://raw.githubusercontent.com/OneNoted/blood-lantern/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-lantern"><b>Lantern</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/lantern.png?v=6acef4820f46" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.14.0</code> 2d ago</sub><br>
<sub>A local full-text search engine for source trees, manuals and archives, with saved indexes.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Mvrxel/bloody-mrkdwn"><img src="https://raw.githubusercontent.com/Mvrxel/bloody-mrkdwn/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Mvrxel/bloody-mrkdwn"><b>mrkdwn</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="4 stars"> <b>4</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mrkdwn.png?v=9ea9ad9c4823" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A fast CommonMark to HTML renderer that matches every CommonMark 0.31.2 example.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/raythurman2386/muninn-vault-lint"><img src="https://github.com/raythurman2386.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/raythurman2386/muninn-vault-lint"><b>muninn-vault-lint</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/muninn-vault-lint.png?v=9ea9ad9c4823" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> 3d ago</sub><br>
<sub>Read-only Markdown vault linter in pure Blood: broken wikilinks, missing heading and block fragments, duplicate titles, JSON reports and Muninn-compatible --list-links.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-quarry"><img src="https://raw.githubusercontent.com/OneNoted/blood-quarry/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-quarry"><b>Quarry</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/quarry.png?v=22d595cfa657" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.9.0</code> 2d ago</sub><br>
<sub>A small relational database that runs SQL queries over CSV files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/binoverfl0w/sennctl"><img src="https://github.com/binoverfl0w.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/binoverfl0w/sennctl"><b>sennctl</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/sennctl.png?v=2f3f538298b8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> 1d ago</sub><br>
<sub>An unofficial Linux command line for Sennheiser MOMENTUM 5 headphones: noise control, equalizer, settings and devices.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/Term1zz"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/Term1zz"><b>Term1zz</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/term1zz.png?v=a3b43f9c856e" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 1d ago</sub><br>
<sub>A terminal environment manager and dotfile orchestrator for Linux and macOS, built with batatui and rice-safe symlink backups.</sub>
</td>
</tr>
</table>

### Developer Tools

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-atoll"><img src="https://raw.githubusercontent.com/OneNoted/blood-atoll/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-atoll"><b>Atoll</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/atoll.png?v=c7ee197c8659" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.14.0</code> 2d ago</sub><br>
<sub>Builds, inspects and checks FAT disk images in regular files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saadel/bctx"><img src="https://github.com/saadel.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saadel/bctx"><b>bctx</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bctx.png?v=88a953dfa04e" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A single-binary local codebase context engine and stdio MCP server for AI coding agents with embedded SQLite/FTS5 indexing, zero unsafe, and zero FFI.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ryuzcorp/blade"><img src="https://raw.githubusercontent.com/ryuzcorp/blade/HEAD/docs/logo.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ryuzcorp/blade"><b>BLADE</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="20 stars"> <b>20</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blade.png?v=2ab72796e896" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A proof-of-concept Durable Objects runtime that runs JavaScript and TypeScript apps in PsychoScript, on one machine or on several sharing an S3 bucket.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/bliggity"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/bliggity"><b>bliggity</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="13 stars"> <b>13</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bliggity.png?v=6cc5a3386573" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> 1d ago</sub><br>
<sub>An unofficial Blood fork and rewrite of ziggity, with in-process Git reads via bit and pure-Blood PR JSON parsing via bh.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/context-dot-dev/blood-browser"><img src="https://github.com/context-dot-dev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/context-dot-dev/blood-browser"><b>blood-browser</b></a><br>
<img src="assets/drops/drop-bright.png" height="44" align="middle" alt="1.7k stars"> <b>1.7k</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-browser.png?v=d544d25ea9a1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>A headless browser written in Blood, with HTML and Markdown output, screenshots, and Playwright, Puppeteer, Selenium, and MCP interfaces.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/socialitehermit/blood-infer"><img src="https://github.com/socialitehermit.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/socialitehermit/blood-infer"><b>blood-infer</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-infer.png?v=4aced4cdbb12" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A local GGUF LLM inference engine written in Blood, with command-line and interactive chat modes.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/QAInsights/blood-jmeter-poc"><img src="https://raw.githubusercontent.com/QAInsights/blood-jmeter-poc/HEAD/site/icon-512.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/QAInsights/blood-jmeter-poc"><b>blood-jmeter</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-jmeter.png?v=2c24f877f122" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A proof-of-concept load-test runner that takes Apache JMeter .jmx plans and writes .jtl results.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saadel/blood-react-compiler"><img src="https://github.com/saadel.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saadel/blood-react-compiler"><b>blood-react-compiler</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="5 stars"> <b>5</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-react-compiler.png?v=a997b9e24e60" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.0</code> today</sub><br>
<sub>A pure-Blood auto-memoizing TSX/JSX React Compiler (910 KB native binary, 80 KB gzipped WASM with a live 3-pane browser playground), with HIR/SSA lowering, reactive scope inference, zero unsafe, and zero FFI in core.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/shanmukh05/BloodLFM"><img src="https://github.com/shanmukh05.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/shanmukh05/BloodLFM"><b>BloodLFM</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="7 stars"> <b>7</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodlfm.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An inference engine for LiquidAI/LFM3-1.7B written in Blood, with an HTTP server and an interactive UI.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/mixlayer/bloody-tokens"><img src="https://github.com/mixlayer.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/mixlayer/bloody-tokens"><b>bloody-tokens</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloody-tokens.png?v=c82039461170" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A terminal chat client and OpenAI Responses API server for Qwen models, written in Blood, with CPU and Vulkan GPU execution.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/bpack"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/bpack"><b>bpack</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="28 stars"> <b>28</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bpack.png?v=69123ef17d95" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Builds Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/casket"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/casket"><b>Casket</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="14 stars"> <b>14</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/casket.png?v=3f6459142733" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 11d ago</sub><br>
<sub>A library and executable that runs a build in a fresh native workspace on Linux, macOS and Windows.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/duckblood"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/duckblood"><b>DuckBlood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/duckblood.png?v=4c9d413fbe46" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A vectorized columnar SQL OLAP and geospatial engine in pure Blood with S3-FIFO object caching, Parquet/GeoParquet/Iceberg/Delta support, and Chargewire/Quack wire servers.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-etch"><img src="https://raw.githubusercontent.com/OneNoted/blood-etch/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-etch"><b>Etch</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/etch.png?v=cc42864532dc" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.26.0</code> 2d ago</sub><br>
<sub>A workshop for two-layer printed circuit boards, with routing, clearance checks and KiCad exchange.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-farad"><img src="https://raw.githubusercontent.com/OneNoted/blood-farad/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-farad"><b>Farad</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/farad.png?v=f48a1aa8f302" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.13.0</code> 2d ago</sub><br>
<sub>A circuit simulator for exploring small analog designs described in text files.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-hearth"><img src="https://raw.githubusercontent.com/OneNoted/blood-hearth/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-hearth"><b>Hearth</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/hearth.png?v=3e5b7a421d56" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> 2d ago</sub><br>
<sub>A WebAssembly workbench that traces exported values to the instructions and file offsets that produced them.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/sim0wastaken/full-send/tree/HEAD/hbiy"><img src="https://github.com/sim0wastaken.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/sim0wastaken/full-send/tree/HEAD/hbiy"><b>How bad is yours?</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/how-bad-is-yours.png?v=9b42b5dd7665" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>hbiy-v0.2.0</code> today</sub><br>
<sub>An offline scanner for Claude Code and Codex logs that scores five habits of your coding agents and writes rules to fix them, as a command-line tool and a WebAssembly web page.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/terror/ichor"><img src="https://raw.githubusercontent.com/terror/ichor/HEAD/www/public/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/terror/ichor"><b>ichor</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/ichor.png?v=8885c986c2c1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>0.2.0</code> 2d ago</sub><br>
<sub>A JavaScript engine in pure Blood.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-kestrel"><img src="https://raw.githubusercontent.com/OneNoted/blood-kestrel/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-kestrel"><b>Kestrel</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/kestrel.png?v=80de41c1090f" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.20.0</code> 2d ago</sub><br>
<sub>Tools for assembling, linking and testing small RISC-V firmware images.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Heman10x-NGU/llama.blood"><img src="https://github.com/Heman10x-NGU.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Heman10x-NGU/llama.blood"><b>llama.blood</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="126 stars"> <b>126</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/llama-blood.png?v=699bc1c62b4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v1.0.0</code> today</sub><br>
<sub>A native Apple Silicon LLM inference engine in Blood and Metal that runs up to 16 local agents on one shared prompt by reading the shared KV cache once per step, in a 491 KB binary with no network capability.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/elberacasa/llama.blood"><img src="https://github.com/elberacasa.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/elberacasa/llama.blood"><b>llama.blood (elberacasa)</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/llama-blood-elberacasa.png?v=7050be79df24" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A GGUF LLM inference engine written in Blood, with a native CLI and server and a WebAssembly build of its core.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Traves-Theberge/llama.blood"><img src="https://github.com/Traves-Theberge.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Traves-Theberge/llama.blood"><b>llama.blood (Traves-Theberge)</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="7 stars"> <b>7</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/llama-blood-traves-theberge.png?v=bca51c297da7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A local LLM inference program written in Blood that loads GGUF models and runs from a CLI or a server.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-lode"><img src="https://raw.githubusercontent.com/OneNoted/blood-lode/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-lode"><b>Lode</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/lode.png?v=e170ce3805bc" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.17.0</code> 2d ago</sub><br>
<sub>An offline reader for Git history and object files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ricfulop/MIT-CBA-Glimmer15-Blood"><img src="https://github.com/ricfulop.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ricfulop/MIT-CBA-Glimmer15-Blood"><b>MIT-CBA-Glimmer15-Blood</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="11 stars"> <b>11</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mit-cba-glimmer15-blood.png?v=e80f1ebe85cc" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An inference engine for Muse Glimmer 1.5 30B written in Blood with Apple Metal.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-ridgeline"><img src="https://raw.githubusercontent.com/OneNoted/blood-ridgeline/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-ridgeline"><b>Ridgeline</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/ridgeline.png?v=201d44382e47" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.24.0</code> 2d ago</sub><br>
<sub>A terrain workbench for elevation grids, with catchments, contours, routes and lines of sight.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-rivet"><img src="https://raw.githubusercontent.com/OneNoted/blood-rivet/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-rivet"><b>Rivet</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/rivet.png?v=9d29c443d4e4" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.15.0</code> 2d ago</sub><br>
<sub>A parametric solid modeler for parts, assemblies and technical drawings, with STL export.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-shuttle"><img src="https://raw.githubusercontent.com/OneNoted/blood-shuttle/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-shuttle"><b>Shuttle</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/shuttle.png?v=4cf18bf847af" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.30.0</code> 2d ago</sub><br>
<sub>A grammar toolkit that generates standalone Blood parsers and helps debug LR conflicts.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/thermite"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/thermite"><b>Thermite</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="68 stars"> <b>68</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/thermite.png?v=9f90e7d0a454" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.7</code> 2d ago</sub><br>
<sub>Anomaly&#x27;s infrastructure as code for agents: describe it in JavaScript or TypeScript, preview changes and resume interrupted deploys.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/thorn"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/thorn"><b>Thorn</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="143 stars"> <b>143</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/thorn.png?v=ac1897c0e479" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.15</code> today</sub><br>
<sub>Anomaly&#x27;s package manager and build system for command-line tools, with JavaScript recipes and immutable installs.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/0xZKnw/trellis-blood"><img src="https://github.com/0xZKnw.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/0xZKnw/trellis-blood"><b>trellis-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/trellis-blood.png?v=d1d9154d7ed9" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A macOS desktop app, local API server, and inference engine for Apple Silicon, written in Blood with Metal.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ljt019/tusk"><img src="https://github.com/ljt019.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ljt019/tusk"><b>tusk</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="4 stars"> <b>4</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/tusk.png?v=cddb79e5da86" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.0</code> 3d ago</sub><br>
<sub>A GPU inference engine written in Blood for Base Labs&#x27; SystemOne decision models.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/eznix86/undermind"><img src="https://raw.githubusercontent.com/eznix86/undermind/HEAD/art/logo.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/eznix86/undermind"><b>undermind</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/undermind.png?v=ac8d88882442" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>A process manager that runs a Procfile and cron jobs from one binary, restarts single processes on demand, and reaps zombies as PID 1 in containers.</sub>
</td>
</tr>
</table>

### Productivity

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/TylerJNewman/claret"><img src="https://github.com/TylerJNewman.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/TylerJNewman/claret"><b>Claret</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/claret.png?v=a94f76ae4b9a" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.9.0</code> today</sub><br>
<sub>Keyboard launcher for macOS that opens and switches between apps, finds files without Spotlight and tiles windows, written in Blood with an AppKit layer in Objective-C.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/crypt"><img src="https://raw.githubusercontent.com/anomalyco/crypt/HEAD/site/public/icon-192.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/crypt"><b>Crypt</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="315 stars"> <b>315</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/crypt.png?v=a7e8e808f3db" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.2</code> 3d ago</sub><br>
<sub>Anomaly&#x27;s local-first email client for the desktop and browser, with an MCP server.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-daybook"><img src="https://raw.githubusercontent.com/OneNoted/blood-daybook/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-daybook"><b>Daybook</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/daybook.png?v=f48a1aa8f302" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.18.0</code> 2d ago</sub><br>
<sub>A local calendar planner that combines iCalendar schedules and finds meeting times across time zones.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-folio"><img src="https://raw.githubusercontent.com/OneNoted/blood-folio/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-folio"><b>Folio</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/folio.png?v=22750ed38603" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.20.0</code> 2d ago</sub><br>
<sub>An offline spreadsheet with a browser editor and command line that exchanges live formulas with XLSX and ODS.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/turdutra/homelab-services-blood"><img src="https://github.com/turdutra.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/turdutra/homelab-services-blood"><b>homelab-services-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/homelab-services-blood.png?v=51682c74a323" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Three small homelab services ported from Python: a CalDAV bridge and an update manager for Homarr dashboards, and Immich album sync by face.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/inxilpro/napkin"><img src="https://github.com/inxilpro.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/inxilpro/napkin"><b>Napkin</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/napkin.png?v=ff9ca8c770da" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.3</code> 2d ago</sub><br>
<sub>A notepad calculator for macOS in the spirit of Soulver and Numi: type maths in plain words and see answers as you go.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-nightjar"><img src="https://raw.githubusercontent.com/OneNoted/blood-nightjar/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-nightjar"><b>Nightjar</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/nightjar.png?v=4c4ce584068e" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.13.0</code> 2d ago</sub><br>
<sub>A public transport journey planner that runs locally on GTFS timetables.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ferdousbhai/omashop"><img src="https://raw.githubusercontent.com/ferdousbhai/omashop/HEAD/share/omashop.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ferdousbhai/omashop"><b>Omashop</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/omashop.png?v=56fd1570b88c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.1</code> 1d ago</sub><br>
<sub>A native shopping app and CLI for Linux (Vulkan) and macOS (Metal) featuring 100 vetted animal-free picks, clipboard and screen-snip visual search across Shopify Global Catalog, local price-drop and delivery alerts, and native Shop checkout.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saeedvaziry/pipedown"><img src="https://raw.githubusercontent.com/saeedvaziry/pipedown/HEAD/assets/logo.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saeedvaziry/pipedown"><b>PipeDown</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/pipedown.png?v=fdcf2fd553e2" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v1.2.1</code> 3d ago</sub><br>
<sub>A macOS app that mutes every microphone when you squeeze your AirPods stem, in any app.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/qr.den1zz.dev"><img src="https://raw.githubusercontent.com/Den1zzDev/qr.den1zz.dev/HEAD/packages/qr-frontend/web/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/qr.den1zz.dev"><b>qr.den1zz.dev</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/qr-den1zz-dev.png?v=cfaac6ae945c" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A client-side QR code studio compiled to WebAssembly, with custom styling, contrast checks, PNG/SVG export, and offline PWA support.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/binoverfl0w/senn-waybar"><img src="https://github.com/binoverfl0w.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/binoverfl0w/senn-waybar"><b>senn-waybar</b></a><br>
<sub>An unofficial Waybar module for Sennheiser MOMENTUM 5 headphones, with battery level and a control popup.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/turdutra/venna"><img src="https://raw.githubusercontent.com/turdutra/venna/HEAD/assets/venna-logo.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/turdutra/venna"><b>venna</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/venna.png?v=bfb88ff7db56" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A self-hosted feed reader: streams served as RSS, taste profiles per stream with an LLM judge, feeds from pages without RSS, an MCP server and a Homarr widget. Feed addresses never reach an LLM or agent.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/vixen"><img src="https://raw.githubusercontent.com/adonm/vixen/HEAD/assets/vixen.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/vixen"><b>Vixen</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="5 stars"> <b>5</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/vixen.png?v=ff28b7ab618a" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.9.0</code> 2d ago</sub><br>
<sub>An experimental web browser for reading, with its own HTML, CSS and JavaScript engines.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/shivkodam/whats-filling-my-mac"><img src="https://raw.githubusercontent.com/shivkodam/whats-filling-my-mac/HEAD/docs/icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/shivkodam/whats-filling-my-mac"><b>What&#x27;s filling my Mac?</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/what-s-filling-my-mac.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v1.0.0</code> 1d ago</sub><br>
<sub>See what&#x27;s filling up your Mac, explained in plain words. It can&#x27;t delete anything.</sub>
</td>
</tr>
</table>

### Media

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/DuoSRX/artery"><img src="https://raw.githubusercontent.com/DuoSRX/artery/HEAD/docs/icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/DuoSRX/artery"><b>Artery</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/artery.png?v=0b08f4d1effe" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>A native macOS menu bar audio mixer with per-app volume, output routing, chat balance and multitrack WAV recording.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saahiyo/BloodMesh"><img src="https://raw.githubusercontent.com/saahiyo/BloodMesh/HEAD/docs/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saahiyo/BloodMesh"><b>BloodMesh</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodmesh.png?v=3c2f0686dee3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.0</code> today</sub><br>
<sub>Reconstructs photos one shape at a time in the browser using a Blood search engine compiled to WebAssembly.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/bloodshot"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/bloodshot"><b>Bloodshot</b></a><br>
<img src="assets/drops/drop-bright.png" height="44" align="middle" alt="2.4k stars"> <b>2.4k</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodshot.png?v=470c69ed2ff1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> today</sub><br>
<sub>A code-first film studio written in Blood that combines 3D modeling, path tracing, simulation, motion graphics, compositing, editing, and sound mixing.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OxFrancesco/blotion"><img src="https://github.com/OxFrancesco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OxFrancesco/blotion"><b>Blotion</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blotion.png?v=c67d7e723e20" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial, early port of Remotion&#x27;s core idea: make videos with code, with no browser or GPU.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-galley"><img src="https://raw.githubusercontent.com/OneNoted/blood-galley/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-galley"><b>Galley</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/galley.png?v=2ffe4d830334" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.15.0</code> 2d ago</sub><br>
<sub>A typesetting engine that turns manuscripts into paginated, searchable PDFs.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-groove"><img src="https://raw.githubusercontent.com/OneNoted/blood-groove/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-groove"><b>Groove</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/groove.png?v=b9a1c67c5644" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.29.0</code> 2d ago</sub><br>
<sub>A lossless audio workstation that encodes and decodes FLAC and edits recordings down to individual samples.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-optic"><img src="https://raw.githubusercontent.com/OneNoted/blood-optic/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-optic"><b>Optic</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/optic.png?v=3369705300fb" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> 2d ago</sub><br>
<sub>A raster engine and image compositor driven by a text scene language.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/kkondaurov/rebound"><img src="https://github.com/kkondaurov.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/kkondaurov/rebound"><b>Rebound</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/rebound.png?v=8d46ae862dca" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A kinetic string synthesizer in the browser, with matching Blood and Rust engines you can compare side by side.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-soundloom"><img src="https://raw.githubusercontent.com/OneNoted/blood-soundloom/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-soundloom"><b>Soundloom</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/soundloom.png?v=c462653331e3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.29.0</code> 2d ago</sub><br>
<sub>A text score sequencer and synthesizer that renders music to audio.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/GabrielCoelhoCruz/systole"><img src="https://github.com/GabrielCoelhoCruz.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/GabrielCoelhoCruz/systole"><b>Systole</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/systole.png?v=e7e770e2dd35" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A native macOS player for Spotify, Audius and local files, with timed lyrics and a small player in the menu bar.</sub>
</td>
</tr>
</table>

### Games

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-apogee"><img src="https://raw.githubusercontent.com/OneNoted/blood-apogee/HEAD/site/art/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-apogee"><b>Apogee</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/apogee.png?v=29f6a6a0cf86" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.8.0</code> 2d ago</sub><br>
<sub>A 3D mountain flight game about flying a mail courier, exported as a single offline HTML file.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/luiscleto/bloodbender"><img src="https://github.com/luiscleto.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/luiscleto/bloodbender"><b>bloodbender</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodbender.png?v=3c1716610cd3" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Minesweeper with a no-guess assist, interface included. Playable in the browser at cleto.dev/bloodbender.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ilyasakin/blooddoom"><img src="https://raw.githubusercontent.com/ilyasakin/blooddoom/HEAD/docs/assets/blooddoom-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ilyasakin/blooddoom"><b>blooddoom</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blooddoom.png?v=937d49bd0dc8" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A DOOM .wad engine from scratch in pure Blood (caps: [], zero unsafe) with a 294 KB zero-import WebAssembly build, native ANSI terminal host, and live demo at ilyasakin.dev/blooddoom.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-bonk"><img src="https://raw.githubusercontent.com/OneNoted/blood-bonk/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-bonk"><b>Bonk</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bonk.png?v=0abd19cc4c44" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A multiplayer incremental game about bonking a drop of blood, compiled to WebAssembly and playable at blood.notes.supply.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-cartograph"><img src="https://raw.githubusercontent.com/OneNoted/blood-cartograph/HEAD/site/static/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-cartograph"><b>Cartograph</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/cartograph.png?v=938e93bb042f" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.8.0</code> 2d ago</sub><br>
<sub>A single-player sailing and trading game set in a deterministic island world, playable offline in the browser.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/raythurman2386/dropet"><img src="https://github.com/raythurman2386.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/raythurman2386/dropet"><b>dropet</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/dropet.png?v=b70457913e57" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A tamagotchi-style blood-drop desktop pet: 120x80 pixel art that grows as you feed, poke and play with it, in the terminal, a native always-on-top widget and the browser.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Hona/marrow"><img src="https://raw.githubusercontent.com/Hona/marrow/HEAD/assets/brand/marrow-icon-256.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Hona/marrow"><b>Marrow</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="65 stars"> <b>65</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/marrow.png?v=a790f787a288" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.14</code> today</sub><br>
<sub>A standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft, with sandboxed mods and no Forge or Fabric.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/nathanqueme/santa-vs-everybody"><img src="https://github.com/nathanqueme.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/nathanqueme/santa-vs-everybody"><b>Santa vs Everybody</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/santa-vs-everybody.png?v=77ce801c6e43" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A 3D boxing game where Santa fights elves, a reindeer and two kids, compiled to WebAssembly and playable at santa-vs-everybody.vercel.app.</sub>
</td>
</tr>
</table>

### Demos & Examples

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/cmdr-chara/blood-glass"><img src="https://github.com/cmdr-chara.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/cmdr-chara/blood-glass"><b>Blood Glass</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="4 stars"> <b>4</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-glass.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A macOS app that draws Liquid Glass from scratch in Blood and Metal, with draggable panes, a control gallery and pixel comparisons against macOS.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ChannelMinusOne/rain"><img src="https://raw.githubusercontent.com/ChannelMinusOne/rain/HEAD/page/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ChannelMinusOne/rain"><b>Blood Rain</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-rain.png?v=e80f1ebe85cc" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Red Matrix rain in the browser where every column is a poem, written while it falls by a language model of 638,976 numbers that runs in a 17 KB WebAssembly module.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-firefly"><img src="https://raw.githubusercontent.com/OneNoted/blood-firefly/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-firefly"><b>Firefly</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/firefly.png?v=86285d3741ce" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.18.0</code> 2d ago</sub><br>
<sub>A headless 16-bit computer with 4,096 words of RAM that you can step one instruction at a time.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/southpolesteve/first-blood"><img src="https://github.com/southpolesteve.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/southpolesteve/first-blood"><b>First Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/first-blood.png?v=df5e3327e7f6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A small example of Blood compiled to WebAssembly and running on Cloudflare Workers, with a live demo.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-fulcrum"><img src="https://raw.githubusercontent.com/OneNoted/blood-fulcrum/HEAD/site/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-fulcrum"><b>Fulcrum</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/fulcrum.png?v=391e0a68037c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> 2d ago</sub><br>
<sub>A 2D rigid body physics engine and interactive mechanics workshop that runs offline in the browser.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/fbehrens/mandelblood"><img src="https://github.com/fbehrens.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/fbehrens/mandelblood"><b>mandelblood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mandelblood.png?v=adc6af4f2aa6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A deep-zoom Mandelbrot explorer with arbitrary-precision maths in a 19 KB WebAssembly module, live at mandelblood.aufb.de.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/artisan-build/php-blood"><img src="https://github.com/artisan-build.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/artisan-build/php-blood"><b>php-blood</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="10 stars"> <b>10</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/php-blood.png?v=67f504836a6a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experiment in reproducing PHP 8.5&#x27;s value model and shared references, able to run a small subset of PHP.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-spruce"><img src="https://raw.githubusercontent.com/OneNoted/blood-spruce/HEAD/site/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-spruce"><b>Spruce</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/spruce.png?v=63f6693df334" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.11.0</code> 2d ago</sub><br>
<sub>A scripting language with a bytecode compiler, stack machine and diagnostics.</sub>
</td>
</tr>
</table>

## Libraries

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/orhun/batatui"><img src="https://github.com/orhun.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/orhun/batatui"><b>Batatui</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="93 stars"> <b>93</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/batatui.png?v=0bc53d69c735" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>An experimental port of Ratatui for building terminal user interfaces, with widget examples and demo apps.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/bentonow/bento-blood"><img src="https://github.com/bentonow.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/bentonow/bento-blood"><b>Bento for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bento-for-blood.png?v=8d46ae862dca" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for the Bento email API: send mail, manage subscribers and track events.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Joseluk/bgpu"><img src="https://raw.githubusercontent.com/Joseluk/bgpu/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Joseluk/bgpu"><b>bgpu</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="31 stars"> <b>31</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bgpu.png?v=e044453de9fc" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>An early port of wgpu to pure Blood. It translates WGSL to IR but can&#x27;t draw yet.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/erkamyaman/blood-native"><img src="https://raw.githubusercontent.com/erkamyaman/blood-native/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/erkamyaman/blood-native"><b>Blood Native</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="346 stars"> <b>346</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-native.png?v=5dd2cadc85f6" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.1</code> 1d ago</sub><br>
<sub>An early alpha library for iOS and Android apps in Blood. It draws real native views through React Native&#x27;s renderer, and Expo runs and builds the app.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/pkg"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/pkg"><b>Blood packages</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-packages.png?v=679f89838015" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>The official package index: more than 90 libraries for UI, SQL, HTTP, data formats, compression, text, graphics and more.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/logres-io/blood-actor"><img src="https://github.com/logres-io.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/logres-io/blood-actor"><b>blood-actor</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-actor.png?v=5447ee9cdbc8" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Durable actors in SQLite or PostgreSQL that handle one message at a time and save state, messages and timers together. Experimental.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-aws"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-aws"><b>blood-aws</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-aws.png?v=d19b6fd6402e" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) AWS SigV4 request signer and presigned URL generator, typed S3 request and XML codecs, S3 Tables ARN/REST helpers, and multi-cloud URI resolver.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-bm25"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-bm25"><b>blood-bm25</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-bm25.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) BM25 full-text search index with Roaring bitmap postings, positional phrase/slop, prefix/fuzzy queries, and Zstd segment persistence.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/arch-fan/blood-brotli"><img src="https://github.com/arch-fan.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/arch-fan/blood-brotli"><b>blood-brotli</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-brotli.png?v=0864302deb91" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.1</code> 1d ago</sub><br>
<sub>A Brotli encoder with levels 0 to 11, streams and dictionaries. It can also be built as a C library with the functions of libbrotlienc.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-chargewire"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-chargewire"><b>blood-chargewire</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-chargewire.png?v=51682c74a323" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood Chargewire 1.0 HTTP/Arrow IPC SQL and ADBC server protocol library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-contrib"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-contrib"><b>blood-contrib</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="5 stars"> <b>5</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-contrib.png?v=3f2c6027ecc3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> 1d ago</sub><br>
<sub>Community packages for Blood in one repository that takes pull requests.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-css"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-css"><b>blood-css</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-css.png?v=365576b0cc5b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.1</code> 2d ago</sub><br>
<sub>Pure-Blood (caps: []) CSS3 and Cascade Level 5 parser, selector matcher, and Bloom-filtered rule index.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/logres-io/blood-datastar"><img src="https://github.com/logres-io.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/logres-io/blood-datastar"><b>blood-datastar</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-datastar.png?v=cd35371d5ddd" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial Datastar package that updates pages with HTML and signals over Blood&#x27;s own HTTP server. Experimental.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/blood-dotenv"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/blood-dotenv"><b>blood-dotenv</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-dotenv.png?v=96bdc3ce78d1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Reads environment variables with .env file fallback, or parses .env text directly, with a small CLI to get, set and run.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/lassenordahl/blood-earcut"><img src="https://raw.githubusercontent.com/lassenordahl/blood-earcut/HEAD/site/preview/apple-touch-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/lassenordahl/blood-earcut"><b>blood-earcut</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-earcut.png?v=69b5a284e3d1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> 1d ago</sub><br>
<sub>Cuts polygons with holes into triangles, flat or in 3D, and extrudes them into meshes. A port of Mapbox&#x27;s earcut, with a browser demo.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-font-raster"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-font-raster"><b>blood-font-raster</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-font-raster.png?v=9b994250c7ed" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> 2d ago</sub><br>
<sub>Pure-Blood (caps: []) anti-aliased Bezier glyph rasterizer, glyph/shaped-run caches, and CSS FaceSet over blood-woff.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-geo"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-geo"><b>blood-geo</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-geo.png?v=35cd72aae7c1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) geospatial geometry, WKB/WKT/GeoJSON, STR R-Tree, CRS/PROJ transforms, H3 indexing, and Mapbox Vector Tiles library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-geoio"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-geoio"><b>blood-geoio</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-geoio.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood geospatial format I/O for GeoJSON, FlatGeobuf, GeoPackage, Shapefile, KML/GPX, GeoTIFF/COG, and GeoParquet metadata.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yusakman/blood-gltf"><img src="https://github.com/yusakman.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yusakman/blood-gltf"><b>blood-gltf</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-gltf.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) glTF 2.0 / GLB reader: parses the JSON document and binary chunk, reads strided and normalized accessors, and interleaves a vertex stream a renderer can upload directly.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-hnsw"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-hnsw"><b>blood-hnsw</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-hnsw.png?v=50f0deb627af" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) f32x8 SIMD and SQ8 i8x16.sdot vector similarity kernels and flat-arena HNSW index with zero-allocation workspace search, parallel batch search, and Zstd persistence.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-html"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-html"><b>blood-html</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-html.png?v=62012d354d8b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.0</code> 2d ago</sub><br>
<sub>Pure-Blood (caps: []) WHATWG HTML5 tokenizer, tree builder, DOM arena (SVG/MathML, template, Declarative Shadow DOM), and jsoup-style text/tag extraction.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/logres-io/blood-inertia"><img src="https://github.com/logres-io.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/logres-io/blood-inertia"><b>blood-inertia</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-inertia.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial Inertia adapter for React, Vue and Svelte pages, with partial reloads and deferred props. Experimental.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-inet"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-inet"><b>blood-inet</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-inet.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) IPv4 and IPv6 CIDR parsing, RFC 5952 formatting, containment, and subnet math library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-js"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-js"><b>blood-js</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-js.png?v=6e597257db2b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.6.0</code> 2d ago</sub><br>
<sub>Embeddable pure-Blood (caps: []) ECMA-262 / ES2025 JavaScript bytecode VM with structured diagnostics, resource limits, cooperative abort, and async host-call suspend/resume.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/atbender/blood-kernels"><img src="https://github.com/atbender.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/atbender/blood-kernels"><b>blood-kernels</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-kernels.png?v=859252908d4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Write NVIDIA GPU kernels in Blood, inspect their PTX and launch them through the CUDA driver API.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-layout"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-layout"><b>blood-layout</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-layout.png?v=6a7ba2f2bbfc" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.6.2</code> 2d ago</sub><br>
<sub>Pure-Blood (caps: []) CSS Block, IFC, Flexbox, Grid, Table, Float, and Positioned layout engine with pixel-grid rounding, per-node caching, CSS math sizing, and contain.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yusakman/blood-math3d"><img src="https://github.com/yusakman.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yusakman/blood-math3d"><b>blood-math3d</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-math3d.png?v=4aced4cdbb12" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Dependency-free 3D math with column-major Mat4, Vec3, quaternions, scalar helpers and a spherical camera rig.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/0xZKnw/blood-metal"><img src="https://github.com/0xZKnw.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/0xZKnw/blood-metal"><b>blood-metal</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-metal.png?v=8d46ae862dca" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>Typed Apple Metal compute bindings, with precompiled kernels and benchmarks.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/baronunread/blood-oath"><img src="https://raw.githubusercontent.com/baronunread/blood-oath/HEAD/docs/public/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/baronunread/blood-oath"><b>blood-oath</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="32 stars"> <b>32</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-oath.png?v=9f3f613324c7" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Accounts and sign-in for Blood apps, in the spirit of Better Auth: passwords, sessions and GitHub sign-in in your own SQLite or PostgreSQL. Early, not for production.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-pmtiles"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-pmtiles"><b>blood-pmtiles</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-pmtiles.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood PMTiles v3 and MBTiles cloud-native map tile archive reader and writer.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-qr"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-qr"><b>blood-qr</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-qr.png?v=1bffc5a81fc8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>Pure-Blood (caps: []) ISO/IEC 18004 QR code encoder and UTF-8 half-block terminal renderer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-quack-wire"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-quack-wire"><b>blood-quack-wire</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-quack-wire.png?v=51682c74a323" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) DuckDB Quack v3 binary wire protocol codec with zero dependencies.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/logres-io/blood-raft"><img src="https://github.com/logres-io.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/logres-io/blood-raft"><b>blood-raft</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-raft.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Raft consensus with elections, snapshots and a crash-safe file store; the core does no I/O, so you bring the network. Experimental.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-s3fifo"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-s3fifo"><b>blood-s3fifo</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-s3fifo.png?v=0a5e3bd126b4" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood 16-shard S3-FIFO scan-resistant block cache, range coalescer, singleflight dedup, and ObjectStore VFS.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-wayland-shm"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-wayland-shm"><b>blood-wayland-shm</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-wayland-shm.png?v=16d54cadf38e" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 2d ago</sub><br>
<sub>Header-free dlopen C23 Wayland SHM and CSD WindowHost with SIMD BGRA8 compositor and PNG encoder for Blood ui.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yusakman/blood-webgl"><img src="https://github.com/yusakman.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yusakman/blood-webgl"><b>blood-webgl</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-webgl.png?v=c5f9e7e4d7a7" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>WebGL2 bindings for Blood: an extern service for the calls a 3D scene needs, a checked constant table, and an in-VM record host that tests the call sequence without a browser.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-woff"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-woff"><b>blood-woff</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-woff.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> 3d ago</sub><br>
<sub>Pure-Blood (caps: []) WOFF 1.0 and WOFF 2.0 web font decoder to SFNT/OpenType.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-xlsx"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-xlsx"><b>blood-xlsx</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-xlsx.png?v=291212322407" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) Excel .xlsx spreadsheet reader and writer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/sapatevaibhav/blood2D"><img src="https://raw.githubusercontent.com/sapatevaibhav/blood2D/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/sapatevaibhav/blood2D"><b>Blood2D</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood2d.png?v=76d48983d3de" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A code-first 2D game framework for Android in Blood, with pure-Blood Aseprite decoding, sprite batching, SDF text, saves, Vulkan/GLES 3.0 rendering, and AAudio sound.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/pabloprx/bloodborm"><img src="https://github.com/pabloprx.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/pabloprx/bloodborm"><b>bloodbORM</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodborm.png?v=3114b7ff3e52" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Experimental SQLite schema migrations generated from Blood structs, as a library and command-line tool.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Logan9312/Bloodcord"><img src="https://github.com/Logan9312.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Logan9312/Bloodcord"><b>Bloodcord</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodcord.png?v=d5d45e8fc2e3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.1</code> today</sub><br>
<sub>A Discord library that stays close to Discord&#x27;s own API, with typed slash commands, buttons and modals, automatic rate limiting and sharding, and an optional server cache.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/bloodgraph"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/bloodgraph"><b>BloodGraph</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodgraph.png?v=3b1cf268bc2c" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A typed graph runtime for durable workflows that survive a crash, inspired by LangGraph.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/snkh0111/BloodModel"><img src="https://github.com/snkh0111.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/snkh0111/BloodModel"><b>BloodModel</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodmodel.png?v=331ee9c0a7fd" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 1d ago</sub><br>
<sub>Native Blood library for multi-criteria decision making with min-max normalization, Shannon entropy weighting, and TOPSIS, verified against high-precision Python Decimal references.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/orkuhh/bloodrdp"><img src="https://github.com/orkuhh.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/orkuhh/bloodrdp"><b>BloodRDP</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodrdp.png?v=f3df23147f88" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An early pre-alpha Remote Desktop Protocol client library, with an example viewer. Its cryptography is unaudited.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/lassenordahl/bloodvh"><img src="https://raw.githubusercontent.com/lassenordahl/bloodvh/HEAD/site/preview/apple-touch-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/lassenordahl/bloodvh"><b>bloodvh</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodvh.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>A mesh BVH for raycasts, mouse picking, closest points and collision tests, with scenes of many meshes and a browser demo.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hlix-ai/bloody-agents"><img src="https://github.com/hlix-ai.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/hlix-ai/bloody-agents"><b>bloody-agents</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloody-agents.png?v=5562954a50c7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Blood-native framework for durable agents, workflows and graphs that runs the same code natively and on Cloudflare Workers, Vercel, Netlify and Deno.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ilyasakin/bloodywasm"><img src="https://raw.githubusercontent.com/ilyasakin/bloodywasm/HEAD/docs/assets/bloodywasm-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ilyasakin/bloodywasm"><b>bloodywasm</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodywasm.png?v=18b7cbbe3f4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A pure-Blood (caps: [], zero unsafe) WebAssembly 1.0 and WASI Preview 1 runtime with 100% W3C spec conformance, native CLI, C ABI, and zero-import Wasm-in-Wasm playground at ilyasakin.dev/bloodywasm.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/cortesi/blu"><img src="https://raw.githubusercontent.com/cortesi/blu/HEAD/sandbox/web/mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/cortesi/blu"><b>blu</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="7 stars"> <b>7</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blu.png?v=4c88f0e5b15b" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler and virtual machine.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/bpe"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/bpe"><b>bpe</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bpe.png?v=4aced4cdbb12" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>Pure-Blood tiktoken-compatible BPE tokenizer supporting cl100k_base, o200k_base, and r50k_base with parallel batch encoding and vocabulary training.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/bson.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/bson.blood"><b>bson.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bson-blood.png?v=3a4f9c409bde" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>MongoDB&#x27;s BSON and Extended JSON, with mapping to your own structs and strict limits for untrusted input.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/dallas-ng/bsoup"><img src="https://github.com/dallas-ng.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/dallas-ng/bsoup"><b>bsoup</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bsoup.png?v=a02e7b6616d2" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 1d ago</sub><br>
<sub>A port of Python&#x27;s Beautiful Soup that parses, searches, edits and prints HTML, even when it is broken.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/michidk/clot"><img src="https://github.com/michidk.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/michidk/clot"><b>clot</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/clot.png?v=cfc640fd49b5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 2d ago</sub><br>
<sub>Adds env-variable fallbacks, config files, validation rules, richer help and dynamic completions for six shells to std.cli.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/discord.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/discord.blood"><b>discord.blood</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="13 stars"> <b>13</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/discord-blood.png?v=cf70851f8da1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.0</code> today</sub><br>
<sub>A Discord bot library with typed gateway events, slash commands, interactive components, automatic sharding, optional Redis support and offline testing.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/aoprisan/dreyri"><img src="https://github.com/aoprisan.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/aoprisan/dreyri"><b>dreyri</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/dreyri.png?v=8456ea58750b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.6.0</code> today</sub><br>
<sub>Live web apps in the style of Elm that run on the server and keep every open tab in sync, with no JavaScript to write. Experimental.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/gdblood"><img src="https://raw.githubusercontent.com/Den1zzDev/gdblood/HEAD/assets/gdblood.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/gdblood"><b>gdblood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/gdblood.png?v=36faa4c4f1ff" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Proof-of-concept GDExtension bindings that connect Blood to Godot 4.8.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/hnsw"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/hnsw"><b>hnsw</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/hnsw.png?v=df5e3327e7f6" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>Pure-Blood SIMD-accelerated HNSW approximate nearest-neighbor vector index with f32 FMA and i8x16 sdot SQ8 quantization, flat arenas, and binary serialization.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/distortriver/html-sanitizer.blood"><img src="https://github.com/distortriver.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/distortriver/html-sanitizer.blood"><b>html-sanitizer.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/html-sanitizer-blood.png?v=cd35371d5ddd" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>Cleans untrusted HTML against an allowlist to prevent XSS, with policies for comments and rendered Markdown.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/humanize.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/humanize.blood"><b>humanize</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="7 stars"> <b>7</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/humanize.png?v=deb98e20cb04" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>Formats and parses human-readable numbers, sizes and durations, and displays relative times.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/inboxjot/inboxjot-blood"><img src="https://inboxjot.com/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/inboxjot/inboxjot-blood"><b>Inboxjot for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/inboxjot-for-blood.png?v=c0a0fa3f086e" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for the Inboxjot email API: send mail, manage contacts and campaigns, read inboxes and verify webhooks.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/distortriver/libphonenumber.blood"><img src="https://github.com/distortriver.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/distortriver/libphonenumber.blood"><b>libphonenumber.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/libphonenumber-blood.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>A port of Google&#x27;s libphonenumber that parses, validates and formats phone numbers of every country.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/pottekkat/macml-blood"><img src="https://github.com/pottekkat.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/pottekkat/macml-blood"><b>macml-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="5 stars"> <b>5</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/macml-blood.png?v=371eb25dc3f8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>Apple&#x27;s on-device text recognition, speech transcription, translation, language analysis and language model on macOS, ported from the Go library macml.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/mongo.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/mongo.blood"><b>mongo.blood</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="10 stars"> <b>10</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mongo-blood.png?v=b1c29ff78f6a" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.1</code> today</sub><br>
<sub>An early MongoDB client in pure Blood, with transactions, change streams, connection pooling and replica set failover.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/openrouter-blood-sdk"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/openrouter-blood-sdk"><b>openrouter-blood-sdk</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/openrouter-blood-sdk.png?v=439fb53b6dea" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial OpenRouter SDK with chat, streaming, embeddings, images, audio, video, files and batches.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/parlajs/parla-blood"><img src="https://raw.githubusercontent.com/parlajs/parla-blood/HEAD/.github/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/parlajs/parla-blood"><b>parla</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/parla.png?v=386e0b1c341d" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.7.0</code> 1d ago</sub><br>
<sub>Experimental typed i18n: a macro reads ICU or MessageFormat 2 messages at compile time, with plurals and number grouping for each locale.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/satyakwok/partial_json"><img src="https://github.com/satyakwok.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/satyakwok/partial_json"><b>partial_json</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/partial-json.png?v=fd4b2e7ba7ee" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 1d ago</sub><br>
<sub>Reads JSON while it is still arriving, one chunk at a time. Experimental.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/postshiba/postshiba-blood"><img src="https://github.com/postshiba.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/postshiba/postshiba-blood"><b>PostShiba for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/postshiba-for-blood.png?v=df5e3327e7f6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental client for the PostShiba email API, with stubs for testing sends offline.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/satyakwok/progress_bar"><img src="https://github.com/satyakwok.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/satyakwok/progress_bar"><b>progress_bar</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/progress-bar.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Progress bars and spinners for the terminal. Experimental.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/psychoscript/tree/HEAD/blood"><img src="https://raw.githubusercontent.com/anomalyco/psychoscript/HEAD/website/site/art/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/psychoscript/tree/HEAD/blood"><b>PsychoScript</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="916 stars"> <b>916</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/psychoscript.png?v=fa469128d039" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.21.0</code> 3d ago</sub><br>
<sub>The pure-Blood version of Anomaly&#x27;s confined, resumable JavaScript interpreter, with a CLI and C library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/michidk/pulse"><img src="https://raw.githubusercontent.com/michidk/pulse/HEAD/site/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/michidk/pulse"><b>Pulse</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/pulse.png?v=d2487bd39e55" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A Vulkan-first 3D game engine that draws through bgpu, with Rapier physics and glTF scenes, and a command line that lets coding agents drive, inspect and test a running game. Its examples run in the browser at michidk.github.io/pulse.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/rvcas/spatter"><img src="https://raw.githubusercontent.com/rvcas/spatter/main/docs/public/spatter-icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/rvcas/spatter"><b>Spatter</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="12 stars"> <b>12</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/spatter.png?v=5b4a5c4a0cf2" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A Drizzle-like typed SQL query builder and schema toolkit for PostgreSQL, MySQL, and SQLite built over Blood&#x27;s sql service, with @derive tables, anonymous-struct inserts and patches, typed projections, and compile-time dialect checks.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-strata"><img src="https://raw.githubusercontent.com/OneNoted/blood-strata/HEAD/site/touch.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-strata"><b>Strata</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/strata.png?v=d85e88357d94" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.7.0</code> 2d ago</sub><br>
<sub>A power-cut tolerant NOR flash journal for sensor readings, with a small file store.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/distortriver/telegram-bot.blood"><img src="https://github.com/distortriver.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/distortriver/telegram-bot.blood"><b>telegram-bot.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/telegram-bot-blood.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 2d ago</sub><br>
<sub>A Telegram Bot API library with every method and type, long polling, webhooks, file uploads and offline testing.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/jmeyers35/temporal-blood"><img src="https://github.com/jmeyers35.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/jmeyers35/temporal-blood"><b>temporal-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/temporal-blood.png?v=112e38e76e19" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental Temporal SDK: write workflows in Blood and connect directly over gRPC.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/neiii/blood-totem"><img src="https://raw.githubusercontent.com/neiii/blood-totem/HEAD/assets/icon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/neiii/blood-totem"><b>totem</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/totem.png?v=b70457913e57" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial port of TOTEMui: 13 inputs and 31 readouts for native windows, including faders, encoders, meters and scopes, drawn with Blood&#x27;s ui package.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Siemko/uap-blood"><img src="https://github.com/Siemko.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Siemko/uap-blood"><b>uap-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/uap-blood.png?v=43a5ab4af5b6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Browser, operating system and device detection from user agent strings, ported from uap-go.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/uuid"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/uuid"><b>uuid</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/uuid.png?v=9ea9ad9c4823" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>Zero-allocation RFC 9562 UUID (v4, v5, v7 with monotonic counter), ULID, and NanoID library with explicit Clock/Random capabilities.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/third774/violet-blood"><img src="https://github.com/third774.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/third774/violet-blood"><b>Violet Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/violet-blood.png?v=314d61defad5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for writing small native VioletOS apps and games.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/raythurman2386/blood-wikilink"><img src="https://github.com/raythurman2386.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/raythurman2386/blood-wikilink"><b>wikilink</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/wikilink.png?v=8d46ae862dca" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Obsidian-style wikilink, heading and block-reference parsing for Markdown in pure Blood, with byte-offset spans, completion queries, parity fixtures and shrinking property tests.</sub>
</td>
</tr>
</table>

## Tooling

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/homebrew-tap"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/homebrew-tap"><b>Anomaly Homebrew tap</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="16 stars"> <b>16</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/anomaly-homebrew-tap.png?v=73dfaca4053c" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Homebrew formulae for each Blood tool, plus blood-tools to install all five at once: brew install anomalyco/tap/blood-tools.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/cmdr-chara/blood-anything"><img src="https://github.com/cmdr-chara.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/cmdr-chara/blood-anything"><b>Blood Anything</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="45 stars"> <b>45</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-anything.png?v=29de75efb11d" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 1d ago</sub><br>
<sub>A coding agent skill, CLI and MCP server for building Blood apps, generating FFI bindings and testing ports against the original code.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/komplexkonjugat/blood-oath"><img src="https://raw.githubusercontent.com/komplexkonjugat/blood-oath/gh-pages/favicon.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/komplexkonjugat/blood-oath"><b>Blood Oath</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="4 stars"> <b>4</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-oath.png?v=d04f60675cd0" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.0</code> today</sub><br>
<sub>Formal contract verifier and zero-dependency dependent-type proof kernel written in Blood that proves linked BIR functions or produces concrete failing inputs, with an independent Lean 4 and nanoda certified core.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-actionlint"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-actionlint"><b>blood-actionlint</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-actionlint.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Checks GitHub Actions workflow files, with actionlint&#x27;s messages. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-apidiff"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-apidiff"><b>blood-apidiff</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-apidiff.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Compares two versions of a Blood package and reports which API changes break its users, with rules checked against the compiler. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/DiegoCraft26/blood-bindgen"><img src="https://github.com/DiegoCraft26.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/DiegoCraft26/blood-bindgen"><b>blood-bindgen</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-bindgen.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 1d ago</sub><br>
<sub>Generates Blood bindings from a C header and verifies struct layouts and calls against C.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-compat"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-compat"><b>blood-compat</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-compat.png?v=d815e9741f8a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Type-checks community projects with several Blood releases and compares the results, to show which ones a new release broke.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/itsethandev/blood-flake"><img src="https://github.com/itsethandev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/itsethandev/blood-flake"><b>blood-flake</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-flake.png?v=314d61defad5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A Nix flake for the Blood compiler and standard library on x86-64 Linux.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-hadolint"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-hadolint"><b>blood-hadolint</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-hadolint.png?v=d815e9741f8a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Finds common mistakes in Dockerfiles, using hadolint&#x27;s rule codes. Written in Blood.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-load"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-load"><b>blood-load</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-load.png?v=ead18ad831db" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Load-tests an HTTP server and reports requests per second, latency percentiles and errors. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-lychee"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-lychee"><b>blood-lychee</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-lychee.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Finds broken links between files and headings in Markdown, without using the network. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/MoviaQ/blood-repl"><img src="https://github.com/MoviaQ.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/MoviaQ/blood-repl"><b>blood-repl</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-repl.png?v=a3b43f9c856e" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 3d ago</sub><br>
<sub>An interactive REPL for Blood: evaluates expressions, lets and top-level items one line at a time through blood run.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-repocheck"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-repocheck"><b>blood-repocheck</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-repocheck.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> 1d ago</sub><br>
<sub>Checks workflows, Dockerfiles and Markdown links of a repository in one run. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yuseferi/blood-watchexec"><img src="https://github.com/yuseferi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yuseferi/blood-watchexec"><b>blood-watchexec</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-watchexec.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Runs a command again whenever files change, and restarts servers. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/0xZKnw/bloodc"><img src="https://github.com/0xZKnw.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/0xZKnw/bloodc"><b>BloodC</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodc.png?v=2e3d07045bc3" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial, experimental Blood compiler written in Rust, for native code and WebAssembly. Documented in French.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/gonzalogjuka/bloodup"><img src="https://github.com/gonzalogjuka.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/gonzalogjuka/bloodup"><b>bloodup</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodup.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Installs, updates and switches Blood versions on Windows, and checks what is missing to build programs. Unofficial, written in Go.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/editors"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/editors"><b>Editor support</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/editor-support.png?v=4cc68386e160" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>Official syntax support for Zed, Neovim and VS Code, from the Blood repository.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/RoiSoleil/eripgrep"><img src="https://raw.githubusercontent.com/RoiSoleil/eripgrep/HEAD/bundles/org.eclipse.eripgrep/icons/eripgrep.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/RoiSoleil/eripgrep"><b>ERipGrep</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/eripgrep.png?v=aed8f350304a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Eclipse search view backed by ripgrep or bgrep, with multiline and regex search, replace with preview and file filters. Auto mode prefers bgrep.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/haalp/paint2blood"><img src="https://raw.githubusercontent.com/haalp/paint2blood/HEAD/assets/icon.png" width="56" height="56" alt=""></a><br>
<a href="https://github.com/haalp/paint2blood"><b>paint2blood</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="17 stars"> <b>17</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/paint2blood.png?v=70f2385606bc" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>Ports pure Python, Go, TypeScript and Rust functions to Blood, checks each against the original and benchmarks both. Written in Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/AfkaraLP/transfusion"><img src="https://github.com/AfkaraLP.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/AfkaraLP/transfusion"><b>Transfusion</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/transfusion.png?v=2fde508d4781" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial Blood interpreter, native linker and WebAssembly compiler written in Rust.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/tree-sitter-blood"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/tree-sitter-blood"><b>tree-sitter-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="8 stars"> <b>8</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/tree-sitter-blood.png?v=b3833761a79a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>The official Tree-sitter grammar, with the generated parser.</sub>
</td>
</tr>
</table>

## Articles

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://simonebova.com/en/writing/how-bad-is-yours"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://simonebova.com/en/writing/how-bad-is-yours"><b>511 Requests in 26 Seconds</b></a><br>
<sub>How coding agents built a log scanner in Blood and called it done twice with 93% of the Codex logs missing, and what planting bugs in it on purpose did and didn&#x27;t catch.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/"><b>A Language For Nobody</b></a><br>
<sub>Armin Ronacher on the languages now being built with and for coding agents, with Blood as a leading example.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep"><img src="https://static.zenn.studio/images/icon.png" width="56" height="56" alt=""></a><br>
<a href="https://zenn.dev/soyukke/articles/blood-lang-bgrep-vs-kizu-kgrep"><b>Blood (bgrep) vs Kizu</b></a><br>
<sub>A Japanese walkthrough of Blood and bgrep that compares their design and measured performance with the author&#x27;s own self-hosted language, Kizu.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://news.ycombinator.com/item?id=51013015"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://news.ycombinator.com/item?id=51013015"><b>Blood on Hacker News</b></a><br>
<sub>The Hacker News discussion of Blood&#x27;s open-source release.</sub>
</td>
</tr>
</table>

## Resources

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood"><b>Blood</b></a><br>
<img src="assets/drops/drop-bright.png" height="44" align="middle" alt="13.3k stars"> <b>13.3k</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood.png?v=ddec4f0566c6" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>The official repository: the self-hosting compiler, standard library, first-party packages and apps, and the issue tracker.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood-benchmarks"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood-benchmarks"><b>Blood benchmarks</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="24 stars"> <b>24</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-benchmarks.png?v=2ea0902fc4ca" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Anomaly&#x27;s reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, including the losses.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/examples"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/examples"><b>Blood examples</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-examples.png?v=7e4c59d320ee" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>Official starter programs, smallest first, plus larger standalone examples.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/docs/guide"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/docs/guide"><b>Blood guide</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-guide.png?v=4c80aeff55c6" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>The official guide to the language, effects, ownership, concurrency, testing, packages and performance.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/skills/blood"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/skills/blood"><b>Blood skill</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-skill.png?v=30e952c91f2b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.23</code> 1d ago</sub><br>
<sub>Official instructions and checked examples that teach coding agents to write Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/"><b>blood-lang.org</b></a><br>
<sub>The Blood website: language overview, checked examples, and Blood&#x27;s command-line tools with their benchmarks and installers.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/changelog"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/changelog"><b>Changelog</b></a><br>
<sub>Release notes and checksums for every Blood tool, also published as a JSON feed.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/llms.txt"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/llms.txt"><b>llms.txt</b></a><br>
<sub>Every public Blood page as Markdown for coding agents, with llms-full.txt combining them into one file.</sub>
</td>
</tr>
</table>

<sub>Stars, by drop: dried under 10, dark 10+, red 100+, bright 1k+. Bars: commits per day over the last 28 days, oldest on the left; a droplet is a quiet day.</sub>

## Contributing

To add a project, edit [`projects.json`](projects.json) and open a pull request. `README.md` is generated.

Daily discovery searches GitHub for `package.blood` files, the `blood-lang` topic and mentions of Blood, and lists anything new in a [New Blood projects](https://github.com/neiii/awesome-blood/issues?q=is%3Aissue+is%3Aopen+label%3Anew-projects) issue. Tagging your repository with the `blood-lang` topic is the surest way to be found, here and in GitHub search.

## License

The list is [CC0 1.0](LICENSE). The badge renderer and Blood's mark keep their own licenses; see [`NOTICE.md`](NOTICE.md).
