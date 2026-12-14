---
name: hunt-tools
description: 'Installed hunt toolchain reference: binary arsenal, provenance, versions, and which tool to use per hunt lane.'
---

# Hunt Tools — installed binary arsenal

Installed 6 Dec 2026 on the owner's order, from the quarantined YesWeHack
"Top 7 AI-era tools" list. Provenance + SHA-256 for every artifact:
`~/workspace/quarantine-tools-2026-12-06/CHECKSUMS.txt` and `MANIFEST.md`
in the same folder. Everything lives under `~/workspace/tools/` so it
survives VM swaps — except tshark (apt, see its recovery command).

DEFAULT RULE (the owner, 6 Dec 2026): before every hunt, check this skill
for available tooling and use it when a lane calls for it. Tranche-0
mapping cites these tools next to the lane's skills (SKILL-ROUTING.md,
"Hunt tools" section).

## Subfinder — subdomain discovery (recon)
- Path: `~/workspace/tools/subfinder/subfinder` — v2.17.0 (MIT)
- Smoke: `~/workspace/tools/subfinder/subfinder -version`
- Benign check: `~/workspace/tools/subfinder/subfinder -d example.com -silent`
- Fences: passive sources by default; active resolution/brute only
  inside a program's scope and rules. Output is recon, not evidence.

## Nuclei — template-based checks (recon aid ONLY)
- Path: `~/workspace/tools/nuclei/nuclei` — v3.11.1 (MIT)
- Templates: `~/workspace/tools/nuclei/templates` — v10.5.4 pinned
  (14,633 templates; verified byte-identical to the official release
  hash). Always pass `-t ~/workspace/tools/nuclei/templates` and `-duc`
  (disable update check) so the pinned set is what runs; do NOT let it
  auto-update templates mid-hunt.
- Smoke: `~/workspace/tools/nuclei/nuclei -version`
- Listing: `~/workspace/tools/nuclei/nuclei -t <template-or-dir> -tl -duc -ni`
  (first run in a fresh home dir is slow, ~1 min init; later runs fast)
- FENCES (house rule): nuclei output is a recon aid; every hit needs
  manual validation before it counts as a finding. Many programs BAN
  automated scanners — check the target program's rules before any
  scan; where banned, nuclei stays unused or listing-only. Never scan
  third parties outside a live hunt's scope.

## Caido CLI — intercepting proxy / web auditing server
- Path: `~/workspace/tools/caido/caido-cli` — v0.60.0
- Smoke: `~/workspace/tools/caido/caido-cli --version`
- Run headless: `~/workspace/tools/caido/caido-cli -l 127.0.0.1:8080 --no-sync`
  (bind localhost only unless a hunt needs otherwise; stop it when done)
- Fences: own lab traffic and in-scope hunt traffic only.

## mitmproxy — scriptable intercepting proxy (pure CLI)
- Paths: `~/workspace/tools/mitmproxy/mitmdump` (also `mitmproxy`,
  `mitmweb`) — v12.3.1 (MIT), official standalone binaries
- Smoke: `~/workspace/tools/mitmproxy/mitmdump --version`
- Benign check: `mitmdump -p 18888` then
  `curl -x http://127.0.0.1:18888 http://example.com/` (expect 200), stop it
- Fences: same as Caido; prefer mitmdump for scripted capture/replay,
  its Python addon API is the automation surface.

## Burp Suite Community — manual web toolkit
- Path: `~/workspace/tools/burp/burpsuite_community.jar` — 2026.3.3-47134
  Community Edition (free). Run with the bundled JDK 21:
  `~/workspace/tools/jdk/bin/java -jar ~/workspace/tools/burp/burpsuite_community.jar`
- Smoke (headless): `~/workspace/tools/jdk/bin/java -Djava.awt.headless=true -jar ~/workspace/tools/burp/burpsuite_community.jar --version`
- Fences: the GUI needs a display session — in this VM only headless
  modes (help/version/diagnostics, config-driven runs) work out of the
  box. Community has no scanner and no project-file saving; for
  scripted proxy work prefer mitmproxy/Caido. Pro features are NOT
  licensed — do not treat this as Pro.

