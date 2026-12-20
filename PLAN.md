# Screenshot Pro Desktop — Lightweight Plan (19 Dec 2026)

User requirements: ALL extension features; screenshot by keyboard shortcut without opening app; only video needs opening software; auto-start in background (tray) on PC boot; advanced features beyond competitors where feasible. Windows first.

## Architecture — Tauri 2 (Rust + WebView2)
- Installer ~5-10 MB (vs Electron 80-150 MB), idle RAM ~20-40 MB in tray, instant hotkey response.
- Rust core: global hotkeys (tauri-plugin-global-shortcut), tray (built-in), autostart (tauri-plugin-autostart → Windows Run key / Startup), screen capture (xcap / windows-capture crate, DXGI), clipboard (arboard), file save.
- Frontend (HTML/JS, reuse extension editor code): annotation editor, settings, history, recorder UI. Editor window opens only after capture (or quick-copy mode skips it).
- OCR: reuse Tesseract.js EN+BN offline in frontend (proven in extension), or Windows.Media.Ocr native (smaller, EN only reliably — BN via Tesseract).
- Video: open-app only per user. MediaRecorder/getDisplayMedia in WebView2 (WebM) + GIF export reuse gif.js; MP4 via bundled ffmpeg sidecar in v2 (+~25 MB, optional download).
- Honest build note: this Linux VM has no Rust toolchain / Windows target, so no .exe built here. Build on Windows or GitHub Actions windows-latest (free) → NSIS installer + portable exe. Code-signing later (unsigned = SmartScreen warning initially).

## Hotkeys (customizable, conflict-aware)
| Action | Default |
|---|---|
| Region capture → editor | PrintScreen (optional takeover) / Ctrl+Shift+S |
| Region → clipboard only | Ctrl+Shift+C |
| Full screen | Ctrl+Shift+F |
| Active window | Ctrl+Shift+W |
| Scrolling capture | Ctrl+Shift+L |
| OCR region → copy text | Ctrl+Shift+T |
| Pin last screenshot | Ctrl+Shift+P |
| Color picker | Ctrl+Shift+K |
| Delayed capture (3/5/10s) | tray menu |
PrintScreen note: Windows Snipping Tool may own it; app detects conflict and offers remap, never silently breaks.

## Feature matrix
### Extension features → desktop (all carried)
Visible/full-page→full-screen+scrolling, region, clipboard copy, editor: pen, highlighter, arrow, line, rect, ellipse, text, numbered pins/steps, emoji stamps, blur, pixelate, crop, eraser, undo/redo 30, zoom/fit, PNG/JPG, PDF export, OCR EN+BN offline, cloud share link (tmpfiles 60-min, click-only upload), tab recording→screen/window recording WebM + GIF export.

### Advanced (competitor-informed: ShareX, Snagit, CleanShot X, Greenshot, Flameshot, Lightshot, Monosnap, Snipaste, Shottr)
MVP: scrolling capture (auto-scroll stitch, any app not just browser), window capture w/ shadow+rounded corners, pin screenshot always-on-top (Snipaste-style, opacity/scale), color picker (HEX/RGB/HSL copy), ruler + pixel measurement + magnifier loupe, delayed capture, capture history library (search, re-edit, re-copy), auto naming/folders (date/app-name templates), after-capture workflow presets (copy/save/share/OCR combos), beautify (gradient background, padding, shadow — CleanShot-style), hide desktop icons option, multi-monitor aware, QR code scan from region, smart redact auto-detect emails/phones/cards (Snagit/CleanShot — local regex+OCR), step capture → numbered guide export PDF/HTML.
V2: GIF region recording hotkey, MP4 + trim, webcam overlay recording, upload targets (own server/S3/R2/Imgur), workflow automation rules per app, text translation from OCR, AI background remove (local ONNX model ~40MB optional download — feasible but not in lightweight core), AI upscale (cloud/API only, honest: not offline-lightweight), team share links with expiry/password (needs own backend), plugins/CLI.

## MVP vs v2
MVP (v1.0): tray+autostart, hotkeys region/full/window/clipboard, editor full annotation, blur/pixelate+smart redact, OCR EN+BN, pin, color picker, ruler, history, auto-save naming, PDF, share link, scrolling capture, beautify, recorder WebM+GIF (open app).
V2: MP4/trim/webcam, step-guide export, upload targets, QR+translate, optional AI pack, Mac/Linux builds (Tauri cross-platform; capture crates differ).

## Risks/honest limits
Scrolling capture in arbitrary apps is glitch-prone (ShareX too) — ship with manual-scroll fallback. PrintScreen conflict. Unsigned installer SmartScreen. OCR BN accuracy moderate. AI features = optional pack, never bloat core.

## Monetization (user 2026-12-19, supersedes earlier donation-only note)
Free core forever, optional donation, plus third-party ads ONLY on the share-link page (never in-app); ad network not chosen yet. English-only international product; Windows + macOS + Linux; share image to be uploaded via API to a third-party store (provider undecided; hybrid own-domain viewer page proposed, awaiting his OK). Full superseding decisions at the end of DEEP-RESEARCH-PLAN.md.

## Deep research (19 Dec 23:40 user order)
Full competitor matrix (17 tools) + complete v1/v1.1/v2 feature set + share server + roadmap + launch plan: see DEEP-RESEARCH-PLAN.md in this folder. That doc supersedes feature scope above where they differ.
