<div align="center">

<img src="assets/blood-mark.svg" alt="Blood" width="96">

# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of apps, libraries, tools, games and articles for the [Blood programming language](https://github.com/anomalyco/blood), a memory-safe systems language from [Anomaly](https://anoma.ly) that compiles to native code and WebAssembly.

[Get started](https://github.com/anomalyco/blood#get-started) · [Guide](https://github.com/anomalyco/blood/tree/HEAD/docs/guide) · [Packages](https://github.com/anomalyco/blood/tree/HEAD/pkg) · [Website](https://blood-lang.org) · [Add your project](#contributing)

<sub>Blood is open source and in early pre-alpha. Expect projects here to be experimental and to break between compiler releases.</sub>

</div>

<!-- This file is generated from README.template.md and projects.json. -->
[Programs](#programs) (62) · [Libraries](#libraries) (51) · [Tooling](#tooling) (9) · [Articles](#articles) (3) · [Resources](#resources) (8)

## Featured

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Hona/marrow"><img src="https://github.com/Hona.png?size=128" width="96" height="96" alt=""></a><br>
<a href="https://github.com/Hona/marrow"><b>Marrow</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="22 stars"> <b>22</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/marrow.png?v=e587fae48793" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft, with sandboxed mods and no Forge or Fabric.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ryuzcorp/blade"><img src="https://github.com/ryuzcorp.png?size=128" width="96" height="96" alt=""></a><br>
<a href="https://github.com/ryuzcorp/blade"><b>BLADE</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="13 stars"> <b>13</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blade.png?v=5dda824bd556" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A proof-of-concept Durable Objects runtime that runs JavaScript and TypeScript apps in PsychoScript, on one machine or on several sharing an S3 bucket.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/artisan-build/php-blood"><img src="https://github.com/artisan-build.png?size=128" width="96" height="96" alt=""></a><br>
<a href="https://github.com/artisan-build/php-blood"><b>php-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/php-blood.png?v=acb572bf69a0" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experiment in reproducing PHP 8.5&#x27;s value model and shared references, able to run a small subset of PHP.</sub>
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
<a href="https://blood-lang.org/bdu"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bdu"><b>bdu</b></a><br>
<sub>A disk usage analyzer with an interactive streaming TUI and scriptable modes, including JSON and ncdu export, with totals that match du to the byte.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://blood-lang.org/bfd"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://blood-lang.org/bfd"><b>bfd</b></a><br>
<sub>A parallel, drop-in replacement for fd that honours .gitignore, .ignore and .fdignore and supports fd&#x27;s file types, filters and exec.</sub>
</td>
</tr>
<tr>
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
<td align="center" valign="top" width="33%">
<a href="https://github.com/hyein-cbio/bless"><img src="https://github.com/hyein-cbio.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/hyein-cbio/bless"><b>bless</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bless.png?v=940128a1c1ef" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>A terminal pager for fast navigation of large text and BGZF-compressed files.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/praveenperera/bloodground"><img src="https://github.com/praveenperera.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/praveenperera/bloodground"><b>Bloodground</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodground.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Five small standalone programs, including a graph auditor, a speaker diff for RTTM files and a Markdown indexer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ishaan-jindal/btree"><img src="https://github.com/ishaan-jindal.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ishaan-jindal/btree"><b>btree</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/btree.png?v=a8a31b16a8d3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>A rewrite of GNU tree in pure Blood that prints directory trees with tree&#x27;s flags, sorting and colour control.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/nicolasLuduena/envbro"><img src="https://github.com/nicolasLuduena.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/nicolasLuduena/envbro"><b>envbro</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/envbro.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> 1d ago</sub><br>
<sub>An encrypted local vault for development keys that you and your coding agents can look up or inject into commands.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-lantern"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-lantern"><b>Lantern</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/lantern.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.13.0</code> 1d ago</sub><br>
<sub>A local full-text search engine for source trees, manuals and archives, with saved indexes.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Mvrxel/bloody-mrkdwn"><img src="https://github.com/Mvrxel.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Mvrxel/bloody-mrkdwn"><b>mrkdwn</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mrkdwn.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A fast CommonMark to HTML renderer that matches every CommonMark 0.31.2 example.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/raythurman2386/muninn-vault-lint"><img src="https://github.com/raythurman2386.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/raythurman2386/muninn-vault-lint"><b>muninn-vault-lint</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/muninn-vault-lint.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> 1d ago</sub><br>
<sub>Read-only Markdown vault linter in pure Blood: broken wikilinks, missing heading and block fragments, duplicate titles, JSON reports and Muninn-compatible --list-links.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-quarry"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-quarry"><b>Quarry</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/quarry.png?v=15b2001a005f" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.9.0</code> today</sub><br>
<sub>A small relational database that runs SQL queries over CSV files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/binoverfl0w/sennctl"><img src="https://github.com/binoverfl0w.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/binoverfl0w/sennctl"><b>sennctl</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/sennctl.png?v=ebc003429fc5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.2</code> today</sub><br>
<sub>An unofficial Linux command line for Sennheiser MOMENTUM 5 headphones: noise control, equalizer, settings and devices.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/Term1zz"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/Term1zz"><b>Term1zz</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/term1zz.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A terminal environment manager and dotfile orchestrator for Linux and macOS, built with batatui and rice-safe symlink backups.</sub>
</td>
</tr>
</table>

### Developer Tools

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-atoll"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-atoll"><b>Atoll</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/atoll.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.12.0</code> 1d ago</sub><br>
<sub>Builds, inspects and checks FAT disk images in regular files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saadel/bctx"><img src="https://github.com/saadel.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saadel/bctx"><b>bctx</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bctx.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A single-binary local codebase context engine and stdio MCP server for AI coding agents with embedded SQLite/FTS5 indexing, zero unsafe, and zero FFI.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/ryuzcorp/blade"><img src="https://github.com/ryuzcorp.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/ryuzcorp/blade"><b>BLADE</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="13 stars"> <b>13</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blade.png?v=5dda824bd556" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A proof-of-concept Durable Objects runtime that runs JavaScript and TypeScript apps in PsychoScript, on one machine or on several sharing an S3 bucket.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/bliggity"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/bliggity"><b>bliggity</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bliggity.png?v=931b9cefe3b2" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>An unofficial Blood fork and rewrite of ziggity, with in-process Git reads via bit and pure-Blood PR JSON parsing via bh.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/QAInsights/blood-jmeter-poc"><img src="https://github.com/QAInsights.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/QAInsights/blood-jmeter-poc"><b>blood-jmeter</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-jmeter.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A proof-of-concept load-test runner that takes Apache JMeter .jmx plans and writes .jtl results.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saadel/blood-react-compiler"><img src="https://github.com/saadel.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saadel/blood-react-compiler"><b>blood-react-compiler</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-react-compiler.png?v=7b7c4b50f0e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> today</sub><br>
<sub>A pure-Blood auto-memoizing TSX/JSX React Compiler (910 KB native binary, 80 KB gzipped WASM with a live 3-pane browser playground), with HIR/SSA lowering, reactive scope inference, zero unsafe, and zero FFI in core.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/bpack"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/bpack"><b>bpack</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="25 stars"> <b>25</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bpack.png?v=771ba93beee5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Builds Linux OCI images from Dockerfiles without Docker, BuildKit or a daemon.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/casket"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/casket"><b>Casket</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="11 stars"> <b>11</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/casket.png?v=19448ff2f7fe" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 8d ago</sub><br>
<sub>A library and executable that runs a build in a fresh native workspace on Linux, macOS and Windows.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/duckblood"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/duckblood"><b>DuckBlood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/duckblood.png?v=2e79ed420a78" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A vectorized columnar SQL OLAP and geospatial engine in pure Blood with S3-FIFO object caching, Parquet/GeoParquet/Iceberg/Delta support, and Chargewire/Quack wire servers.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-etch"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-etch"><b>Etch</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/etch.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.23.0</code> 1d ago</sub><br>
<sub>A workshop for two-layer printed circuit boards, with routing, clearance checks and KiCad exchange.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-farad"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-farad"><b>Farad</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/farad.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.12.0</code> 1d ago</sub><br>
<sub>A circuit simulator for exploring small analog designs described in text files.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-hearth"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-hearth"><b>Hearth</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/hearth.png?v=f0c411c78c3b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> today</sub><br>
<sub>A WebAssembly workbench that traces exported values to the instructions and file offsets that produced them.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/terror/ichor"><img src="https://github.com/terror.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/terror/ichor"><b>ichor</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/ichor.png?v=4e21803bad68" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>0.2.0</code> today</sub><br>
<sub>A JavaScript engine in pure Blood.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-kestrel"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-kestrel"><b>Kestrel</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/kestrel.png?v=abffb0bb9920" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.20.0</code> today</sub><br>
<sub>Tools for assembling, linking and testing small RISC-V firmware images.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-lode"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-lode"><b>Lode</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/lode.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.12.0</code> 1d ago</sub><br>
<sub>An offline reader for Git history and object files.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-ridgeline"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-ridgeline"><b>Ridgeline</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/ridgeline.png?v=9acaacdda05a" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.23.0</code> 1d ago</sub><br>
<sub>A terrain workbench for elevation grids, with catchments, contours, routes and lines of sight.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-rivet"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-rivet"><b>Rivet</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/rivet.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.14.0</code> 1d ago</sub><br>
<sub>A parametric solid modeler for parts, assemblies and technical drawings, with STL export.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-shuttle"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-shuttle"><b>Shuttle</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/shuttle.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.16.0</code> 1d ago</sub><br>
<sub>A grammar toolkit that generates standalone Blood parsers and helps debug LR conflicts.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/thermite"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/thermite"><b>Thermite</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="57 stars"> <b>57</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/thermite.png?v=2ce270128d70" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.7</code> today</sub><br>
<sub>Anomaly&#x27;s infrastructure as code for agents: describe it in JavaScript or TypeScript, preview changes and resume interrupted deploys.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/thorn"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/thorn"><b>Thorn</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="104 stars"> <b>104</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/thorn.png?v=51399855ae53" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.13</code> today</sub><br>
<sub>Anomaly&#x27;s package manager and build system for command-line tools, with JavaScript recipes and immutable installs.</sub>
</td>
</tr>
</table>

### Productivity

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/crypt"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/crypt"><b>Crypt</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="297 stars"> <b>297</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/crypt.png?v=93fed7d5b068" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.2</code> today</sub><br>
<sub>Anomaly&#x27;s local-first email client for the desktop and browser, with an MCP server.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-daybook"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-daybook"><b>Daybook</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/daybook.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.15.0</code> 1d ago</sub><br>
<sub>A local calendar planner that combines iCalendar schedules and finds meeting times across time zones.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-folio"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-folio"><b>Folio</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/folio.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An offline spreadsheet with a browser editor and command line that exchanges live formulas with XLSX and ODS.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/turdutra/homelab-services-blood"><img src="https://github.com/turdutra.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/turdutra/homelab-services-blood"><b>homelab-services-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/homelab-services-blood.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Three small homelab services ported from Python: a CalDAV bridge and an update manager for Homarr dashboards, and Immich album sync by face.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/inxilpro/napkin"><img src="https://github.com/inxilpro.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/inxilpro/napkin"><b>Napkin</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/napkin.png?v=f1d799c03dd0" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.4.3</code> today</sub><br>
<sub>A notepad calculator for macOS in the spirit of Soulver and Numi: type maths in plain words and see answers as you go.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-nightjar"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-nightjar"><b>Nightjar</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/nightjar.png?v=9b6ee07df67d" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.12.0</code> 1d ago</sub><br>
<sub>A public transport journey planner that runs locally on GTFS timetables.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/saeedvaziry/pipedown"><img src="https://github.com/saeedvaziry.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/saeedvaziry/pipedown"><b>PipeDown</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/pipedown.png?v=4da67561b7dd" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v1.2.1</code> today</sub><br>
<sub>A macOS app that mutes every microphone when you squeeze your AirPods stem, in any app.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/qr.den1zz.dev"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/qr.den1zz.dev"><b>qr.den1zz.dev</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/qr-den1zz-dev.png?v=2994becf3529" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A client-side QR code studio compiled to WebAssembly, with custom styling, contrast checks, PNG/SVG export, and offline PWA support.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/binoverfl0w/senn-waybar"><img src="https://github.com/binoverfl0w.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/binoverfl0w/senn-waybar"><b>senn-waybar</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/senn-waybar.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial Waybar module for Sennheiser MOMENTUM 5 headphones, with battery level and a control popup.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/vixen"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/vixen"><b>Vixen</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/vixen.png?v=44f5817869d8" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental web browser for reading, with its own HTML, CSS and JavaScript engines.</sub>
</td>
</tr>
</table>

### Media

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OxFrancesco/blotion"><img src="https://github.com/OxFrancesco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OxFrancesco/blotion"><b>Blotion</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blotion.png?v=224b3024e1fb" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial, early port of Remotion&#x27;s core idea: make videos with code, with no browser or GPU.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-galley"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-galley"><b>Galley</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/galley.png?v=329ec4390f48" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.15.0</code> today</sub><br>
<sub>A typesetting engine that turns manuscripts into paginated, searchable PDFs.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-groove"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-groove"><b>Groove</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/groove.png?v=0d58aa665c7c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.27.0</code> 1d ago</sub><br>
<sub>A lossless audio workstation that encodes and decodes FLAC and edits recordings down to individual samples.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-optic"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-optic"><b>Optic</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/optic.png?v=f6a955845d5c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> today</sub><br>
<sub>A raster engine and image compositor driven by a text scene language.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/kkondaurov/rebound"><img src="https://github.com/kkondaurov.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/kkondaurov/rebound"><b>Rebound</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/rebound.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A kinetic string synthesizer in the browser, with matching Blood and Rust engines you can compare side by side.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-soundloom"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-soundloom"><b>Soundloom</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/soundloom.png?v=adc1b752ce6b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.28.0</code> 1d ago</sub><br>
<sub>A text score sequencer and synthesizer that renders music to audio.</sub>
</td>
</tr>
</table>

### Games

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-apogee"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-apogee"><b>Apogee</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/apogee.png?v=0a6c2c55128b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.7.0</code> 1d ago</sub><br>
<sub>A 3D mountain flight game about flying a mail courier, exported as a single offline HTML file.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/luiscleto/bloodbender"><img src="https://github.com/luiscleto.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/luiscleto/bloodbender"><b>bloodbender</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodbender.png?v=4b625686c580" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Minesweeper with a no-guess assist, interface included. Playable in the browser at cleto.dev/bloodbender.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-bonk"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-bonk"><b>Bonk</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bonk.png?v=859252908d4f" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A multiplayer incremental game about bonking a drop of blood, compiled to WebAssembly and playable at blood.notes.supply.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-cartograph"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-cartograph"><b>Cartograph</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/cartograph.png?v=994d19fcc549" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.8.0</code> today</sub><br>
<sub>A single-player sailing and trading game set in a deterministic island world, playable offline in the browser.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Hona/marrow"><img src="https://github.com/Hona.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Hona/marrow"><b>Marrow</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="22 stars"> <b>22</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/marrow.png?v=e587fae48793" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A standalone Minecraft mod loader that attaches to unmodified vanilla Minecraft, with sandboxed mods and no Forge or Fabric.</sub>
</td>
</tr>
</table>

### Demos & Examples

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-firefly"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-firefly"><b>Firefly</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/firefly.png?v=9db9a68ec29b" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.17.0</code> 1d ago</sub><br>
<sub>A headless 16-bit computer with 4,096 words of RAM that you can step one instruction at a time.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/southpolesteve/first-blood"><img src="https://github.com/southpolesteve.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/southpolesteve/first-blood"><b>First Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/first-blood.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A small example of Blood compiled to WebAssembly and running on Cloudflare Workers, with a live demo.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-fulcrum"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-fulcrum"><b>Fulcrum</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/fulcrum.png?v=3347231661e5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.10.0</code> today</sub><br>
<sub>A 2D rigid body physics engine and interactive mechanics workshop that runs offline in the browser.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/fbehrens/mandelblood"><img src="https://github.com/fbehrens.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/fbehrens/mandelblood"><b>mandelblood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mandelblood.png?v=b70457913e57" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A deep-zoom Mandelbrot explorer with arbitrary-precision maths in a 19 KB WebAssembly module, live at mandelblood.aufb.de.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/artisan-build/php-blood"><img src="https://github.com/artisan-build.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/artisan-build/php-blood"><b>php-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/php-blood.png?v=acb572bf69a0" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experiment in reproducing PHP 8.5&#x27;s value model and shared references, able to run a small subset of PHP.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-spruce"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-spruce"><b>Spruce</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/spruce.png?v=40e62c4bf5c4" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.11.0</code> today</sub><br>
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
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="51 stars"> <b>51</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/batatui.png?v=5dda824bd556" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>An experimental port of Ratatui for building terminal user interfaces, with widget examples and demo apps.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/bentonow/bento-blood"><img src="https://github.com/bentonow.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/bentonow/bento-blood"><b>Bento for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bento-for-blood.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for the Bento email API: send mail, manage subscribers and track events.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Joseluk/bgpu"><img src="https://github.com/Joseluk.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Joseluk/bgpu"><b>bgpu</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="9 stars"> <b>9</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bgpu.png?v=6f3eaf04c586" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An early port of wgpu to pure Blood. It translates WGSL to IR but can&#x27;t draw yet.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/pkg"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/pkg"><b>Blood packages</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-packages.png?v=ff83053ddbfb" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
<sub>The official package index: more than 90 libraries for UI, SQL, HTTP, data formats, compression, text, graphics and more.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-aws"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-aws"><b>blood-aws</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-aws.png?v=931b9cefe3b2" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) AWS SigV4 request signer and presigned URL generator, typed S3 request and XML codecs, S3 Tables ARN/REST helpers, and multi-cloud URI resolver.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-bm25"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-bm25"><b>blood-bm25</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-bm25.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) BM25 full-text search index with Roaring bitmap postings, positional phrase/slop, prefix/fuzzy queries, and Zstd segment persistence.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-chargewire"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-chargewire"><b>blood-chargewire</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-chargewire.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood Chargewire 1.0 HTTP/Arrow IPC SQL and ADBC server protocol library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-css"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-css"><b>blood-css</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-css.png?v=3f2c6027ecc3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> today</sub><br>
<sub>Pure-Blood (caps: []) CSS3 and Cascade Level 5 parser, selector matcher, and Bloom-filtered rule index.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/blood-dotenv"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/blood-dotenv"><b>blood-dotenv</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-dotenv.png?v=304cc880e72d" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Reads environment variables with .env file fallback, or parses .env text directly, with a small CLI to get, set and run.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/lassenordahl/blood-earcut"><img src="https://github.com/lassenordahl.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/lassenordahl/blood-earcut"><b>blood-earcut</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-earcut.png?v=9b42b5dd7665" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>Cuts polygons with holes into triangles, flat or in 3D, and extrudes them into meshes. A port of Mapbox&#x27;s earcut, with a browser demo.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-font-raster"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-font-raster"><b>blood-font-raster</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-font-raster.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>Pure-Blood (caps: []) anti-aliased Bezier glyph rasterizer, glyph/shaped-run caches, and CSS FaceSet over blood-woff.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-geo"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-geo"><b>blood-geo</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-geo.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) geospatial geometry, WKB/WKT/GeoJSON, STR R-Tree, CRS/PROJ transforms, H3 indexing, and Mapbox Vector Tiles library.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-geoio"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-geoio"><b>blood-geoio</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-geoio.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood geospatial format I/O for GeoJSON, FlatGeobuf, GeoPackage, Shapefile, KML/GPX, GeoTIFF/COG, and GeoParquet metadata.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-hnsw"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-hnsw"><b>blood-hnsw</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-hnsw.png?v=931b9cefe3b2" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) f32x8 SIMD and SQ8 i8x16.sdot vector similarity kernels and flat-arena HNSW index with zero-allocation workspace search, parallel batch search, and Zstd persistence.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-html"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-html"><b>blood-html</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-html.png?v=3f2c6027ecc3" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.3.0</code> today</sub><br>
<sub>Pure-Blood (caps: []) WHATWG HTML5 tokenizer, tree builder, DOM arena (SVG/MathML, template, Declarative Shadow DOM), and jsoup-style text/tag extraction.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-inet"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-inet"><b>blood-inet</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-inet.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) IPv4 and IPv6 CIDR parsing, RFC 5952 formatting, containment, and subnet math library.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-js"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-js"><b>blood-js</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-js.png?v=ead18ad831db" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.0</code> today</sub><br>
<sub>Embeddable pure-Blood (caps: []) ECMA-262 / ES2025 JavaScript bytecode VM with structured diagnostics, resource limits, cooperative abort, and async host-call suspend/resume.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/atbender/blood-kernels"><img src="https://github.com/atbender.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/atbender/blood-kernels"><b>blood-kernels</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="6 stars"> <b>6</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-kernels.png?v=69b5a284e3d1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Write NVIDIA GPU kernels in Blood, inspect their PTX and launch them through the CUDA driver API.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-layout"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-layout"><b>blood-layout</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-layout.png?v=38372f77df6c" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.5.1</code> today</sub><br>
<sub>Pure-Blood (caps: []) CSS Block, IFC, Flexbox, Grid, Table, Float, and Positioned layout engine with pixel-grid rounding, per-node caching, CSS math sizing, and contain.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/yusakman/blood-math3d"><img src="https://github.com/yusakman.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/yusakman/blood-math3d"><b>blood-math3d</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-math3d.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Dependency-free 3D math with column-major Mat4, Vec3, quaternions, scalar helpers and a spherical camera rig.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/0xZKnw/blood-metal"><img src="https://github.com/0xZKnw.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/0xZKnw/blood-metal"><b>blood-metal</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-metal.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> 1d ago</sub><br>
<sub>Typed Apple Metal compute bindings, with precompiled kernels and benchmarks.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-pmtiles"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-pmtiles"><b>blood-pmtiles</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-pmtiles.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood PMTiles v3 and MBTiles cloud-native map tile archive reader and writer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-qr"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-qr"><b>blood-qr</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-qr.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Pure-Blood (caps: []) ISO/IEC 18004 QR code encoder and UTF-8 half-block terminal renderer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-quack-wire"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-quack-wire"><b>blood-quack-wire</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-quack-wire.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) DuckDB Quack v3 binary wire protocol codec with zero dependencies.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-s3fifo"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-s3fifo"><b>blood-s3fifo</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-s3fifo.png?v=3f2c6027ecc3" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood 16-shard S3-FIFO scan-resistant block cache, range coalescer, singleflight dedup, and ObjectStore VFS.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-wayland-shm"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-wayland-shm"><b>blood-wayland-shm</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-wayland-shm.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Header-free dlopen C23 Wayland SHM and CSD WindowHost with SIMD BGRA8 compositor and PNG encoder for Blood ui.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-woff"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-woff"><b>blood-woff</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-woff.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.1</code> today</sub><br>
<sub>Pure-Blood (caps: []) WOFF 1.0 and WOFF 2.0 web font decoder to SFNT/OpenType.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/adonm/blood-xlsx"><img src="https://github.com/adonm.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/adonm/blood-xlsx"><b>blood-xlsx</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-xlsx.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Pure-Blood (caps: []) Excel .xlsx spreadsheet reader and writer.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/bloodgraph"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/bloodgraph"><b>BloodGraph</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodgraph.png?v=48b6c4a6e5a6" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A typed graph runtime for durable workflows that survive a crash, inspired by LangGraph.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/orkuhh/bloodrdp"><img src="https://github.com/orkuhh.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/orkuhh/bloodrdp"><b>BloodRDP</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodrdp.png?v=b456f27df512" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An early pre-alpha Remote Desktop Protocol client library, with an example viewer. Its cryptography is unaudited.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/lassenordahl/bloodvh"><img src="https://github.com/lassenordahl.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/lassenordahl/bloodvh"><b>bloodvh</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodvh.png?v=4f0988ba5e78" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>A mesh BVH for raycasts, mouse picking, closest points and collision tests, with scenes of many meshes and a browser demo.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/cortesi/blu"><img src="https://github.com/cortesi.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/cortesi/blu"><b>blu</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blu.png?v=df3f797ee13a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An embeddable Luau runtime written in Blood, with a type checker, bytecode compiler and virtual machine.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/bpe"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/bpe"><b>bpe</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bpe.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Pure-Blood tiktoken-compatible BPE tokenizer supporting cl100k_base, o200k_base, and r50k_base with parallel batch encoding and vocabulary training.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/bson.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/bson.blood"><b>bson.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bson-blood.png?v=d815e9741f8a" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>MongoDB&#x27;s BSON and Extended JSON, with mapping to your own structs and strict limits for untrusted input.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/discord.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/discord.blood"><b>discord.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/discord-blood.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A Discord bot library with typed gateway events, slash commands, interactive components, automatic sharding, optional Redis support and offline testing.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Den1zzDev/gdblood"><img src="https://github.com/Den1zzDev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Den1zzDev/gdblood"><b>gdblood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/gdblood.png?v=5655196af706" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Proof-of-concept GDExtension bindings that connect Blood to Godot 4.8.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/hnsw"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/hnsw"><b>hnsw</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/hnsw.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Pure-Blood SIMD-accelerated HNSW approximate nearest-neighbor vector index with f32 FMA and i8x16 sdot SQ8 quantization, flat arenas, and binary serialization.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/humanize.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/humanize.blood"><b>humanize</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="5 stars"> <b>5</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/humanize.png?v=bc68f18fdcb5" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Formats and parses human-readable numbers, sizes and durations, and displays relative times.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/inboxjot/inboxjot-blood"><img src="https://github.com/inboxjot.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/inboxjot/inboxjot-blood"><b>Inboxjot for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/inboxjot-for-blood.png?v=d815e9741f8a" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for the Inboxjot email API: send mail, manage contacts and campaigns, read inboxes and verify webhooks.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/pottekkat/macml-blood"><img src="https://github.com/pottekkat.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/pottekkat/macml-blood"><b>macml-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/macml-blood.png?v=dfe35af7932d" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Apple&#x27;s on-device text recognition, speech transcription, translation, language analysis and language model on macOS, ported from the Go library macml.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/infinitytmbots/mongo.blood"><img src="https://github.com/infinitytmbots.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/infinitytmbots/mongo.blood"><b>mongo.blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="8 stars"> <b>8</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/mongo-blood.png?v=2a1b490528e1" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>An early MongoDB client in pure Blood, with transactions, change streams, connection pooling and replica set failover.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/oieduardorabelo/openrouter-blood-sdk"><img src="https://github.com/oieduardorabelo.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/oieduardorabelo/openrouter-blood-sdk"><b>openrouter-blood-sdk</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/openrouter-blood-sdk.png?v=5dda824bd556" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial OpenRouter SDK with chat, streaming, embeddings, images, audio, video, files and batches.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/parlajs/parla-blood"><img src="https://github.com/parlajs.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/parlajs/parla-blood"><b>parla</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/parla.png?v=d9c1d6e70eee" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>Experimental typed i18n: a macro reads ICU or MessageFormat 2 messages at compile time, with plurals and number grouping for each locale.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/postshiba/postshiba-blood"><img src="https://github.com/postshiba.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/postshiba/postshiba-blood"><b>PostShiba for Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/postshiba-for-blood.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental client for the PostShiba email API, with stubs for testing sends offline.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/psychoscript/tree/HEAD/blood"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/psychoscript/tree/HEAD/blood"><b>PsychoScript</b></a><br>
<img src="assets/drops/drop-red.png" height="44" align="middle" alt="872 stars"> <b>872</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/psychoscript.png?v=64b89ef41f82" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.21.0</code> today</sub><br>
<sub>The pure-Blood version of Anomaly&#x27;s confined, resumable JavaScript interpreter, with a CLI and C library.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/OneNoted/blood-strata"><img src="https://github.com/OneNoted.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/OneNoted/blood-strata"><b>Strata</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/strata.png?v=dbc971fae709" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.7.0</code> today</sub><br>
<sub>A power-cut tolerant NOR flash journal for sensor readings, with a small file store.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/jmeyers35/temporal-blood"><img src="https://github.com/jmeyers35.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/jmeyers35/temporal-blood"><b>temporal-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/temporal-blood.png?v=0eb98d6c574f" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental Temporal SDK: write workflows in Blood and connect directly over gRPC.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/Siemko/uap-blood"><img src="https://github.com/Siemko.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/Siemko/uap-blood"><b>uap-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/uap-blood.png?v=a05622092d91" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Browser, operating system and device detection from user agent strings, ported from uap-go.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/superintelligenceco/uuid"><img src="https://github.com/superintelligenceco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/superintelligenceco/uuid"><b>uuid</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/uuid.png?v=59cad07585a8" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>Zero-allocation RFC 9562 UUID (v4, v5, v7 with monotonic counter), ULID, and NanoID library with explicit Clock/Random capabilities.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/third774/violet-blood"><img src="https://github.com/third774.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/third774/violet-blood"><b>Violet Blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/violet-blood.png?v=cd35371d5ddd" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An experimental SDK for writing small native VioletOS apps and games.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/raythurman2386/blood-wikilink"><img src="https://github.com/raythurman2386.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/raythurman2386/blood-wikilink"><b>wikilink</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/wikilink.png?v=881b5d6b30f7" height="32" alt="Commits per day over the last 28 days"><br>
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
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/anomaly-homebrew-tap.png?v=6937084b5ec9" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Homebrew formulae for each Blood tool, plus blood-tools to install all five at once: brew install anomalyco/tap/blood-tools.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/cmdr-chara/blood-anything"><img src="https://github.com/cmdr-chara.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/cmdr-chara/blood-anything"><b>Blood Anything</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="12 stars"> <b>12</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-anything.png?v=0c3f05711b38" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.2.0</code> today</sub><br>
<sub>A coding agent skill, CLI and MCP server for building Blood apps, generating FFI bindings and testing ports against the original code.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/itsethandev/blood-flake"><img src="https://github.com/itsethandev.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/itsethandev/blood-flake"><b>blood-flake</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-flake.png?v=cd35371d5ddd" height="32" alt="Commits per day over the last 28 days"><br>
<sub>A Nix flake for the Blood compiler and standard library on x86-64 Linux.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/MoviaQ/blood-repl"><img src="https://github.com/MoviaQ.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/MoviaQ/blood-repl"><b>blood-repl</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="1 star"> <b>1</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-repl.png?v=724a82e4a028" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.1.0</code> today</sub><br>
<sub>An interactive REPL for Blood: evaluates expressions, lets and top-level items one line at a time through blood run.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/0xZKnw/bloodc"><img src="https://github.com/0xZKnw.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/0xZKnw/bloodc"><b>BloodC</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="0 stars"> <b>0</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/bloodc.png?v=b345832f2648" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial, experimental Blood compiler written in Rust, for native code and WebAssembly. Documented in French.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/editors"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/editors"><b>Editor support</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/editor-support.png?v=71de3e193e86" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
<sub>Official syntax support for Zed, Neovim and VS Code, from the Blood repository.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/RoiSoleil/eripgrep"><img src="https://github.com/RoiSoleil.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/RoiSoleil/eripgrep"><b>ERipGrep</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="3 stars"> <b>3</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/eripgrep.png?v=448aca6e2aa3" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Eclipse search view backed by ripgrep or bgrep, with multiline and regex search, replace with preview and file filters. Auto mode prefers bgrep.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/AfkaraLP/transfusion"><img src="https://github.com/AfkaraLP.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/AfkaraLP/transfusion"><b>Transfusion</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/transfusion.png?v=dbdc85386b00" height="32" alt="Commits per day over the last 28 days"><br>
<sub>An unofficial Blood interpreter, native linker and WebAssembly compiler written in Rust.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/tree-sitter-blood"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/tree-sitter-blood"><b>tree-sitter-blood</b></a><br>
<img src="assets/drops/drop-dried.png" height="44" align="middle" alt="2 stars"> <b>2</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/tree-sitter-blood.png?v=a1b3753829b4" height="32" alt="Commits per day over the last 28 days"><br>
<sub>The official Tree-sitter grammar, with the generated parser.</sub>
</td>
</tr>
</table>