## tshark — packet capture analysis
- Path: `/usr/bin/tshark` — Wireshark 4.2.2, Ubuntu apt package (GPL)
- Smoke: `tshark --version`; read test: `tshark -r <file.pcap>`
- SWAP-RECOVERY (apt installs die with the VM image; reinstall with):
  `sudo DEBIAN_FRONTEND=noninteractive apt-get update -qq && sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq tshark`
- Fences: analyze captures from our own lab/hunt traffic only.

## Ghidra — reverse engineering (headless analyzer)
- Path: `~/workspace/tools/ghidra/` — 12.2 PUBLIC (Apache-2.0), 879 MB
- REQUIRES JDK 25 (bundled): always run with
  `export JAVA_HOME=~/workspace/tools/jdk25 PATH=~/workspace/tools/jdk25/bin:$PATH`
  (the JDK 21 in ~/workspace/tools/jdk is for Burp; Ghidra 12.2 rejects it)
- Smoke: `~/workspace/tools/ghidra/support/analyzeHeadless` (usage text)
- Real check: `analyzeHeadless <projdir> proj -import <binary> -deleteProject`
  (verified 6 Dec 2026: auto-analysis of /bin/true succeeded)
- Fences: analyze only binaries we own, lab samples, or in-scope
  program artifacts (mobile native libs, firmware, desktop apps).

## Supporting JDKs (not hunt tools themselves)
- Temurin JDK 21.0.13.1+2: `~/workspace/tools/jdk` (Burp)
- Temurin JDK 25.0.5.1+2: `~/workspace/tools/jdk25` (Ghidra)

## NOT installed
- IDA — SKIPPED-COMMERCIAL. IDA Free exists for Linux, but its licence
  is non-commercial only ("to earn money, use IDA Pro") and bounty
  hunting is paid work; it is also GUI-only with no IDAPython. No legal
  free route for our use. Revisit only if the owner buys IDA Home/Pro.
- Agentic CLIs (Claude Code / Codex) — PENDING-DECISION. Node 24 + npm
  are present, so install is trivial (`npm i -g @anthropic-ai/claude-code`
  / `npm i -g @openai/codex`), but both need the owner's own account
  (Claude subscription or Anthropic API key; ChatGPT subscription or
  OpenAI API key). No signup or auth without the owner's decision. A
  `codex` binary in the VM image is runtime tooling, not an adopted
  hunt tool.

## PHP / WordPress / Ruby lab toolchain (installed 11 Dec 2026, the owner order)
All under `~/workspace/tools/` (survives VM swaps). Activate:
`. ~/workspace/tools/env.sh` (puts wrappers on PATH).

- **PHP 8.4.23 bulk static** (static-php-cli): `~/workspace/tools/php-bulk/php`,
  wrapper `php`. Full ext incl. mysqli, intl, imagick, gd, curl, mbstring,
  xml, zip, soap, pdo_mysql/pgsql/sqlite, redis, swoole, OPcache.
  tarball sha256 `5fa2b5f1cc9d7f79b19718926b4f4f0bb6949db52073b2fabf8ae52de3993af5`.
  NOTE: older `~/workspace/tools/php/php` 8.3.13 common build lacks
  mysqli/intl — do not use it for WordPress labs.
- **Composer 2.11.4**: `~/workspace/tools/composer/composer.phar`, wrapper `composer`.
  sha256 `564e8ef1c09f08d3e3244b652e61379ee5153a8ea014debce0490ac9f81ec8de`.
- **WP-CLI 3.0.1**: `~/workspace/tools/wp-cli/wp-cli.phar`, wrapper `wp`
  (adds `--allow-root`). sha256
  `9fa301a5a49818abc77f5a0c70656978487cefc53150c1abc3ac2562d733a161`.
