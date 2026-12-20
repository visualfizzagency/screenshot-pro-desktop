# Screenshot Pro Desktop — Deep Research + Complete Professional Launch Plan
Date: 19 Dec 2026. User rules: fully free, donation only, no ads/paid tier; all extension features; global hotkey screenshot without opening app; video only via opening app; autostart tray background; anonymous no-login share link on own server; privacy better than Lightshot.

## 1. Competitor matrix (researched Dec 2026)

| Tool | Platform | Price/monetization | Capture | Editor | Video/GIF | OCR | Scrolling | Share/cloud | Unique advanced | Weakness/complaints |
|---|---|---|---|---|---|---|---|---|---|---|
| Lightshot | Win/Mac/ext | Free, website ads (prnt.sc) | Region only | Basic arrow/text/highlight, no blur | No | No | No | Short public guessable link | 2-click speed, similar-image search | Public uploads scraped, stale UI, no blur/scroll/video/OCR |
| ShareX | Win | Free open-source GPL, donations | Region/full/window/monitor/last/scrolling/auto | 19 tools, steps, blur/pixelate, effects | MP4+GIF, trim/convert | Yes Win engine | Yes auto | Dozens hosts, S3/R2, custom uploader, no own cloud | After-capture workflow chains, QR, color, ruler, hash, metadata | Complex/overwhelming UI, Windows only, v22 rewrite complaints |
| Snagit | Win/Mac | $39/yr individual, $48 business (subscription only since 2025) | Area/window/full/menu/preset/delay/panoramic | Callouts, stamps, Smart Move, Simplify, templates | MP4/GIF webcam | Grab Text + Edit Text in image + Smart Redact | Vertical+horizontal | Screencast cloud limited | Step Capture auto guide, searchable library OCR, templates/PPT export | Subscription anger, heavy/slow, price |
| CleanShot X | Mac | $35 once +$19/yr updates; Pro $10/user/mo | Area/window/full/scroll H+V/timer/freeze | Arrows, blur, spotlight, steps, background | MP4/GIF webcam, Studio zoom | On-device 30+ lang, QR | Yes | Cloud 1GB Basic, unlimited Pro, password/expiry/comments | Quick Access overlay, beautify backgrounds, pin, history | Mac only, paid, cloud account |
| Greenshot | Win free, Mac $1.99 | Free open-source, donations | Region/window/full/last, magnifier | Arrows/shapes/text/bubbles/steps/blur | No | Win OCR limited | IE only | Email/Office/printer/imgur | Office destinations, lightweight tray | Dated UI, no video/scroll, Mac stale Intel |
| Flameshot | Win/Mac/Linux | Free open-source | Region overlay | On-screen arrows/shapes/steps/pixelate, customizable toolbar | No | No | No | Imgur | CLI scripting, in-place annotation | Multi-monitor scaling bugs, no scroll/video/OCR |
| PicPick | Win | Free personal, Pro ~$30/yr | Region/window/scroll/multi-monitor | Ribbon editor, blur/pixelate | MP4/GIF audio | Limited | Yes | FTP/cloud options | Color picker, ruler, protractor, magnifier, whiteboard | Personal-only free, dated ribbon, Windows only |
| Monosnap | Win/Mac/ext | Free personal 2GB, paid $2.50/mo+ | Region/window/full/delay, zoom ruler | Blur/crop/arrows/highlight | Video | Yes | Yes | Own cloud short link, Dropbox/Drive/FTP | Tight capture-annotate-share | UI not updated, cloud limits, commercial paid |
| Snipaste | Win/Mac/Linux | Free personal, Pro $8.99 once | Region | Markup, redaction | No | No | No | No | Pin capture/clipboard text/image floating, opacity/scale, color/magnifier | No scroll/video/OCR/share |
| Gyazo | All+mobile | Free limited, Pro ~$6.99/mo | Region/window | Basic | GIF/MP4 webcam/voice | Yes | Yes | Instant cloud link | Fastest capture-to-link, collections | Cloud-first privacy, past breach notice, limits/paywall |
| Nimbus/FuseBase | Chrome/desktop | Freemium | Page/region/desktop/scroll/delay | Arrows/steps/blur/watermark | Tab/desktop 4K webcam drawing | Limited | Yes | Cloud, Drive/Dropbox/YouTube paid | On-record drawing/blur | Paywalls full-page/MP4, browser-centric |
| Awesome Screenshot | Chrome/desktop | Freemium | Full/visible/region | Arrows/text/blur | Desktop/tab/webcam 4K | No | Full page | Cloud link | PDF multi-page, easy | Recording limits, extension origin |
| Screenpresso | Win | Free, Pro ~$29.99 once | Region/window/scroll | Strong annotation, steps | Video/GIF | Yes | Yes | Cloud/FTP | Workspace/history, touch | Windows only, dated |
| FastStone Capture | Win | $19.95-29.95 lifetime | Window/object/rect/freehand/full/scroll/fixed | Annotations/blur/edge/watermark | Video webcam audio | Text capture | Yes reliable | Email/FTP | Tiny floating toolbar, magnifier/ruler/color, portable | Utilitarian UI, paid, no modern share |
| Ashampoo Snap | Win | ~$12.99-40 once, frequent sales | Scroll/timed/multi-monitor/window | Broad, stamps, Live Edit on desktop | Video/GIF | 180+ lang claimed | Yes | Cloud share | Live Edit, numbering, polished | Sale-price confusion, Windows only, bloat upsells |
| Windows Snipping Tool | Win11 | Free built-in | Rect/freeform/window/full | Pen/highlighter/shapes/ruler/crop, Quick Redact | MP4 mic+system, trim | Text Actions | No | No link | Zero install, Win+Shift+S | No scroll/blur/steps/pin/beautify/history re-edit |
| macOS Screenshot | Mac | Free built-in | Selection/window/full, timer | Preview Markup basic | Record mic, no system audio | Live Text via Preview | No | No link | Native shortcuts | Desktop clutter, no blur/steps/scroll, thumbnail vanishes |

