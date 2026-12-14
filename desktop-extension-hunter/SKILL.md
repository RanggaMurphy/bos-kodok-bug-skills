---
name: desktop-extension-hunter
description: 'Hunt desktop and browser-extension flaws in Electron, Tauri, and MV2/MV3 extensions: IPC, permissions, and update trust.'
---

# Desktop & Browser-Extension Hunter — Electron, Tauri, MV2/MV3

Provenance: house-written 11 Dec 2026 after quarantine vetting of public
Electron/extension audit checklists (cohunt browser-desktop-security listing,
Skillry reviews — unlicensed, not copied). Companions:
browser-ipc-four-trace (protocol layer), client-side-browser-bug-hunter.
rigorous-hunt-method governs.

## Core shape
Web content sits next to privileged bridges. XSS in a page is Medium; the
same XSS with a wide preload bridge or extension service worker is RCE /
full account access. Hunt the bridge, not just the page.

## GO / HOLD / CLOSE
- GO: desktop app/extension in scope, installer/package obtainable lawfully,
  lab machine/profile we own.
- HOLD: only store listing, no package access; program excludes client apps.
- CLOSE: over-broad permission alone with no reachable trigger; self-XSS in
  own profile with no cross-origin path.

## Electron/Tauri lanes
- webPreferences: contextIsolation off, nodeIntegration on, sandbox off,
  webSecurity off, allowRunningInsecureContent — Critical only when remote
  or user-controlled content loads in that window.
- Preload/contextBridge: raw ipcRenderer exposed, generic send/invoke
  passthrough, bridge methods taking arbitrary path/URL/command.
- ipcMain handlers: sender/senderFrame validation, argument validation,
  handlers reachable from webview/iframe guests.
- Navigation: will-navigate/new-window restrictions, shell.openExternal on
  user URLs (protocol handler abuse), deep-link (custom scheme) argument
  injection into file/command sinks.
- Auto-updater: signature verification, update URL downgrade/MITM, rollback.
- Tauri: capability allowlist scope, command authorization per window,
  fs/shell scope escapes, iframe capability inheritance.

## Extension lanes
- Manifest: <all_urls>, cookies/debugger/nativeMessaging/proxy permissions
  vs actual use; externally_connectable origins; web_accessible_resources
  fingerprinting + XSS gadgets.
- Message passing: onMessage/onMessageExternal sender validation; content
  script relaying page data into privileged actions without shape checks.
- Content script: innerHTML with page data, window hook exposure, isolated
  world escapes; popup/options page XSS via URL params/storage.
- Storage: tokens in chrome.storage readable by any extension page XSS;
  remote code (MV3 forbids; check eval/new Function/remote script loads).
- Native messaging host: allowed_origins, argument injection from extension.

## Controls and stop rules
- Lab profile + canary file/account only. Prove bridge reachability with a
  harmless canary read/write, never real user data or credentials.
- Positive control: legitimate UI action via bridge succeeds; negative:
  same call from untrusted origin/frame is refused.