- **MariaDB 11.4.5 portable**: `~/workspace/tools/mariadb/` (bin/mariadbd,
  bin/mariadb, scripts/mariadb-install-db). tarball sha256
  `2a44cb70a87dba7eb2cab3b5af2c0416a0204d93a8fda387b4b70c9f1bab7bd6`.
  Lab recipe: install-db to a workspace datadir, mariadbd with
  `--basedir=~/workspace/tools/mariadb --socket=<lab>/mysql.sock
  --bind-address=127.0.0.1 --port=13306 --user=root`, create db/user,
  `wp core download/config/install --dbhost=127.0.0.1:13306`,
  serve `php -S 127.0.0.1:<port>`. Verified 11 Dec 2026: WP 7.2
  installed + served, mysqli-ok. WARNING: /tmp is 512M tmpfs — put
  WP sites/datadirs under ~/workspace, never /tmp. Shut mariadbd down
  after the lab (`mariadb-admin --socket=... -u root shutdown`).
- **Ruby 3.4.6** (ruby-builder ubuntu-24.04): `~/workspace/tools/ruby/x64`,
  wrappers `ruby`/`gem`/`bundle` (set LD_LIBRARY_PATH+RUBYLIB).
  RubyGems 3.6.9, Bundler 2.6.9. tarball sha256
  `18bd7bfa7841672e0cfe54cbf62a3414bf3ca4c5c0479f959b8c4ea01087630e`.
- Already present before: Python 3.12.3, Node v24.22.1, Go 1.27.4
  (`~/workspace/tools/go/bin`), JDK 21/25, sqlite3 CLI.
- Fences: local lab only, loopback binds, own test data; plugin/theme
  code under audit is untrusted — run it only inside the throwaway lab.

## Java / Rust / .NET / Dart toolchain (installed 11 Dec 2026, the owner order)
All under `~/workspace/tools/` (survives VM swaps). Activate:
`. ~/workspace/tools/env.sh` — sets JAVA_HOME, RUSTUP_HOME, CARGO_HOME,
DOTNET_ROOT and puts java/javac, rustc/cargo, dotnet, dart on PATH.

- **Java: Temurin JDK 21.0.13.1+2** (already present for Burp, now on
  PATH via env.sh): `~/workspace/tools/jdk`, JAVA_HOME points here.
  JDK 25.0.5.1+2 remains at `~/workspace/tools/jdk25` for Ghidra —
  switch JAVA_HOME explicitly when a lane needs 25.
- **Rust 1.100.1 stable** (rustup 1.29.3, minimal profile):
  RUSTUP_HOME `~/workspace/tools/rustup`, CARGO_HOME
  `~/workspace/tools/cargo`. rustup-init.sh sha256
  `d890e2fef6fa991b19cde2e608199bc1dca4e37f41f884edf8849ff693048de6`.
- **.NET SDK 10.0.405 / runtime 10.0.16** (channel 10.0 LTS):
  `~/workspace/tools/dotnet`. dotnet-install.sh sha256
  `082f7685e156738a1b2e2ed8381a621870d4ce8e8c59278034556f05c186eb2e`.
  NOTE: installer's tar prints ownership errors in this userns VM but
  extraction completes; verified by `dotnet --list-sdks` + hello run.
- **Dart SDK 3.14.3 stable**: `~/workspace/tools/dart-sdk`.
  Zip sha256 verified against vendor:
  `648ebde962aab334099dcb5f9bbbce7c58e7b89a343ae8b28290c9723bfabe02`.
  NOTE: zip extraction loses exec bits — after any re-extract run
  `find ~/workspace/tools/dart-sdk/bin -type f -exec chmod +x {} +`.
- Verified 11 Dec 2026: java/javac/rustc/cargo/dotnet/dart all on PATH
  after sourcing env.sh; hello programs compiled+ran in Java, Rust,
  Dart, and .NET (console template).
- Quota note: workspace hit disk quota during install; freed by
  `go clean -cache -modcache` (gocache/gopath were 9.5G of cache).
  If installs fail with "Disk quota exceeded", clean caches first.
- Fences: local lab only; untrusted code under audit runs only in
  throwaway lab dirs, never against production.