Sources checked: vendor/comparison pages Dec 2026 incl TechSpot, ProductExplained, ScreenOtter, CleanShot/Snagit comparisons, ShareX docs.

## 2. Positioning — gap we win
Free forever for personal AND commercial (beats PicPick/Snipaste/Monosnap personal-only), simple like Lightshot but private (random long ID, expiry, delete), powerful like ShareX but clean UI (ShareX complexity is #1 complaint), CleanShot beautify/pin/history on Windows free, Snagit smart redact/step guide without $39/yr, Bangla OCR/UI (nobody serves BN well), lightweight Tauri ~8-15MB vs Electron, donation only trust.

Tagline: "Screenshot Pro — free forever. Hotkey. Annotate. Share privately."

## 3. Complete feature set

### v1.0 professional launch (must-have)
Capture: region (freeze screen, magnifier loupe, size readout, window/UI-element snap highlight), full screen, active window (shadow+rounded optional), monitor select, last region repeat, delayed 3/5/10s, scrolling capture any app (auto + manual fallback), multi-monitor mixed DPI correct, hide cursor/icons options, clipboard-only mode.
Hotkeys: Ctrl+Shift+S region→editor, C clipboard, F full, W window, L scrolling, T OCR, P pin, K color picker; PrintScreen optional takeover with conflict detect; all remappable, conflict warning.
Tray/autostart: boot background hidden, tray menu all modes, pause hotkeys, recent captures submenu, settings, donation, quit; single instance.
Quick Access overlay (CleanShot-style): thumbnail bottom-right after capture: copy/save/annotate/share/pin/OCR/delete, auto-dismiss, drag-out file.
Editor (reuse extension): pen smoothing, highlighter, arrow styles, line/rect/ellipse, text (fonts/size/bg), numbered steps auto-increment, callout bubble, emoji/stamps, blur, pixelate, solid redact, spotlight/dim, magnify callout, crop, resize, rotate, eraser, undo/redo 50, zoom/pan, color palette + eyedropper, beautify (gradient/solid/image background, padding, shadow, rounded, browser frame), watermark optional, re-editable project save (.spproj JSON layers).
Smart redact: local OCR+regex detect email/phone/card/NID-like/IP/URL token → one-click blur all, preview list.
OCR: EN+BN offline Tesseract, region→clipboard, editor OCR panel copy, QR scan region, table copy basic (rows/TSV).
Pin: always-on-top floating, opacity, scale, lock click-through, multiple pins, pin clipboard image/text.
Tools: color picker HEX/RGB/HSL copy history, ruler/measurement px, magnifier.
History library: local SQLite thumbnails, search by date/app/OCR text, re-edit/re-copy/re-share, auto-cleanup setting, storage size shown.
Save: PNG/JPG/WebP/PDF (multi-page), auto naming templates {date}{time}{app}{counter}, folder rules, after-capture presets (copy+save, save+share, OCR only...), drag-drop export.
Share link: anonymous own-server (below), expiry choice, delete token stored locally, copy link.
Video (open app only): region/window/full record WebM + GIF export, mic+system audio where OS allows, pause/resume, cursor highlight/click rings, countdown, trim start/end, max duration setting; MP4 via optional ffmpeg sidecar download in v1.1 (keep core light) — or WebCodecs MP4 if stable.
Settings: language EN/BN, theme light/dark/system, hotkeys, save/share/privacy, autostart toggle, update check, donation button, about/version.
Privacy defaults: nothing uploads unless user clicks Share; no account, no analytics by default (opt-in anonymous crash only), local history only.
Accessibility: keyboard-only editor shortcuts, high-contrast, large text option.

### v1.1 (fast follow)
MP4 native/ffmpeg sidecar, webcam bubble, keystroke display, GIF hotkey quick record, step-guide export PDF/HTML/Markdown from history sequence, upload targets own S3/R2/Imgur/FTP optional, OCR translate EN↔BN, batch rename/convert, portable zip version, Microsoft Store package.

### v2
Mac + Linux builds (Tauri, capture backend per OS, notarization), team share password/comments (optional account), AI background-remove optional ~40MB pack, edit-text-in-image (OCR inpaint basic), panoramic horizontal scroll, workflow rules per app, CLI + URL scheme, plugin API, cloud sync optional E2E encrypted (never required).

Explicitly NOT: ads, paid tier, account wall, watermark on free, telemetry selling, bloated photo editor layers/filters, AI upscale offline claim.

## 4. Architecture
Tauri 2 Rust + WebView2 (Win), WKWebView (Mac v2), WebKitGTK (Linux v2). Installer target <15MB core, tray idle 30-50MB RAM honest (WebView2), editor opens on demand, tray process minimal. Rust: global-shortcut, autostart, tray, single-instance, updater signed, capture via windows-capture/DXGI + xcap fallback, clipboard arboard, image crate, SQLite rusqlite. Frontend: reuse extension editor JS/canvas, settings/history/recorder UI. OCR Tesseract.js WASM EN+BN data bundled compressed or first-use download BN pack to keep installer small — decide at build, disclose size. Video MediaRecorder/getDisplayMedia WebM; GIF gif.js worker. Auto-update tauri-plugin-updater signed latest.json on tools.loomreply.com, rollback safe.
Build: GitHub Actions windows-latest NSIS + portable; Linux VM cannot build Windows exe honestly. Signing: Microsoft Store signing $0 route + Azure Artifact Signing ~$9.99/mo or OV cert ~$129/yr; unsigned SmartScreen warning until reputation; EV no longer instant bypass. Budget decision for user before public launch; beta can ship unsigned with clear instructions + SHA256 checksums.

## 5. Share server design (tools.loomreply.com/s/)
Anonymous no login. POST image (max 10MB image / 50MB video v1.1, types png/jpg/webp/gif/mp4, magic-byte verify, strip EXIF) → random 128-bit ID base62 22 chars (unguessable, unlike Lightshot) → URL /s/<id>. Response delete_token (hash stored server, token only in app local history). Expiry default 30 days, choices 1h/1d/7d/30d/never-with-warning; cron purge expired + orphan. Viewer page: image, download, expiry countdown, report abuse, donation button, no ads, OG preview, noindex, X-Robots, CSP, hotlink rate limit. Abuse: per-IP rate limit (e.g. 20/hr, 100/day), file hash blocklist, report → hide pending review, DMCA/takedown contact, virus scan hook if available, storage quota alerts. Storage cost estimate: avg screenshot 300KB WebP; 10k shares/mo = 3GB, 100k = 30GB — Hostinger start, move object storage R2/S3 when >50GB (R2 ~$0.015/GB-mo, egress free) — estimate only, verify pricing at launch. DB table id, hash, size, mime, created, expires, delete_hash, ip_hash (salted, retention 30d), reports. Privacy policy + terms + abuse page required before launch.

## 6. UI/UX premium direction
CleanShot polish + Lightshot speed. Dark/light, Inter/Hind Siliguri BN, accent Screenshot Pro brand, 8px grid, rounded 12px cards, subtle shadow, no ribbon clutter. First-run 3-step onboarding: hotkey test, save folder, privacy promise. Editor left toolbar icons+tooltips, top bar actions Copy/Save/Share/Pin/OCR, right properties contextual. Quick overlay pill. Tray menu minimal. Empty states illustrated. All strings EN/BN.

## 7. Roadmap honest effort (solo AI-assisted build)
Phase 0 scaffold/hotkey/tray/autostart/capture region+clipboard: 2-3 days. Phase 1 editor+quick overlay+save/history: 4-6 days. Phase 2 scrolling/pin/color/ruler/OCR BN/smart redact/beautify: 5-7 days. Phase 3 share server+viewer+abuse: 2-3 days. Phase 4 recorder/GIF/trim: 3-4 days. Phase 5 polish/onboarding/settings/updater/installer/QA multi-monitor DPI: 4-5 days. Beta private test 1 week feedback. Total v1 ~3-4 weeks part-time realistic, not days. v1.1 +1-2 weeks. Mac/Linux v2 +2-3 weeks + signing costs.
QA matrix: Win10/11, 100/125/150% DPI, dual monitor, PrintScreen conflict, Snipping Tool coexistence, large scrolling, BN OCR sample, share expiry/delete, uninstall clean, autostart off/on.

## 8. Distribution + launch marketing
Website tools.loomreply.com/screenshot-pro landing: hero demo GIF, feature grid, comparison table vs Lightshot/ShareX/Snagit (honest), download Win + extension links, donation, privacy, changelog, FAQ SmartScreen. GitHub public repo? Decision: public builds trust + issues; private if code concern — recommend public (free tool, BYOK none). Microsoft Store, Product Hunt, AlternativeTo (Lightshot/ShareX/Snagit alternatives), Softpedia/MajorGeeks submission, Reddit r/software r/windowsapps (rules check, no spam), VisualFizz Bangla video series + EN post, LoomReply cross-promo, extension update note linking desktop. Launch sequence: private beta 20 users → fix → public v1 → Store/PH same week → weekly changelog videos. Metrics: downloads, share links created, donation clicks, crash opt-in, GitHub issues; no invasive analytics.

## 9. Risks/legal
Name trademark search "Screenshot Pro" generic — check store/trademark, brand as Screenshot Pro by VisualFizz. Privacy policy/GDPR: anonymous uploads still personal data IP hash; data retention, takedown, child safety report path. Copyright uploads user responsibility terms. Scrolling stitch failures disclaimer. OCR BN moderate accuracy disclose. SmartScreen unsigned trust. Share abuse storage cost cap + kill switch. Donation payment provider fees/tax — user sets up own account, never in app credentials. Code license decision if public (MIT vs GPL — ShareX code must NOT be copied, clean-room only; Tesseract Apache, Tauri MIT/Apache notices).

## 10. Decisions needed from user before build
1) GitHub public or private? 2) Signing budget ($0 Store only vs ~$10/mo Azure vs unsigned beta)? 3) Share default expiry 30d ok? 4) Donation provider/link? 5) BN OCR pack bundled (bigger installer) or download on first use?