## Articles

<table>
<tr>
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
<img src="assets/drops/drop-bright.png" height="44" align="middle" alt="7.3k stars"> <b>7.3k</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood.png?v=42db46ef8ccd" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
<sub>The official repository: the self-hosting compiler, standard library, first-party packages and apps, and the issue tracker.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood-benchmarks"><img src="https://github.com/anomalyco.png?size=128" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood-benchmarks"><b>Blood benchmarks</b></a><br>
<img src="assets/drops/drop-dark.png" height="44" align="middle" alt="13 stars"> <b>13</b><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-benchmarks.png?v=ff2da79e0acf" height="32" alt="Commits per day over the last 28 days"><br>
<sub>Anomaly&#x27;s reproducible benchmarks against Rust, C, C++, Go, Zig and Rattle, including the losses.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/examples"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/examples"><b>Blood examples</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-examples.png?v=093c66552857" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
<sub>Official starter programs, smallest first, plus larger standalone examples.</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/docs/guide"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/docs/guide"><b>Blood guide</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-guide.png?v=7adb28647873" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
<sub>The official guide to the language, effects, ownership, concurrency, testing, packages and performance.</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/anomalyco/blood/tree/HEAD/skills/blood"><img src="assets/blood-mark.svg" width="56" height="56" alt=""></a><br>
<a href="https://github.com/anomalyco/blood/tree/HEAD/skills/blood"><b>Blood skill</b></a><br>
<img src="https://raw.githubusercontent.com/neiii/awesome-blood/assets/charts/blood-skill.png?v=33f874933004" height="32" alt="Commits per day over the last 28 days"><br>
<sub><code>v0.0.21</code> today</sub><br>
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