## Language decision (user 2026-12-19 23:49)
International product: English only. No Bangla UI, no Bangla OCR focus. UI, website, docs, marketing all English. OCR English (+ other major languages later if easy, not Bangla-led).

## Platforms (user 2026-12-19 23:51)
Build for all 3: Windows, macOS, Linux. Tauri cross-platform; video recording included on all (app-open). CI builds all 3 via GitHub Actions. Note macOS notarization + Linux packaging (AppImage/deb) in roadmap.

## Monetization final (user 2026-12-19)
Free core + donation + share-page ads (third-party network e.g. AdSense at start, direct sponsors later). Ads only on share link page, never inside app. Later Cloud Pro / Team.

## SUPERSEDING decisions (user 2026-12-19 late night — these override earlier sections above)
- English only, international: no Bangla UI / Bangla-led OCR (earlier EN/BN + BN-pack question is closed).
- Windows + macOS + Linux all in scope (not Mac/Linux as v2-only), video recording included, app-open only; screenshots by global hotkey without opening the app; autostart background tray.
- Monetization: free core + optional donation + third-party ads ONLY on the share-link page (never in-app); direct sponsors / Cloud Pro / Team later. Ad network NOT chosen yet (AdSense-first was a suggestion, not his pick).
- Share storage: user wants the image uploaded via API to a third-party store ("api use kore tader store ei image upload hobe") rather than kept on our server. Provider NOT chosen (ImgBB / Imgur / Cloudinary / catbox were listed; reliability/privacy trade-offs noted). Proposed hybrid — image on third-party storage, link/viewer page on our domain so ads+donation stay ours — was presented 2026-12-19 23:55, awaiting his confirmation. This supersedes the own-server storage design in §7 until he decides.
- Reminder set: Sun 20 Dec 2026 11:00 Asia/Dhaka (cron `screenshot-pro-reminder-dec20`) — build-start OK + storage/ad/donation decisions. Build NOT started; plan awaiting his OK.
